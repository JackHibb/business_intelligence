05 Charts
================

- [Chart 1: Same travel, opposite seasons
  (2022)](#chart-1-same-travel-opposite-seasons-2022)
- [Chart 2: Who travels the most](#chart-2-who-travels-the-most)
- [Chart 3: More miles, same records](#chart-3-more-miles-same-records)
- [Chart 4: Vegas is a fair
  benchmark](#chart-4-vegas-is-a-fair-benchmark)
- [Chart 5: Travel doesn’t predict beating or missing
  Vegas](#chart-5-travel-doesnt-predict-beating-or-missing-vegas)
- [Chart 6: By travel tier](#chart-6-by-travel-tier)
- [Validation summary for the
  dashboard](#validation-summary-for-the-dashboard)

These are my charts, drawn in R first so I could check every number
before building them in Tableau. The finished versions are on [Tableau
Public](https://public.tableau.com/app/profile/jack.hibbard/viz/jack_travel_vs_vegas_public).
Each chart is also saved to `figures/`.

Blue = the 8 teams that traveled the most that season. Gray = everyone
else.

``` r
final <- read_csv("../data/processed/nfl_team_season_final.csv", show_col_types = FALSE) |>
  group_by(season) |>
  # plain-English travel measure: +0.4 = flew 40% more miles than that season's average team
  mutate(miles_vs_avg = miles_traveled / mean(miles_traveled) - 1) |>
  ungroup() |>
  mutate(top8 = travel_tier == "Top 8 (most miles)",
         highlight = if_else(top8, "8 most-traveled teams that season", "All other teams"))

accent <- "#257de0"; context <- "#b4b4b4"; ink <- "#191919"; ink2 <- "#666666"
src_line <- "Source: Speros travel projections and late-preseason win totals, LLM-extracted from news articles; ESPN standings. 96 team-seasons, 2022–2024."

theme_jack <- theme_minimal(base_size = 12, base_family = "Helvetica") +
  theme(plot.title = element_text(face = "bold", colour = ink, size = 15),
        plot.subtitle = element_text(colour = ink2, size = 11, margin = margin(b = 10)),
        plot.caption = element_text(colour = ink2, size = 8, hjust = 0),
        plot.title.position = "plot", plot.caption.position = "plot",
        axis.title = element_text(colour = ink2, size = 10),
        axis.text = element_text(colour = ink2),
        panel.grid.minor = element_blank(),
        panel.grid.major = element_line(colour = "#ececec", linewidth = 0.4),
        legend.position = "top", legend.justification = "left", legend.title = element_blank())

# Save the chart to figures/ and show that same file on the page
save_fig <- function(p, name, w = 9, h = 5.2) {
  ggsave(file.path("../figures", name), p, width = w, height = h, dpi = 200, bg = "white")
  knitr::include_graphics(file.path("../figures", name))
}
```

## Chart 1: Same travel, opposite seasons (2022)

``` r
hook <- final |>
  filter(season == 2022, team %in% c("Seattle Seahawks", "Denver Broncos")) |>
  mutate(label = paste0(team, "\n", scales::comma(miles_traveled), " miles (#", miles_rank, " in the NFL)"))
hook |> select(team, miles_traveled, miles_rank, win_total, wins, wins_vs_vegas)
```

    ## # A tibble: 2 × 6
    ##   team             miles_traveled miles_rank win_total  wins wins_vs_vegas
    ##   <chr>                     <dbl>      <dbl>     <dbl> <dbl>         <dbl>
    ## 1 Denver Broncos            27398          2      10.5     5          -5.5
    ## 2 Seattle Seahawks          29446          1       5.5     9           3.5

``` r
p1 <- ggplot(hook, aes(y = fct_reorder(label, miles_traveled))) +
  geom_segment(aes(x = win_total, xend = wins_17, yend = label), colour = context, linewidth = 1.2) +
  geom_point(aes(x = win_total), shape = 21, fill = "white", colour = ink2, size = 5, stroke = 1.2) +
  geom_point(aes(x = wins_17), colour = accent, size = 5) +
  geom_text(aes(x = win_total, label = paste0("Vegas: ", win_total)), vjust = -1.4, colour = ink2, size = 3.6) +
  geom_text(aes(x = wins_17, label = paste0("Won: ", wins)), vjust = -1.4, colour = ink, size = 3.6, fontface = "bold") +
  scale_x_continuous(limits = c(3, 12), breaks = seq(3, 12, 1)) +
  labs(title = "Two of 2022's most-traveled teams had opposite seasons",
       subtitle = "Preseason Vegas win total (open circle) vs. actual wins (blue)",
       x = "Wins", y = NULL, caption = src_line) +
  theme_jack + theme(panel.grid.major.y = element_blank())
save_fig(p1, "chart1_seahawks_vs_broncos.png", h = 3.6)
```

![](../figures/chart1_seahawks_vs_broncos.png)<!-- -->

## Chart 2: Who travels the most

``` r
p2 <- final |>
  arrange(season, miles_traveled) |>
  mutate(abbr_season = fct_inorder(paste(team_abbr, season, sep = "__"))) |>   # sort within each season
  ggplot(aes(miles_traveled, abbr_season, fill = highlight)) +
  geom_col(width = 0.75) +
  scale_y_discrete(labels = \(x) sub("__.*", "", x)) +
  facet_wrap(~season, scales = "free_y") +
  scale_fill_manual(values = c("8 most-traveled teams that season" = accent, "All other teams" = context)) +
  scale_x_continuous(labels = scales::label_comma(scale = 1e-3, suffix = "k"), expand = expansion(c(0, 0.05))) +
  labs(title = "The most-traveled teams fly 2.5–4.6× the miles of the least-traveled",
       subtitle = "Projected regular-season travel miles by team",
       x = "Miles", y = NULL, caption = src_line) +
  theme_jack + theme(axis.text.y = element_text(size = 6.5), panel.grid.major.y = element_blank())
save_fig(p2, "chart2_miles_by_team.png", w = 10, h = 8)
```

![](../figures/chart2_miles_by_team.png)<!-- -->

``` r
final |> group_by(season) |> summarise(min = min(miles_traveled), max = max(miles_traveled), ratio = round(max / min, 1))
```

    ## # A tibble: 3 × 4
    ##   season   min   max ratio
    ##    <dbl> <dbl> <dbl> <dbl>
    ## 1   2022  6442 29446   4.6
    ## 2   2023 11942 31600   2.6
    ## 3   2024 10550 26803   2.5

## Chart 3: More miles, same records

``` r
r_raw <- cor.test(final$miles_vs_avg, final$win_pct)
p3 <- ggplot(final, aes(miles_vs_avg, win_pct)) +
  geom_smooth(method = "lm", se = FALSE, colour = ink2, linewidth = 0.6, linetype = "dashed") +
  geom_point(aes(colour = highlight), size = 2.8, alpha = 0.9) +
  scale_colour_manual(values = c("8 most-traveled teams that season" = accent, "All other teams" = context)) +
  scale_y_continuous(labels = scales::percent) +
  annotate("text", x = 0.7, y = 0.08, hjust = 1, colour = ink, size = 3.8,
           label = sprintf("r = %.2f: no relationship", r_raw$estimate)) +
  scale_x_continuous(labels = \(v) sprintf("%+d%%", round(100 * v))) +
  labs(title = "More miles, same records",
       subtitle = "Each dot is one team in one season. The trend line is flat.",
       x = "Miles traveled vs. that season's average team (+50% = 50% more miles)", y = "Win % (regular season)", caption = src_line) +
  theme_jack
save_fig(p3, "chart3_miles_vs_win_pct.png")
```

![](../figures/chart3_miles_vs_win_pct.png)<!-- -->

## Chart 4: Vegas is a fair benchmark

``` r
r_vegas <- cor.test(final$win_total, final$wins_17)
p4 <- ggplot(final, aes(win_total, wins_17)) +
  geom_abline(slope = 1, intercept = 0, colour = ink2, linetype = "dashed", linewidth = 0.5) +
  geom_point(aes(colour = highlight), size = 2.8, alpha = 0.9, position = position_jitter(width = 0.08, height = 0, seed = 1)) +
  scale_colour_manual(values = c("8 most-traveled teams that season" = accent, "All other teams" = context)) +
  annotate("text", x = 4.2, y = 14.6, hjust = 0, colour = ink2, size = 3.4, label = "Above the line = beat Vegas") +
  annotate("text", x = 11.6, y = 2.6, hjust = 1, colour = ink2, size = 3.4, label = "Below = fell short") +
  annotate("text", x = 11.6, y = 1.4, hjust = 1, colour = ink, size = 3.8,
           label = sprintf("r = %.2f · average miss %.1f wins", r_vegas$estimate, mean(abs(final$wins_vs_vegas)))) +
  scale_x_continuous(breaks = 3:12) + scale_y_continuous(breaks = seq(0, 16, 2)) +
  labs(title = "Vegas already prices in how good a team is",
       subtitle = "Preseason win total vs. actual wins (17-game basis). Dashed line = won exactly what Vegas expected.",
       x = "Vegas preseason win total", y = "Actual wins", caption = src_line) +
  theme_jack
save_fig(p4, "chart4_vegas_vs_actual_wins.png")
```

![](../figures/chart4_vegas_vs_actual_wins.png)<!-- -->

## Chart 5: Travel doesn’t predict beating or missing Vegas

``` r
r_main <- cor.test(final$miles_vs_avg, final$wins_vs_vegas)
callouts <- final |>
  filter((season == 2022 & team %in% c("Seattle Seahawks", "Denver Broncos")) |
         (season == 2024 & team == "Los Angeles Chargers")) |>
  mutate(lab = paste(season, word(team, -1)))
p5 <- ggplot(final, aes(miles_vs_avg, wins_vs_vegas)) +
  geom_hline(yintercept = 0, colour = ink2, linewidth = 0.5) +
  geom_smooth(method = "lm", se = FALSE, colour = ink2, linewidth = 0.6, linetype = "dashed") +
  geom_point(aes(colour = highlight), size = 2.8, alpha = 0.9) +
  geom_text(data = callouts, aes(label = lab), colour = ink, size = 3.3, nudge_x = 0.03, nudge_y = 0.45, hjust = 0) +
  scale_colour_manual(values = c("8 most-traveled teams that season" = accent, "All other teams" = context)) +
  annotate("text", x = -0.6, y = 7.2, hjust = 0, colour = ink, size = 3.8,
           label = sprintf("r = %.2f: no relationship", r_main$estimate)) +
  scale_x_continuous(limits = c(NA, 0.95), labels = \(v) sprintf("%+d%%", round(100 * v))) +
  scale_y_continuous(breaks = seq(-6, 8, 2), labels = \(v) ifelse(v > 0, paste0("+", v), v)) +
  labs(title = "Heavy travelers beat Vegas as often as anyone",
       subtitle = "Above the line at 0 = won more than Vegas expected. The trend line lies on it.",
       x = "Miles traveled vs. that season's average team (+50% = 50% more miles)",
       y = "Wins above (+) or below (-) the Vegas win total", caption = src_line) +
  theme_jack
save_fig(p5, "chart5_miles_vs_wins_vs_vegas.png")
```

![](../figures/chart5_miles_vs_wins_vs_vegas.png)<!-- -->

## Chart 6: By travel tier

``` r
tiers <- final |>
  group_by(travel_tier) |>
  summarise(n = n(), avg = mean(wins_vs_vegas), over = mean(vegas_result == "Over"), .groups = "drop") |>
  mutate(travel_tier = factor(travel_tier, c("Top 8 (most miles)", "Middle 16", "Bottom 8 (fewest miles)")),
         label = sprintf("%+.1f wins · %d%% beat Vegas", avg, round(100 * over)))
tiers
```

    ## # A tibble: 3 × 5
    ##   travel_tier                 n    avg  over label                     
    ##   <fct>                   <int>  <dbl> <dbl> <chr>                     
    ## 1 Bottom 8 (fewest miles)    24 -0.656 0.375 -0.7 wins · 38% beat Vegas
    ## 2 Middle 16                  48  0.298 0.562 +0.3 wins · 56% beat Vegas
    ## 3 Top 8 (most miles)         24  0.125 0.542 +0.1 wins · 54% beat Vegas

``` r
p_tier <- t.test(final$wins_vs_vegas[final$travel_tier == "Top 8 (most miles)"],
                 final$wins_vs_vegas[final$travel_tier == "Bottom 8 (fewest miles)"])$p.value
tier_levels <- c("Top 8 (most miles)", "Middle 16", "Bottom 8 (fewest miles)")
# Each team-season is a dot (spread vertically so equal values don't hide each other); the black tick
# is the tier average. ISA 401 Class 20: don't show a mean as a bar; show the points.
p6 <- final |>
  mutate(travel_tier = factor(travel_tier, rev(tier_levels))) |>
  ggplot(aes(wins_vs_vegas, travel_tier)) +
  geom_vline(xintercept = 0, colour = ink2, linewidth = 0.5) +
  geom_point(aes(colour = highlight), size = 2.4, alpha = 0.85,
             position = position_jitter(width = 0, height = 0.18, seed = 1)) +
  geom_point(data = tiers |> mutate(travel_tier = factor(travel_tier, rev(tier_levels))),
             aes(avg, travel_tier), shape = "|", size = 12, colour = ink) +
  geom_text(data = tiers |> mutate(travel_tier = factor(travel_tier, rev(tier_levels))),
            aes(avg, travel_tier, label = label), nudge_y = 0.36, colour = ink, size = 3.5) +
  scale_colour_manual(values = c("8 most-traveled teams that season" = accent, "All other teams" = context)) +
  scale_x_continuous(breaks = seq(-6, 8, 2), labels = \(v) ifelse(v > 0, paste0("+", v), v)) +
  labs(title = "The 8 most-traveled teams beat their win totals 54% of the time; the least-traveled 38%",
       subtitle = sprintf("Each dot = one team-season; black tick = tier average. Top 8 vs. bottom 8: p = %.2f, not significant.", p_tier),
       x = "Wins above (+) or below (-) the Vegas win total", y = NULL, caption = src_line) +
  theme_jack + theme(panel.grid.major.y = element_blank(), plot.title = element_text(size = 13.5))
save_fig(p6, "chart6_travel_tiers.png")
```

![](../figures/chart6_travel_tiers.png)<!-- -->

## Validation summary for the dashboard

``` r
checks <- tribble(
  ~Check, ~Result,
  "LLM vs. rule-based (regex) read", "381 of 383 numbers match (the other 2: the LLM correctly did math the article implied)",
  "Evidence quotes", "383 of 383 found word for word in the article",
  "Planted errors", "6 of 6 caught",
  "Second outlet per season (win totals)", "Exact for 26–27 teams a season, rest within 1 win (r = 0.98)",
  "Re-run from scratch", "Every mile and win total identical",
  "Records vs. Wikipedia (2022)", "32 of 32 W-L-T match"
)
knitr::kable(checks)
```

| Check | Result |
|:---|:---|
| LLM vs. rule-based (regex) read | 381 of 383 numbers match (the other 2: the LLM correctly did math the article implied) |
| Evidence quotes | 383 of 383 found word for word in the article |
| Planted errors | 6 of 6 caught |
| Second outlet per season (win totals) | Exact for 26–27 teams a season, rest within 1 win (r = 0.98) |
| Re-run from scratch | Every mile and win total identical |
| Records vs. Wikipedia (2022) | 32 of 32 W-L-T match |

``` r
write_csv(checks, "../data/processed/tableau_validation_checks.csv")
```
