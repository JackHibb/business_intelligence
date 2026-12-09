04 Validate and Summarize
================

- [How the LLM output is checked](#how-the-llm-output-is-checked)
  - [Rule-based parse (no LLM)](#rule-based-parse-no-llm)
  - [Second outlets](#second-outlets)
- [Validation rules](#validation-rules)
- [Validation table](#validation-table)
- [Planted-error test](#planted-error-test)
- [Results](#results)
  - [Do the source disagreements change the
    answer?](#do-the-source-disagreements-change-the-answer)

``` r
final      <- read_csv("../data/processed/nfl_team_season_final.csv", show_col_types = FALSE)
travel     <- read_csv("../data/processed/travel_clean.csv", show_col_types = FALSE)
travel_all <- read_csv("../data/processed/travel_all_articles.csv", show_col_types = FALSE)
win_totals <- read_csv("../data/processed/win_totals_clean.csv", show_col_types = FALSE)
wt_all     <- read_csv("../data/processed/win_totals_all_articles.csv", show_col_types = FALSE)
standings  <- read_csv("../data/processed/standings_clean.csv", show_col_types = FALSE)
articles   <- read_rds("../data/raw/articles_text.rds") |> select(article_id, dataset, season, role, outlet, text)
```

## How the LLM output is checked

An LLM can misread a number or make one up, so every value it pulled
gets checked four ways:

1.  Against its own article: the number has to appear in the article,
    and the evidence quote has to appear word for word and contain that
    number.
2.  Against a rule-based parse: each article has a fixed layout, so a
    regular expression (or, for one slideshow, the slide order) can read
    the same numbers without the LLM. It’s brittle, since it only works
    because I wrote one for each layout, but if both agree on every
    team, the extraction is right.
3.  Against a second outlet: every season has a second article. If it
    says something different, that’s the sources disagreeing, not an LLM
    mistake. I keep the primary value, flag it, and check whether it
    changes the answer.
4.  Does it make sense: miles and time zones in a possible range, win
    totals between 2.5 and 13.5, and a season’s 32 win totals adding up
    to about the 272 games played (265–280).

### Rule-based parse (no LLM)

``` r
names32  <- sort(unique(standings$team))                     # alphabetical = slideshow order
nick     <- set_names(names32, str_to_lower(word(names32, -1)))   # "chargers" -> "Los Angeles Chargers"
to_full  <- function(x) unname(nick[str_to_lower(word(str_squish(x), -1))])
text_of  <- function(id) articles$text[articles$article_id == id]

parse_layout <- function(id, pattern, cols, value_col) {
  m <- str_match_all(text_of(id), pattern)[[1]][, -1, drop = FALSE]
  as_tibble(m, .name_repair = "minimal") |> set_names(cols) |>
    mutate(article_id = id, team = to_full(team),
           parsed_value = parse_number(str_replace(.data[[value_col]], "(\\d)\\.(\\d{3})\\b", "\\1,\\2")),
           parsed_tz = if ("tz" %in% cols) as.numeric(tz) else NA_real_) |>
    filter(!is.na(team)) |>
    distinct(article_id, team, .keep_all = TRUE) |>
    select(article_id, team, parsed_value, parsed_tz)
}

num  <- "(\\d{1,2}[,.]\\d{3})"            # 6,442 (List Wire once writes 9.500)
wt   <- "(\\d{1,2}(?:\\.5)?)"              # 10.5 or 9
team_alt <- paste0("(", paste(names32, collapse = "|"), ")")

parsed_travel <- bind_rows(
  # 2022 Popejoy list: "1-Pittsburgh Steelers, 6,442 miles, 0 time zones"
  parse_layout("2022_yahoofin", paste0("\\d{1,2}-([A-Za-z0-9 .]+?), ", num, "(?: miles)?, (\\d+) time zones"),
               c("team", "miles", "tz"), "miles"),
  # 2022 List Wire gallery: "32. Pittsburgh Steelers" (once "28, Chicago Bears"), photo credit,
  # ad lines, then a caption; the last number in it is the miles ("nearly 25,000 ... call it 24,976")
  parse_layout("2022_listwire", paste0("\\d{1,2}[.,] ", team_alt, "\\n(?:[^\\n]*\\n){0,5}?[^\\n]*\\b", num),
               c("team", "miles"), "miles"),
  # 2023 Yahoo gallery: team name, photo credit, "Total mileage: N", "Time zones: T"
  parse_layout("2023_yahoo", paste0(team_alt, "\\n(?:[^\\n]*\\n){0,6}?Total mileage: ", num,
                                    "\\n(?:Advertisement\\n)*Time zones: (\\d+)"), c("team", "miles", "tz"), "miles"),
  # 49ers Webzone table: Team | Total | Per road trip | Time zones |
  parse_layout("2023_49erswz", paste0("([A-Za-z0-9]+) \\| ", num, " \\| [0-9.,]+ \\| (\\d+) \\|"), c("team", "miles", "tz"), "miles"),
  # CBS 2024 table: Team | Total | Time zones |
  parse_layout("2024_cbs", paste0("([A-Z][A-Za-z0-9 .]+?) \\| ", num, " \\| (\\d{1,2}) \\|"), c("team", "miles", "tz"), "miles"),
  # Bleacher Report 2024 list: "Team: N miles"
  parse_layout("2024_br", paste0("([A-Z][A-Za-z0-9 .]+?): ", num, " miles"), c("team", "miles"), "miles")
)

parsed_wt <- bind_rows(
  # 2022 Yahoo: "Kansas City Chiefs (10.5):" / "Miami Dolphins, (8.5):" / "NEW YORK JETS (5.5):"
  parse_layout("2022_wt_yahoo", paste0("([A-Za-z0-9 .]+?),? \\(", wt, "\\):"), c("team", "wt"), "wt"),
  # 2022 SI: team name in capitals, one layout line, then "Over/under 10.5 wins:"
  parse_layout("2022_wt_si", paste0("\\n([A-Z0-9 .]{5,})\\n(?:qv[^\\n]*\\n)?Over/under ", wt, "(?: wins)?:"), c("team", "wt"), "wt"),
  # 2023 Fox / 2024 Fox: team name line directly above "Over/Under: 10.5"
  parse_layout("2023_wt_fox", paste0("\\n([A-Z][A-Za-z0-9 .]+?):? ?\\nOver/Under: ", wt), c("team", "wt"), "wt"),
  parse_layout("2024_wt_fox", paste0("\\n([A-Z][A-Za-z0-9 .]+?):? ?\\nOver/Under: ", wt), c("team", "wt"), "wt"),
  # 2024 SBD table: Team | Opening | Current | Over odds | Under odds  -> current line
  parse_layout("2024_wt_sbd", paste0("([A-Z][A-Za-z0-9 .]+?) \\| ", wt, " \\| ", wt, " \\|"), c("team", "open", "wt"), "wt"),
  # 2023 Bleacher Report slideshow: no team names in the text (only photo captions), but the 32
  # slides run in alphabetical order, so slide i = team i. Captions are checked for the nickname.
  {
    vals <- str_match_all(text_of("2023_wt_br"), "Over/Under: (\\d{1,2}(?:\\.5)?) Wins")[[1]][, 2]
    stopifnot(length(vals) == 32)
    tibble(article_id = "2023_wt_br", team = names32, parsed_value = as.numeric(vals), parsed_tz = NA_real_)
  }
)

bind_rows(parsed_travel, parsed_wt) |> count(article_id, name = "teams_parsed")
```

    ## # A tibble: 12 × 2
    ##    article_id    teams_parsed
    ##    <chr>                <int>
    ##  1 2022_listwire           32
    ##  2 2022_wt_si              32
    ##  3 2022_wt_yahoo           31
    ##  4 2022_yahoofin           32
    ##  5 2023_49erswz            32
    ##  6 2023_wt_br              32
    ##  7 2023_wt_fox             32
    ##  8 2023_yahoo              32
    ##  9 2024_br                 32
    ## 10 2024_cbs                32
    ## 11 2024_wt_fox             32
    ## 12 2024_wt_sbd             32

``` r
cross_travel <- travel_all |>
  select(article_id, team, llm_value = miles_traveled, llm_tz = time_zones_crossed) |>
  full_join(parsed_travel, by = c("article_id", "team")) |> mutate(dataset = "travel")
cross_wt <- wt_all |>
  select(article_id, team, llm_value = win_total) |>
  full_join(parsed_wt, by = c("article_id", "team")) |> mutate(dataset = "win_total")
cross_check <- bind_rows(cross_travel, cross_wt)

cross_check |> group_by(dataset, article_id) |>
  summarise(teams = n(), value_agree = sum(llm_value == parsed_value, na.rm = TRUE),
            tz_compared = sum(!is.na(parsed_tz)), tz_agree = sum(llm_tz == parsed_tz, na.rm = TRUE),
            .groups = "drop")
```

    ## # A tibble: 12 × 6
    ##    dataset   article_id    teams value_agree tz_compared tz_agree
    ##    <chr>     <chr>         <int>       <int>       <int>    <int>
    ##  1 travel    2022_listwire    32          30           0        0
    ##  2 travel    2022_yahoofin    32          32          32       32
    ##  3 travel    2023_49erswz     32          32          32       32
    ##  4 travel    2023_yahoo       32          32          32       32
    ##  5 travel    2024_br          32          32           0        0
    ##  6 travel    2024_cbs         32          32          32       32
    ##  7 win_total 2022_wt_si       32          32           0        0
    ##  8 win_total 2022_wt_yahoo    31          31           0        0
    ##  9 win_total 2023_wt_br       32          32           0        0
    ## 10 win_total 2023_wt_fox      32          32           0        0
    ## 11 win_total 2024_wt_fox      32          32           0        0
    ## 12 win_total 2024_wt_sbd      32          32           0        0

### Second outlets

``` r
travel_compare <- travel |> filter(!is.na(alt_miles)) |>
  select(season, team, primary_source = travel_source, miles_traveled, time_zones_crossed,
         second_outlet = alt_travel_source, second_miles = alt_miles, second_tz = alt_tz, travel_disputed)
travel_compare |> group_by(season, primary_source, second_outlet) |>
  summarise(teams_compared = n(), disputed = sum(travel_disputed), .groups = "drop")
```

    ## # A tibble: 3 × 5
    ##   season primary_source     second_outlet     teams_compared disputed
    ##    <dbl> <chr>              <chr>                      <int>    <int>
    ## 1   2022 Yahoo (C. Popejoy) Yahoo (List Wire)             32        1
    ## 2   2023 Yahoo Sports       49ers Webzone                 32       10
    ## 3   2024 CBS Sports         Bleacher Report               32        0

``` r
wt_compare <- win_totals |> filter(!is.na(alt_win_total))
wt_compare |> group_by(season, wt_source, alt_wt_source) |>
  summarise(teams_compared = n(), exact = sum(wt_gap == 0), within_1 = sum(abs(wt_gap) <= 1),
            r = round(cor(win_total, alt_win_total), 3), .groups = "drop")
```

    ## # A tibble: 3 × 7
    ##   season wt_source             alt_wt_source teams_compared exact within_1     r
    ##    <dbl> <chr>                 <chr>                  <int> <int>    <int> <dbl>
    ## 1   2022 Yahoo Sports (Tipico… Sports Illus…             31    26       31 0.98 
    ## 2   2023 Bleacher Report (Dra… Fox Sports (…             32    27       32 0.976
    ## 3   2024 SportsBettingDime (D… Fox Sports (…             32    27       32 0.976

``` r
league_wt <- win_totals |> group_by(season) |> summarise(teams = n(), sum_of_win_totals = sum(win_total))
league_wt
```

    ## # A tibble: 3 × 3
    ##   season teams sum_of_win_totals
    ##    <dbl> <int>             <dbl>
    ## 1   2022    32               273
    ## 2   2023    32               272
    ## 3   2024    32               270

## Validation rules

``` r
fmt_miles <- \(x) scales::comma(x, accuracy = 1)                       # 37086 -> "37,086"
dotted    <- \(x) str_replace(fmt_miles(x), ",", ".")                    # "9.500" (one List Wire typo)
fmt_wt    <- \(x) as.character(x)                                        # 10.5 -> "10.5", 9 -> "9"

audit <- bind_rows(
  travel_all |> transmute(dataset = "travel", article_id, team, evidence,
                          as_written = fmt_miles(miles_traveled), alt_written = dotted(miles_traveled)),
  wt_all |> transmute(dataset = "win_total", article_id, team, evidence,
                      as_written = fmt_wt(win_total), alt_written = fmt_wt(win_total))
) |>
  left_join(select(articles, article_id, text), by = "article_id") |>
  mutate(value_in_text    = str_detect(text, fixed(as_written)) | str_detect(text, fixed(alt_written)),
         evidence_in_text = str_detect(str_squish(text), fixed(str_squish(evidence))),
         evidence_has_num = str_detect(evidence, fixed(as_written)) | str_detect(evidence, fixed(alt_written)))

rules <- list(
  "LLM: same team twice in one article" =
    bind_rows(travel_all, wt_all) |> filter(!is.na(team)) |> count(article_id, team) |> filter(n > 1),
  "LLM: primary article without exactly 32 teams (travel)" =
    travel |> filter(teams_reported != 32) |> distinct(season, .keep_all = TRUE),
  "Primary win-total article without 32 teams (gap filled from the second outlet)" =
    win_totals |> filter(wt_filled_from_secondary),
  "LLM: value not in the article text (possible hallucination)" = audit |> filter(!value_in_text),
  "LLM: evidence quote not found word for word in the article" = audit |> filter(!evidence_in_text),
  "LLM: evidence quote does not contain the extracted value"   = audit |> filter(!evidence_has_num),
  "LLM: disagrees with the rule-based parse" =
    cross_check |> filter(is.na(llm_value) | is.na(parsed_value) | llm_value != parsed_value |
                          (!is.na(parsed_tz) & coalesce(llm_tz != parsed_tz, TRUE))),
  "LLM: impossible miles (< 5,000 or > 45,000)" =
    travel_all |> filter(miles_traveled < 5000 | miles_traveled > 45000),
  "LLM: impossible time zones (< 0 or > 60)" =
    travel_all |> filter(time_zones_crossed < 0 | time_zones_crossed > 60),
  "LLM: impossible win total (< 2.5 or > 13.5)" =
    wt_all |> filter(win_total < 2.5 | win_total > 13.5),
  "LLM: a season's 32 win totals don't add up to about 272 games (265–280)" =
    league_wt |> filter(sum_of_win_totals < 265 | sum_of_win_totals > 280),
  "Failed join: LLM row with no matching record" =
    bind_rows(anti_join(travel, standings, by = c("team", "season")),
              anti_join(win_totals, standings, by = c("team", "season"))),
  "Missing: team-season without miles or win total" =
    final |> filter(!has_travel | !has_win_total),
  "Records: games played is not 17 (except the cancelled 2022 Bills-Bengals game)" =
    standings |> filter(games != 17, !(season == 2022 & team %in% c("Buffalo Bills", "Cincinnati Bengals") & games == 16)),
  "Records: home + road games don't equal games played" =
    standings |> filter(home_wins + home_losses + home_ties + road_games != games),
  "Sources disagree: second travel copy differs (primary kept)" =
    travel_compare |> filter(travel_disputed),
  "Sources disagree: second win total differs by more than 1 win (primary kept)" =
    wt_compare |> filter(wt_disputed)
)
```

## Validation table

``` r
id_of <- function(df) {
  if (nrow(df) == 0) return(character())
  if (all(c("team", "season") %in% names(df))) return(paste(df$season, df$team))
  if (all(c("team", "article_id") %in% names(df))) return(paste(df$article_id, df$team))
  paste("season", df$season)
}
validation_table <- imap_dfr(rules, \(df, rule) tibble(
  rule        = rule,
  rows_broken = nrow(df),
  examples    = paste(head(id_of(df), 4), collapse = "; ")
))
knitr::kable(validation_table)
```

| rule | rows_broken | examples |
|:---|---:|:---|
| LLM: same team twice in one article | 0 |  |
| LLM: primary article without exactly 32 teams (travel) | 0 |  |
| Primary win-total article without 32 teams (gap filled from the second outlet) | 1 | 2022 Cleveland Browns |
| LLM: value not in the article text (possible hallucination) | 2 | 2022_listwire Los Angeles Rams; 2022_listwire New England Patriots |
| LLM: evidence quote not found word for word in the article | 0 |  |
| LLM: evidence quote does not contain the extracted value | 2 | 2022_listwire Los Angeles Rams; 2022_listwire New England Patriots |
| LLM: disagrees with the rule-based parse | 2 | 2022_listwire Los Angeles Rams; 2022_listwire New England Patriots |
| LLM: impossible miles (\< 5,000 or \> 45,000) | 0 |  |
| LLM: impossible time zones (\< 0 or \> 60) | 0 |  |
| LLM: impossible win total (\< 2.5 or \> 13.5) | 0 |  |
| LLM: a season’s 32 win totals don’t add up to about 272 games (265–280) | 0 |  |
| Failed join: LLM row with no matching record | 0 |  |
| Missing: team-season without miles or win total | 0 |  |
| Records: games played is not 17 (except the cancelled 2022 Bills-Bengals game) | 0 |  |
| Records: home + road games don’t equal games played | 0 |  |
| Sources disagree: second travel copy differs (primary kept) | 11 | 2023 Baltimore Ravens; 2023 Tampa Bay Buccaneers; 2023 New England Patriots; 2023 Dallas Cowboys |
| Sources disagree: second win total differs by more than 1 win (primary kept) | 0 |  |

``` r
write_csv(validation_table, "../data/processed/validation_table.csv")
write_csv(bind_rows(
  travel_compare |> filter(travel_disputed) |> mutate(dataset = "travel", .before = 1),
  wt_compare |> filter(wt_disputed) |> mutate(dataset = "win_total", .before = 1)),
  "../data/processed/source_disagreements.csv")
```

## Planted-error test

A check that never goes off might just be broken. To show these checks
actually catch mistakes, I plant six kinds of errors in a copy of the
LLM output, run the checks again, and see which rules go off. The real
data and the validation table above don’t change.

`llm_checks()` runs the same LLM rules from the validation table on any
version of the LLM output and counts the rows that break each one.

``` r
llm_checks <- function(tr, wt) {
  aud <- bind_rows(
    tr |> transmute(article_id, team, evidence,
                    as_written = fmt_miles(miles_traveled), alt_written = dotted(miles_traveled)),
    wt |> transmute(article_id, team, evidence,
                    as_written = fmt_wt(win_total), alt_written = fmt_wt(win_total))
  ) |>
    left_join(select(articles, article_id, text), by = "article_id") |>
    mutate(value_in_text    = str_detect(text, fixed(as_written)) | str_detect(text, fixed(alt_written)),
           evidence_in_text = str_detect(str_squish(text), fixed(str_squish(evidence))),
           evidence_has_num = str_detect(evidence, fixed(as_written)) | str_detect(evidence, fixed(alt_written)))
  cc <- bind_rows(
    tr |> select(article_id, team, llm_value = miles_traveled, llm_tz = time_zones_crossed) |>
      full_join(parsed_travel, by = c("article_id", "team")),
    wt |> select(article_id, team, llm_value = win_total) |>
      full_join(parsed_wt, by = c("article_id", "team"))
  )
  c("Same team twice in one article" =
      nrow(bind_rows(tr, wt) |> filter(!is.na(team)) |> count(article_id, team) |> filter(n > 1)),
    "Value not in the article text"             = sum(!aud$value_in_text, na.rm = TRUE),
    "Evidence quote not in the article"         = sum(!aud$evidence_in_text, na.rm = TRUE),
    "Evidence quote does not contain the value" = sum(!aud$evidence_has_num, na.rm = TRUE),
    "Disagrees with the rule-based parse" =
      nrow(filter(cc, is.na(llm_value) | is.na(parsed_value) | llm_value != parsed_value |
                      (!is.na(parsed_tz) & coalesce(llm_tz != parsed_tz, TRUE)))),
    "Impossible miles, time zones, or win total" =
      sum(tr$miles_traveled < 5000 | tr$miles_traveled > 45000, na.rm = TRUE) +
      sum(tr$time_zones_crossed < 0 | tr$time_zones_crossed > 60, na.rm = TRUE) +
      sum(wt$win_total < 2.5 | wt$win_total > 13.5, na.rm = TRUE))
}

# On the real data, llm_checks() must give the same counts as the validation table.
baseline <- llm_checks(travel_all, wt_all)
stopifnot(
  baseline[["Same team twice in one article"]]            == nrow(rules[["LLM: same team twice in one article"]]),
  baseline[["Value not in the article text"]]             == nrow(rules[["LLM: value not in the article text (possible hallucination)"]]),
  baseline[["Evidence quote not in the article"]]         == nrow(rules[["LLM: evidence quote not found word for word in the article"]]),
  baseline[["Evidence quote does not contain the value"]] == nrow(rules[["LLM: evidence quote does not contain the extracted value"]]),
  baseline[["Disagrees with the rule-based parse"]]       == nrow(rules[["LLM: disagrees with the rule-based parse"]])
)
baseline
```

    ##             Same team twice in one article 
    ##                                          0 
    ##              Value not in the article text 
    ##                                          2 
    ##          Evidence quote not in the article 
    ##                                          0 
    ##  Evidence quote does not contain the value 
    ##                                          2 
    ##        Disagrees with the rule-based parse 
    ##                                          2 
    ## Impossible miles, time zones, or win total 
    ##                                          0

``` r
plants <- list(
  "Changed win total (2024 SBD Chiefs 11.5 -> 9.5)" = list(
    tr = travel_all,
    wt = wt_all |> mutate(win_total = if_else(article_id == "2024_wt_sbd" & team == "Kansas City Chiefs", 9.5, win_total))),
  "Made-up win total (2022 Yahoo: Browns 8.5, not in the article)" = list(
    tr = travel_all,
    wt = bind_rows(wt_all, filter(wt_all, article_id == "2022_wt_yahoo", team == "Kansas City Chiefs") |>
                     mutate(team = "Cleveland Browns", win_total = 8.5, evidence = "Cleveland Browns (8.5)"))),
  "Fake evidence quote (2023 Yahoo Seahawks)" = list(
    tr = travel_all |> mutate(evidence = if_else(article_id == "2023_yahoo" & team == "Seattle Seahawks",
                                                 "Total mileage: 31,600 miles, the most in the NFL", evidence)),
    wt = wt_all),
  "Transposed miles (2024 CBS Seahawks 25,797 -> 27,597)" = list(
    tr = travel_all |> mutate(miles_traveled = if_else(article_id == "2024_cbs" & team == "Seattle Seahawks", 27597, miles_traveled)),
    wt = wt_all),
  "Wrong time zones (2023 49ers Webzone Broncos 32 -> 23)" = list(
    tr = travel_all |> mutate(time_zones_crossed = if_else(article_id == "2023_49erswz" & team == "Denver Broncos", 23, time_zones_crossed)),
    wt = wt_all),
  "Duplicate row (2024 Bleacher Report Dolphins twice)" = list(
    tr = bind_rows(travel_all, filter(travel_all, article_id == "2024_br", team == "Miami Dolphins")),
    wt = wt_all)
)

planted_results <- imap_dfr(plants, \(p, error) {
  fired <- llm_checks(p$tr, p$wt) - baseline        # extra rows each rule flags vs. the real data
  tibble(error_planted = error,
         rules_that_caught_it = paste(names(fired)[fired > 0], collapse = "; "),
         caught = any(fired > 0))
})
knitr::kable(planted_results)
```

| error_planted | rules_that_caught_it | caught |
|:---|:---|:---|
| Changed win total (2024 SBD Chiefs 11.5 -\> 9.5) | Evidence quote does not contain the value; Disagrees with the rule-based parse | TRUE |
| Made-up win total (2022 Yahoo: Browns 8.5, not in the article) | Evidence quote not in the article; Disagrees with the rule-based parse | TRUE |
| Fake evidence quote (2023 Yahoo Seahawks) | Evidence quote not in the article | TRUE |
| Transposed miles (2024 CBS Seahawks 25,797 -\> 27,597) | Value not in the article text; Evidence quote does not contain the value; Disagrees with the rule-based parse | TRUE |
| Wrong time zones (2023 49ers Webzone Broncos 32 -\> 23) | Disagrees with the rule-based parse | TRUE |
| Duplicate row (2024 Bleacher Report Dolphins twice) | Same team twice in one article | TRUE |

``` r
stopifnot(all(planted_results$caught))              # knitting stops if a check ever misses one
c(planted = nrow(planted_results), caught = sum(planted_results$caught))
```

    ## planted  caught 
    ##       6       6

## Results

Two questions, same 96 team-seasons:

- Raw: do teams that travel more have worse records? (This mixes travel
  with team quality.)
- Against expectations: do teams that travel more fall short of their
  preseason win total? `wins_vs_vegas` = wins (scaled to 17 games, ties
  count as half) minus the win total.

Miles are compared within each season (z-score, where 0 = that season’s
average team), so all three seasons can be pooled.

``` r
c(team_seasons = nrow(final), with_miles = sum(final$has_travel), with_win_total = sum(final$has_win_total))
```

    ##   team_seasons     with_miles with_win_total 
    ##             96             96             96

``` r
cor_row <- function(df, x, y, label) {
  ct <- cor.test(df[[x]], df[[y]])
  tibble(cut = label, n = nrow(df), x = x, y = y, r = round(unname(ct$estimate), 3), p = round(ct$p.value, 3))
}
results <- bind_rows(
  cor_row(final, "miles_z", "win_pct",       "Raw: miles vs. win %"),
  cor_row(final, "miles_z", "road_win_pct",  "Raw: miles vs. road win %"),
  cor_row(final, "win_total", "wins_17",     "Check: Vegas win total vs. actual wins"),
  cor_row(final, "miles_z", "win_total",     "Confounder: miles vs. Vegas win total"),
  cor_row(final, "miles_z", "wins_vs_vegas", "Main: miles vs. wins vs. Vegas"),
  cor_row(final, "tz_z",    "wins_vs_vegas", "Main: time zones vs. wins vs. Vegas"),
  map_dfr(2022:2024, \(s) cor_row(filter(final, season == s), "miles_z", "wins_vs_vegas", paste(s, "only")))
)
knitr::kable(results)
```

| cut | n | x | y | r | p |
|:---|---:|:---|:---|---:|---:|
| Raw: miles vs. win % | 96 | miles_z | win_pct | -0.007 | 0.944 |
| Raw: miles vs. road win % | 96 | miles_z | road_win_pct | -0.012 | 0.910 |
| Check: Vegas win total vs. actual wins | 96 | win_total | wins_17 | 0.437 | 0.000 |
| Confounder: miles vs. Vegas win total | 96 | miles_z | win_total | 0.009 | 0.930 |
| Main: miles vs. wins vs. Vegas | 96 | miles_z | wins_vs_vegas | -0.014 | 0.894 |
| Main: time zones vs. wins vs. Vegas | 96 | tz_z | wins_vs_vegas | -0.020 | 0.843 |
| 2022 only | 32 | miles_z | wins_vs_vegas | -0.080 | 0.663 |
| 2023 only | 32 | miles_z | wins_vs_vegas | 0.177 | 0.332 |
| 2024 only | 32 | miles_z | wins_vs_vegas | -0.078 | 0.673 |

``` r
write_csv(results, "../data/processed/results_correlations.csv")

# Same question as a regression: win % explained by the Vegas expectation, plus miles.
model <- lm(win_pct ~ I(win_total / 17) + miles_z, data = final)
model_table <- broom::tidy(model) |> mutate(across(where(is.numeric), \(v) round(v, 4)))
knitr::kable(model_table)
```

| term            | estimate | std.error | statistic | p.value |
|:----------------|---------:|----------:|----------:|--------:|
| (Intercept)     |   0.1266 |    0.0815 |    1.5522 |   0.124 |
| I(win_total/17) |   0.7485 |    0.1595 |    4.6925 |   0.000 |
| miles_z         |  -0.0021 |    0.0176 |   -0.1209 |   0.904 |

``` r
write_csv(model_table, "../data/processed/results_regression.csv")

tiers <- final |>
  group_by(travel_tier) |>
  summarise(team_seasons = n(), avg_win_total = mean(win_total), avg_wins_17 = mean(wins_17),
            avg_wins_vs_vegas = mean(wins_vs_vegas), over_rate = mean(vegas_result == "Over"),
            win_pct = mean(win_pct), road_win_pct = mean(road_win_pct), .groups = "drop") |>
  arrange(match(travel_tier, c("Top 8 (most miles)", "Middle 16", "Bottom 8 (fewest miles)")))
knitr::kable(tiers, digits = 3)
```

| travel_tier | team_seasons | avg_win_total | avg_wins_17 | avg_wins_vs_vegas | over_rate | win_pct | road_win_pct |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Top 8 (most miles) | 24 | 8.708 | 8.833 | 0.125 | 0.542 | 0.520 | 0.490 |
| Middle 16 | 48 | 8.417 | 8.715 | 0.298 | 0.562 | 0.513 | 0.449 |
| Bottom 8 (fewest miles) | 24 | 8.417 | 7.760 | -0.656 | 0.375 | 0.456 | 0.420 |

``` r
write_csv(tiers, "../data/processed/results_tiers.csv")
top <- filter(final, travel_tier == "Top 8 (most miles)")
bot <- filter(final, travel_tier == "Bottom 8 (fewest miles)")
c(p_raw_win_top_vs_bottom   = t.test(top$win_pct, bot$win_pct)$p.value,
  p_vs_vegas_top_vs_bottom  = t.test(top$wins_vs_vegas, bot$wins_vs_vegas)$p.value)
```

    ##  p_raw_win_top_vs_bottom p_vs_vegas_top_vs_bottom 
    ##                0.2114977                0.3359734

### Do the source disagreements change the answer?

``` r
rez <- \(df) df |> group_by(season) |>
  mutate(miles_z = (miles_traveled - mean(miles_traveled)) / sd(miles_traveled)) |> ungroup() |>
  mutate(wins_vs_vegas = wins_17 - win_total)
alt_version <- final |>
  mutate(miles_traveled = if_else(travel_disputed & !is.na(alt_miles), alt_miles, miles_traveled),
         win_total = if_else(wt_disputed, alt_win_total, win_total)) |> rez()

sensitivity <- bind_rows(
  cor_row(final, "miles_z", "wins_vs_vegas",                       "Primary values (main result)"),
  cor_row(alt_version, "miles_z", "wins_vs_vegas",                 "Disputed rows use the second outlet"),
  cor_row(filter(final, !any_disputed), "miles_z", "wins_vs_vegas", "Disputed rows dropped")
)
knitr::kable(sensitivity)
```

| cut                                 |   n | x       | y             |      r |     p |
|:------------------------------------|----:|:--------|:--------------|-------:|------:|
| Primary values (main result)        |  96 | miles_z | wins_vs_vegas | -0.014 | 0.894 |
| Disputed rows use the second outlet |  96 | miles_z | wins_vs_vegas | -0.025 | 0.810 |
| Disputed rows dropped               |  85 | miles_z | wins_vs_vegas | -0.057 | 0.605 |

``` r
write_csv(sensitivity, "../data/processed/results_sensitivity.csv")
```

``` r
final |>
  ggplot(aes(miles_z, wins_vs_vegas)) +
  geom_hline(yintercept = 0, colour = "grey60") +
  geom_point(aes(colour = factor(season))) +
  geom_smooth(method = "lm", se = FALSE, colour = "grey30", linewidth = 0.6) +
  labs(title = "More travel vs. beating or missing the Vegas win total, 2022–2024",
       x = "Projected miles (z-score within season; 0 = average team)",
       y = "Wins vs. preseason win total", colour = "Season",
       caption = "Sources: Speros travel figures and late-preseason win totals (LLM-extracted from news articles); ESPN standings") +
  theme_minimal()
```

![](../figures/04-charts-1.png)<!-- -->

``` r
final |>
  ggplot(aes(travel_tier, wins_vs_vegas)) +
  geom_hline(yintercept = 0, colour = "grey60") +
  geom_boxplot(fill = "#dbe7f3") +
  labs(title = "Wins vs. Vegas by travel tier, 2022–2024 (96 team-seasons)", x = NULL,
       y = "Wins vs. preseason win total") +
  theme_minimal()
```

![](../figures/04-charts-2.png)<!-- -->
