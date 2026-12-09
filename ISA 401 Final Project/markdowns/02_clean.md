02 Clean and Transform
================

- [Read the raw data](#read-the-raw-data)
- [Records (placeholder for Andrew’s API
  source)](#records-placeholder-for-andrews-api-source)
- [LLM extractions](#llm-extractions)
  - [Travel](#travel)
  - [Win totals](#win-totals)
- [Save the cleaned data](#save-the-cleaned-data)

## Read the raw data

``` r
standings_raw <- read_csv("../data/raw/standings_raw.csv", show_col_types = FALSE)
articles      <- read_csv("../data/raw/articles_index.csv", show_col_types = FALSE)

read_llm <- function(path) {
  if (!file.exists(path)) stop("Run 01_acquire.Rmd first: ", path, " is missing.")
  read_csv(path, show_col_types = FALSE) |> filter(article_id %in% articles$article_id)
}
travel_raw <- read_llm("../data/raw/llm_travel_extracted.csv")
wt_raw     <- read_llm("../data/raw/llm_win_totals_extracted.csv")
```

## Records (placeholder for Andrew’s API source)

Home and road records come in as text, like `"5-4"` or `"5-3-1"` with a
tie, so I split them into numbers and compute win percentages. A tie
counts as half a win, same as the NFL does it.

In 2022 the Bills–Bengals game in Week 17 was cancelled after Damar
Hamlin’s cardiac arrest, so those two teams only played 16 games. Win
percentage handles that, and so does the wins-vs-Vegas number in `03`.

``` r
split_record <- function(x, prefix) {
  tibble(x = x) |>
    separate_wider_delim(x, "-", names = c("w", "l", "t"), too_few = "align_start") |>
    mutate(across(everything(), \(v) as.integer(replace_na(v, "0")))) |>
    rename_with(\(n) paste0(prefix, c(w = "_wins", l = "_losses", t = "_ties")[n]))
}

standings <- standings_raw |>
  bind_cols(split_record(standings_raw$home, "home"), split_record(standings_raw$road, "road")) |>
  mutate(
    across(c(wins, losses, ties, point_diff), as.integer),
    games         = wins + losses + ties,
    win_pct       = (wins + 0.5 * ties) / games,
    road_games    = road_wins + road_losses + road_ties,
    road_win_pct  = (road_wins + 0.5 * road_ties) / road_games,
    home_win_pct  = (home_wins + 0.5 * home_ties) / (home_wins + home_losses + home_ties)
  ) |>
  select(season, conference, team, team_abbr, games, wins, losses, ties, win_pct,
         home_wins, home_losses, home_ties, home_win_pct,
         road_wins, road_losses, road_ties, road_games, road_win_pct, point_diff)

glimpse(standings)
```

    ## Rows: 96
    ## Columns: 19
    ## $ season       <dbl> 2022, 2022, 2022, 2022, 2022, 2022, 2022, 2022, 2022, 202…
    ## $ conference   <chr> "AFC", "AFC", "AFC", "AFC", "AFC", "AFC", "AFC", "AFC", "…
    ## $ team         <chr> "Buffalo Bills", "Cincinnati Bengals", "Jacksonville Jagu…
    ## $ team_abbr    <chr> "BUF", "CIN", "JAX", "LAC", "BAL", "MIA", "PIT", "NE", "N…
    ## $ games        <int> 16, 16, 17, 17, 17, 17, 17, 17, 17, 17, 17, 17, 17, 17, 1…
    ## $ wins         <int> 13, 12, 9, 10, 10, 9, 9, 8, 7, 7, 7, 6, 5, 4, 3, 14, 13, …
    ## $ losses       <int> 3, 4, 8, 7, 7, 8, 8, 9, 10, 10, 10, 11, 12, 12, 13, 3, 4,…
    ## $ ties         <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, …
    ## $ win_pct      <dbl> 0.8125000, 0.7500000, 0.5294118, 0.5882353, 0.5882353, 0.…
    ## $ home_wins    <int> 7, 6, 5, 5, 5, 6, 4, 4, 3, 3, 4, 4, 4, 2, 0, 7, 8, 8, 5, …
    ## $ home_losses  <int> 1, 1, 3, 3, 3, 2, 4, 4, 5, 5, 4, 4, 4, 6, 7, 1, 1, 1, 4, …
    ## $ home_ties    <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, …
    ## $ home_win_pct <dbl> 0.8750000, 0.8571429, 0.6250000, 0.6250000, 0.6250000, 0.…
    ## $ road_wins    <int> 6, 6, 4, 5, 5, 3, 5, 4, 4, 4, 3, 2, 1, 2, 3, 7, 5, 5, 3, …
    ## $ road_losses  <int> 2, 3, 5, 4, 4, 6, 4, 5, 5, 5, 6, 7, 8, 6, 6, 2, 3, 3, 5, …
    ## $ road_ties    <int> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, …
    ## $ road_games   <int> 8, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 8, 8, 8, …
    ## $ road_win_pct <dbl> 0.7500000, 0.6666667, 0.4444444, 0.5555556, 0.5555556, 0.…
    ## $ point_diff   <int> 169, 96, 54, 7, 35, -2, -38, 17, -20, -61, -20, -23, -72,…

## LLM extractions

The schema already made sure the team names and numbers are valid. Here
I add each row’s article details and save two tables per dataset:

- all articles: every row from every article, used to check the LLM in
  `04`
- primary only: one row per team per season, the values I actually
  analyze. The second outlet’s number is attached in the `alt_*`
  columns, with a `*_disputed` flag when the two don’t match.

``` r
# A team listed twice by one article can't be merged one-to-one. Stop here with a clear
# message instead of producing a dataset (or leaving an older one that looks fine).
stop_on_dups <- function(df) {
  dups <- df |> filter(!is.na(team)) |> count(article_id, team) |> filter(n > 1)
  if (nrow(dups) > 0) {
    file.remove(list.files("../data/processed", full.names = TRUE))   # no stale outputs left behind
    stop("The LLM returned the same team twice in one article: ",
         paste(dups$article_id, dups$team, collapse = "; "),
         ". Re-extract that article (delete its rows from the llm_*_extracted.csv file and re-knit 01).")
  }
  df
}
with_article <- \(df) df |>
  left_join(select(articles, article_id, season, role, outlet, url), by = "article_id") |>
  stop_on_dups()
```

### Travel

Total miles change from season to season (there are more international
games lately), so I also add each team’s rank and z-score within its
season. That way 2022–2024 can be compared together.

``` r
travel_all <- travel_raw |> with_article() |>
  select(article_id, season, role, outlet, team, miles_traveled, time_zones_crossed,
         evidence, league_total_stated, url, extracted_on, model)

travel <- travel_all |>
  filter(role == "primary") |>
  group_by(season) |>
  mutate(teams_reported = n(),
         miles_rank     = min_rank(desc(miles_traveled)),
         miles_z        = (miles_traveled - mean(miles_traveled)) / sd(miles_traveled),
         tz_z           = (time_zones_crossed - mean(time_zones_crossed)) / sd(time_zones_crossed)) |>
  ungroup() |>
  rename(travel_source = outlet, travel_url = url, travel_evidence = evidence) |>
  left_join(travel_all |> filter(role == "secondary") |>
              select(season, team, alt_travel_source = outlet, alt_miles = miles_traveled,
                     alt_tz = time_zones_crossed),
            by = c("season", "team"), relationship = "one-to-one") |>
  mutate(travel_disputed = coalesce(alt_miles != miles_traveled, FALSE) |
                           coalesce(alt_tz != time_zones_crossed, FALSE)) |>
  select(season, team, miles_traveled, miles_rank, miles_z, time_zones_crossed, tz_z,
         teams_reported, travel_source, travel_url, travel_evidence,
         alt_travel_source, alt_miles, alt_tz, travel_disputed)

travel |> group_by(season) |>
  summarise(teams = n(), with_tz = sum(!is.na(time_zones_crossed)),
            with_second_copy = sum(!is.na(alt_miles)), disputed = sum(travel_disputed))
```

    ## # A tibble: 3 × 5
    ##   season teams with_tz with_second_copy disputed
    ##    <dbl> <int>   <int>            <int>    <int>
    ## 1   2022    32      32               32        1
    ## 2   2023    32      32               32       10
    ## 3   2024    32      32               32        0

### Win totals

Two outlets’ lines can be a half or a full win apart (different
sportsbook, different day), so `wt_disputed` only flags gaps bigger than
one win. Smaller gaps are normal.

``` r
wt_all <- wt_raw |> with_article() |>
  select(article_id, season, role, outlet, team, win_total, evidence, url, extracted_on, model)

wt_primary   <- wt_all |> filter(role == "primary")
wt_secondary <- wt_all |> filter(role == "secondary")

# If the primary article has no line for a team (2022: the Browns were "off the board" at Tipico
# while Deshaun Watson's suspension was unsettled), use the secondary article's line instead and
# mark the row `wt_filled_from_secondary`.
wt_fill <- wt_secondary |> anti_join(wt_primary, by = c("season", "team"))
wt_fill |> select(season, team, outlet, win_total, evidence)
```

    ## # A tibble: 1 × 5
    ##   season team             outlet                   win_total evidence           
    ##    <dbl> <chr>            <chr>                        <dbl> <chr>              
    ## 1   2022 Cleveland Browns Sports Illustrated (9/2)       9.5 Over/under 9.5: Un…

``` r
win_totals <- bind_rows(wt_primary |> mutate(wt_filled_from_secondary = FALSE),
                        wt_fill    |> mutate(wt_filled_from_secondary = TRUE)) |>
  left_join(count(wt_primary, season, name = "wt_teams_reported"), by = "season") |>
  rename(wt_source = outlet, wt_url = url, wt_evidence = evidence) |>
  left_join(wt_secondary |> select(season, team, alt_wt_source = outlet, alt_win_total = win_total),
            by = c("season", "team"), relationship = "one-to-one") |>
  mutate(alt_win_total = if_else(wt_filled_from_secondary, NA_real_, alt_win_total),   # no self-comparison
         alt_wt_source = if_else(wt_filled_from_secondary, NA_character_, alt_wt_source),
         wt_gap = win_total - alt_win_total,
         wt_disputed = coalesce(abs(wt_gap) > 1, FALSE)) |>
  select(season, team, win_total, wt_teams_reported, wt_source, wt_url, wt_evidence,
         wt_filled_from_secondary, alt_wt_source, alt_win_total, wt_gap, wt_disputed)

win_totals |> group_by(season) |>
  summarise(teams = n(), sum_of_totals = sum(win_total), with_second_line = sum(!is.na(alt_win_total)),
            exact_match = sum(wt_gap == 0, na.rm = TRUE), disputed = sum(wt_disputed))
```

    ## # A tibble: 3 × 6
    ##   season teams sum_of_totals with_second_line exact_match disputed
    ##    <dbl> <int>         <dbl>            <int>       <int>    <int>
    ## 1   2022    32           273               31          26        0
    ## 2   2023    32           272               32          27        0
    ## 3   2024    32           270               32          27        0

## Save the cleaned data

``` r
write_csv(standings,  "../data/processed/standings_clean.csv")
write_csv(travel_all, "../data/processed/travel_all_articles.csv")
write_csv(travel,     "../data/processed/travel_clean.csv")
write_csv(wt_all,     "../data/processed/win_totals_all_articles.csv")
write_csv(win_totals, "../data/processed/win_totals_clean.csv")
```
