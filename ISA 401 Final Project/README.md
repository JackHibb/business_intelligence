# Jack's part: NFL travel vs. Vegas win totals (2022–2024)

ISA 401 final project, Team 2, Section A. This folder is my part of the project: the LLM
extraction, plus the code that cleans, merges, and checks it.

- **Team repository:** [rauscher0726/ISA-401-Final-Project](https://github.com/rauscher0726/ISA-401-Final-Project)
  (my part is the `jack-hibbard/` folder there; this is a copy)
- **Team dashboard:** [Tableau Public story](https://public.tableau.com/app/profile/evan.ticar/viz/ISA401ProjectNFLData/Story1)
- **My charts:** [Tableau Public](https://public.tableau.com/app/profile/jack.hibbard/viz/jack_travel_vs_vegas_public)

**My question:** do the teams that travel the most fall short of what Vegas expected them to win?
Raw records mix travel up with how good a team is, since a lot of the teams that fly the most are
good West Coast teams. A preseason win total already accounts for that, so I compare each team's
actual wins to its win total.

**What I found:** no. Travel doesn't predict beating or missing the win total (r = −0.01,
p = 0.89). The 8 most-traveled teams each season beat their win total 54% of the time, and the 8
least-traveled only 38%. That gap isn't significant (p = 0.34), but it's the opposite of
"travel hurts."

## What's in this folder

```
jack-hibbard/
├── markdowns/         the code, run in order 01 → 05
├── data/raw/          what I collected: the article list, the LLM output, ESPN records
├── data/processed/    cleaned data, the final dataset, and the results
└── figures/           the charts as PNGs
```

Each step in `markdowns/` has two files: the `.Rmd` is the code, and the `.md` is the same code
with its output and charts, which GitHub shows like a web page. **On GitHub, click the `.md`.**

| If you want… | Open |
|---|---|
| The code, step by step | [01_acquire](markdowns/01_acquire.md) → [02_clean](markdowns/02_clean.md) → [03_merge](markdowns/03_merge.md) → [04_validate](markdowns/04_validate.md) → [05_charts](markdowns/05_charts.md) |
| How the LLM is set up | [01_acquire](markdowns/01_acquire.md), section "Source 3" |
| Proof the LLM numbers are right | [04_validate](markdowns/04_validate.md), "Validation table" and "Planted-error test" |
| The results | [04_validate](markdowns/04_validate.md), "Results" |
| The final dataset | [nfl_team_season_final.csv](data/processed/nfl_team_season_final.csv) |
| The finished charts | [Tableau Public](https://public.tableau.com/app/profile/jack.hibbard/viz/jack_travel_vs_vegas_public) |

## How to run it

1. Install the packages once:
   `install.packages(c("tidyverse", "httr2", "rvest", "ellmer", "broom", "scales", "rmarkdown"))`
2. Open each file in `markdowns/` in RStudio and click **Knit**, in order from 01 to 05.

You don't need an API key. The LLM results are already saved in `data/raw/`, so the model only
gets called for an article that isn't in there yet. (If you ever need one, put
`OPENAI_API_KEY=your-key` in a `.Renviron` file in this folder. It's git-ignored.) Step 01 needs
internet, because it downloads the articles and the ESPN records again. I don't keep the full
article text in this repo since it's someone else's writing.

I used R 4.6.1.

## Data sources

| Source | Method | One row is |
|---|---|---|
| Travel articles: Yahoo (2022), Yahoo Sports (2023), CBS Sports (2024), plus a second outlet each year to check them | Web scraping, then LLM extraction | One team's projected miles and time zones in one season |
| Win-total articles: Yahoo/Tipico (2022), Bleacher Report/DraftKings (2023), SportsBettingDime/DraftKings (2024), plus a second outlet each year | Web scraping, then LLM extraction | One team's over/under win total in one season |
| [ESPN standings API](https://site.api.espn.com/apis/v2/sports/football/nfl/standings) | API (a placeholder for Andrew's API part) | One team's record in one season |

The article links are in [`data/raw/articles_index.csv`](data/raw/articles_index.csv). The LLM is
OpenAI's `gpt-5.6-luna` through the `ellmer` package.

## The final dataset

[`data/processed/nfl_team_season_final.csv`](data/processed/nfl_team_season_final.csv): one row
per team per season, 96 rows and 49 columns, with no missing miles or win totals.

| Columns | What they are |
|---|---|
| `season`, `team`, `conference` | Who and when |
| `wins`, `losses`, `ties`, `win_pct`, `home_*`, `road_*`, `point_diff` | The team's record (ESPN) |
| `miles_traveled`, `time_zones_crossed`, `miles_rank`, `travel_tier` | Travel (LLM), with a rank and Top 8 / Middle 16 / Bottom 8 group within each season |
| `win_total` | The preseason over/under (LLM) |
| `wins_vs_vegas`, `vegas_result` | Wins (scaled to 17 games) minus the win total, and Over / Under |
| `*_source`, `*_url`, `*_evidence` | Which article each number came from and the exact quote |
| `alt_*`, `*_disputed`, `wt_filled_from_secondary` | The second outlet's numbers and the flags for when they disagree |

`wt_` means win total. [`tableau_nfl_travel_vegas.csv`](data/processed/tableau_nfl_travel_vegas.csv)
is the same data with readable column names, which is what Tableau uses.

## Problems I ran into

- **2022 Browns:** the main article had no win total for them (it was off the board while Deshaun
  Watson's suspension was still undecided), so I used Sports Illustrated's 9.5 and flagged it.
- **2022 Chiefs:** two copies of the travel list disagree by exactly 1,000 miles (17,746 vs.
  16,746). The second one fits the article's own ranking, so the first is probably a typo. Flagged.
- **2023 travel:** two outlets disagree on 10 teams. Yahoo's 2023 Buccaneers number is the same
  as its 2022 one, so it looks copied over. All 10 are flagged.
- **2022 Bills and Bengals** played 16 games because their game was cancelled, so their wins are
  scaled to 17 before comparing to the win total.

I reran the results with the flagged rows swapped for the other outlet's numbers and with them
dropped. The answer doesn't change.

## Validation

[`04_validate`](markdowns/04_validate.md) checks every LLM number against its article, against a
regex parser that doesn't use the LLM, and against a second outlet, then runs 17 rules (impossible
values, duplicates, failed joins, and so on). The full table is in
[`validation_table.csv`](data/processed/validation_table.csv).

- The regex parser agrees with the LLM on 381 of 383 numbers. The other 2 are spots where the LLM
  did math the article implied ("top the 17,000-mile mark by 204" → 17,204), and it got them right.
- All 383 evidence quotes appear word for word in their article.
- No impossible values, duplicates, or failed joins.
- **Planted-error test:** I planted six kinds of mistakes in a copy of the LLM output (a changed
  win total, a made-up one, a fake quote, swapped digits, wrong time zones, a duplicate row) and
  the checks caught all six. If one ever slips through, 04 stops and won't knit.
- I also checked the 2022 records by hand against Wikipedia: 32 of 32 match.

## Limitations

- The miles are projected straight-line distances between stadiums, not real flights.
- Each win total is one sportsbook's line from late preseason. Books can differ by about half a win.
- Vegas misses by about 2.4 wins on average, so with 96 team-seasons, an effect smaller than about
  one win wouldn't show up.
