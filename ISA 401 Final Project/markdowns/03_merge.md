03 Merge
================

- [Keys](#keys)
- [Join](#join)
- [Check the join](#check-the-join)
- [Save the final dataset](#save-the-final-dataset)

``` r
standings  <- read_csv("../data/processed/standings_clean.csv", show_col_types = FALSE)
travel     <- read_csv("../data/processed/travel_clean.csv", show_col_types = FALSE)
win_totals <- read_csv("../data/processed/win_totals_clean.csv", show_col_types = FALSE)
```

## Keys

`team` + `season`. Since the LLM had to use ESPN’s 32 team names, the
names already match and no fuzzy matching is needed. It should be
one-to-one: 96 rows (32 teams × 3 seasons).

## Join

I start from the records table, so every team-season stays in the final
data even if a travel number or win total were missing (it would show up
as `NA` instead of getting dropped).

``` r
final <- standings |>
  left_join(travel,     by = c("team", "season"), relationship = "one-to-one") |>
  left_join(win_totals, by = c("team", "season"), relationship = "one-to-one") |>
  mutate(
    has_travel    = !is.na(miles_traveled),
    has_win_total = !is.na(win_total),
    travel_tier = case_when(
      miles_rank <= 8  ~ "Top 8 (most miles)",
      miles_rank >= 25 ~ "Bottom 8 (fewest miles)",
      !is.na(miles_rank) ~ "Middle 16"
    ),
    # Wins vs. Vegas: actual wins (ties = half) minus the preseason win total. The 2022 Bills and
    # Bengals played 16 games (cancelled game), so wins are scaled to a 17-game season first.
    wins_17         = win_pct * 17,
    wins_vs_vegas   = wins_17 - win_total,
    vegas_result    = case_when(wins_vs_vegas > 0 ~ "Over", wins_vs_vegas < 0 ~ "Under", TRUE ~ "Push"),
    any_disputed    = coalesce(travel_disputed, FALSE) | coalesce(wt_disputed, FALSE)
  ) |>
  relocate(miles_traveled, miles_rank, miles_z, time_zones_crossed, tz_z, travel_tier,
           win_total, wins_17, wins_vs_vegas, vegas_result, .after = team_abbr)
```

## Check the join

``` r
tibble(step = c("records (spine)", "after + travel + win totals"), rows = c(nrow(standings), nrow(final)))
```

    ## # A tibble: 2 × 2
    ##   step                         rows
    ##   <chr>                       <int>
    ## 1 records (spine)                96
    ## 2 after + travel + win totals    96

``` r
# Rows from either LLM table that found no record: should be zero
bind_rows(anti_join(travel, standings, by = c("team", "season")) |> mutate(table = "travel"),
          anti_join(win_totals, standings, by = c("team", "season")) |> mutate(table = "win totals")) |>
  select(table, season, team)
```

    ## # A tibble: 0 × 3
    ## # ℹ 3 variables: table <chr>, season <dbl>, team <chr>

``` r
final |> group_by(season) |>
  summarise(rows = n(), with_miles = sum(has_travel), with_tz = sum(!is.na(time_zones_crossed)),
            with_win_total = sum(has_win_total), overs = sum(vegas_result == "Over"))
```

    ## # A tibble: 3 × 6
    ##   season  rows with_miles with_tz with_win_total overs
    ##    <dbl> <int>      <int>   <int>          <int> <int>
    ## 1   2022    32         32      32             32    18
    ## 2   2023    32         32      32             32    15
    ## 3   2024    32         32      32             32    16

## Save the final dataset

One row = one NFL team in one regular season (2022–2024): record, home
and road splits, projected miles and time zones, the preseason win
total, and wins vs. Vegas. Every LLM value keeps its source article and
evidence quote.

``` r
write_csv(final, "../data/processed/nfl_team_season_final.csv")
c(rows = nrow(final), cols = ncol(final))
```

    ## rows cols 
    ##   96   49

Below is a slimmer copy with readable column names for Tableau (no long
text columns):

``` r
tableau <- final |>
  transmute(Season = season, Team = team, Abbr = team_abbr, Conference = conference,
            `Miles Traveled` = miles_traveled, `Miles Rank` = miles_rank, `Travel Tier` = travel_tier,
            `Miles (z, within season)` = round(miles_z, 3), `Time Zones Crossed` = time_zones_crossed,
            `Vegas Win Total` = win_total, Wins = wins, Losses = losses, Ties = ties,
            `Wins (17-game basis)` = round(wins_17, 2), `Wins vs Vegas` = round(wins_vs_vegas, 2),
            `Result vs Vegas` = vegas_result, `Win %` = round(win_pct, 3),
            `Home Win %` = round(home_win_pct, 3), `Road Win %` = round(road_win_pct, 3),
            `Point Differential` = point_diff, `Travel Source` = travel_source,
            `Win Total Source` = wt_source, `Source Flag` = any_disputed)
write_csv(tableau, "../data/processed/tableau_nfl_travel_vegas.csv")
dim(tableau)
```

    ## [1] 96 23
