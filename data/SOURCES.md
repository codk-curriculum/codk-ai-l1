# Data sources

All values are real. Clean versions (true values) are in `sheets/csv/`.

## Phones (8 models, 2023-2024)

Launch prices (US, in US dollars, rounded to the nearest dollar) and specs from the makers' announcements as reported by Android Authority, PhoneArena, Tom's Guide, Droid Life and GSMArena. battery_mah = rated battery capacity; camera_mp = main rear camera.

## Premier League players, season 2023-24

FBref player statistics, via the ISAR R package (rtelmore/ISAR on GitHub, epl_player_stats_2024). matches = league matches played; goals = league goals; age = age in the 2023-24 season as listed by FBref.

## Family films (rated G or PG), 1975-2013

FiveThirtyEight 'Bechdel' film data with IMDb details (rfordatascience/tidytuesday, 2021-03-09, movies.csv). rating = IMDb rating when the data was collected (2014); minutes = running time; genre = first genre listed.

## Google Play apps (snapshot from November 2018)

Google Play Store data, November 2018 (schlende/practical-pandas-projects on GitHub, google-play-store-11-2018.csv). rating = average star rating; installs_m = at least this many million installs (Google Play's install band); price_usd = price in US dollars.

## Monthly climate averages: Cairo and Dubai

Cairo: Cairo International Airport, NOAA / WMO normals 1991-2020 (temperature, rain days) and Danish Meteorological Institute (sunshine, 1931-1960), as tabled on Wikipedia 'Climate of Egypt'. Dubai: Dubai International Airport, NOAA normals 1991-2020, as tabled on Wikipedia 'Climate of Dubai'. avg_temp_c = daily mean temperature; rain_days = average days with at least 1 mm of rain; sunshine_hours = average hours of sunshine in the month.

## Raw files used

- `https://raw.githubusercontent.com/rtelmore/ISAR/master/data/epl_player_stats_2024.rda` (FBref, 2023-24)
- `https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2021/2021-03-09/movies.csv`
- `https://raw.githubusercontent.com/schlende/practical-pandas-projects/master/datasets/google-play-store-11-2018.csv`
- Wikipedia: *Climate of Egypt* (Cairo International Airport table) and *Climate of Dubai* (Dubai International Airport 1991–2020 table), read 2026-11-28
- Phones: Android Authority, PhoneArena, Tom's Guide, Droid Life, GSMArena and Samsung US Newsroom pages on the Galaxy A15 5G, Galaxy S24 series, iPhone 15 series, Pixel 8a and OnePlus 12, read 2026-11-28

The build script `build_s01.py` (instructor repo, `tools/`) rebuilds every file from these sources.

---

# Session 2 files

| File | Rows | Source | Notes |
|---|---|---|---|
| `phones.csv` | 200 | `cleaned_all_phones.csv` (GitHub: areebaa063/Phones-Price-Predictions-Model; a phone-specs and price table for 2016–2023 also used in a 2023 George Washington University course project) | Phones announced 2021–2023 from 10 brands; `price_usd` = price recorded in that dataset (market price, not the launch price); rounded to whole dollars. The original collector is not named in the repository — a good example for the Session 3 dataset card. |
| `players_2023_24.csv` | 200 | FBref via ISAR (`epl_player_stats_2024.rda`) | The 200 players with the most minutes |
| `players_2024_25.csv` | 200 | FBref via ISAR (`epl_player_stats_2025.rda`) | Homework file |
| `films_family.csv` | 200 | tidytuesday 2021-03-09 `movies.csv` | Rated G or PG, no horror/thriller/crime/war genres; the 200 with the most IMDb votes |
| `films_family_more.csv` | 74 | same | The remaining family films; homework file |
| `apps.csv` | 200 | Google Play, November 2018 | Kid-safe categories and titles only; at least 1 million installs; the 200 with the most ratings |
| `apps_more.csv` | 150 | same | Next 150; homework file |
| `weather_cities.csv` | 204 | Wikipedia *List of cities by average temperature* (°C = average of daily highs and lows) + *List of cities by sunshine duration*, read 2026-11-28 | 17 cities in the Middle East and North Africa that appear in both lists × 12 months |
| `weather_more_cities.csv` | 168 | Wikipedia *List of cities by average temperature* | 14 more cities (temperature only); homework file |

---

# Session 3 files

| File | Source | Licence | Notes |
|---|---|---|---|
| `teaching/phones_teaching.csv` | `phones.csv` | — | Teaching version: one price typed as text (see `teaching/PLANTED.md`) |
| `backup/fpl_players_2023_24.csv`, `backup/fpl_players_2024_25.csv` | github.com/vaastav/Fantasy-Premier-League (`data/<season>/cleaned_players.csv`) | MIT | Unchanged copies, in case the page is down |
| `backup/pixar_films.csv`, `backup/pixar_public_response.csv` | github.com/rfordatascience/tidytuesday (2025-03-11) — from the `pixarfilms` R package by Eric Leung | CC0 | Unchanged copies; the data has real errors (see the S3 answer key) |
| `backup/global_temp_annual.csv`, `backup/global_temp_monthly.csv` | github.com/datasets/global-temp (Datahub core datasets; NASA GISTEMP and NOAA GCAG) | CC BY 4.0 | Unchanged copies |
| `backup/google_play_2018.csv` | github.com/schlende/practical-pandas-projects | not stated | Unchanged copy; the whole store, including apps not meant for children |

---

# Session 5 files (teaching versions — one planted mistake each, listed in `teaching/PLANTED.md`)

| File | Built from | Added real column |
|---|---|---|
| `teaching/s05_players_teaching.csv` | `players_2023_24.csv` | — |
| `teaching/s05_films_teaching.csv` | `films_family.csv` | `votes_k` — IMDb votes in thousands (same tidytuesday `movies.csv`, 2014) |
| `teaching/s05_apps_teaching.csv` | `apps.csv` | `ratings_k` — number of ratings in thousands (same Google Play file, Nov 2018) |
| `teaching/s05_weather_teaching.csv` | `weather_cities.csv` | `days` — days in the month (February = 28) |
| `teaching/s05_demo_players_teaching.csv` | `players_2024_25.csv` | — |
| `teaching/s05_demo_phones_teaching.csv` | `phones.csv` | — |

The video views, pocket money and "3, 4, 5, 6, 42" examples in Session 5 are invented classroom scenarios, not datasets, and are presented as examples.

---

# Session 6 files

| File | Built from | Added real column |
|---|---|---|
| `apps_ratings.csv` | `apps.csv` | `ratings_k` — number of ratings in thousands (Google Play, Nov 2018) |
| `weather_cities_days.csv` | `weather_cities.csv` | `days` — days in the month (February = 28) |

The by-hand sheet `s06/sheets/S06_Sheet_ByHand.xlsx` uses real rows from `players_2024_25.csv`, `players_2023_24.csv`, `phones.csv`, `films_family.csv`, `apps_ratings.csv` and `weather_cities_days.csv`. The prepared "AI answers" in the notebooks are written by Codk from the real numbers, each with one deliberate mistake for the student to catch.

---

# Session 7 files (teaching versions — all in `teaching/`)

| File | Built from | Planted problems |
|---|---|---|
| `s07_players_messy.csv` · `s07_films_messy.csv` · `s07_apps_messy.csv` · `s07_weather_messy.csv` | The S2 / S6 clean files of each domain | One of each: empty cells, a repeated row, one value written four ways, a number typed with text, one impossible value |
| `s07_demo_phones_messy.csv` | `phones.csv` | The same five problems (instructor demo) |
| `s07_hook_weather.csv` | `weather_cities.csv` (Cairo, Dubai, Riyadh) | Cairo written four ways; one impossible temperature |
| `s07_exit_check.csv` · `s07_exit_check_parallel.csv` | `players_2024_25.csv` · `films_family_more.csv` | Empty ages · two repeated rows |
| `s07_hw_films_messy.csv` · `s07_hw_apps_messy.csv` | `films_family_more.csv` · `apps_more.csv` | Empty cells, a number typed with text, one value written four ways |

Every planted value and its true value is listed in `teaching/PLANTED.md` (Session 7 section). The clean files are unchanged.

---

# Session 8 files

## `dubai_daily_may_2025.csv` — 31 rows × 8 columns

- **Source:** NOAA Global Surface Summary of the Day (GSOD), station 41194099999 *Dubai International, AE*, May 2025. File taken from a public GitHub copy of the NOAA file (`MaryAliceYoung/static`, `data/2025/41194099999.csv`); the raw file is kept in the instructor repo (`tools/raw_s08/`).
- **Columns:** `day`, `date`, `max_temp_c` and `min_temp_c` (NOAA °F converted to °C), `humidity_pct` (relative humidity **calculated** from the day's mean temperature and mean dew point with the Magnus formula), `visibility_km` (NOAA miles × 1.609), `sky` (**Codk label** from visibility: clear ≥ 9.5 km · hazy 8–9.5 km · dusty < 8 km), `week` (days 1–7 = week 1 … days 29–31 = week 5).

## `epl_matches_2023_24.csv` — 760 rows × 8 columns

- **Source:** Premier League 2023-24 results, `openfootball/football.json` (`2023-24/en.1.json`, public domain).
- One row per team per match: `matchweek`, `team`, `opponent`, `home_away`, `goals_for`, `goals_against`, `points` (3 win / 1 draw / 0 loss), `points_so_far` (running total). Club names match `players_2023_24.csv`.
- **Note:** points come from results only. The official 2023-24 table also deducted points from Everton and Nottingham Forest.

## `phones_by_year.csv` — 1,510 rows × 6 columns

- **Source:** the same `cleaned_all_phones.csv` behind `phones.csv`, all phones announced 2017–2023 (`year` = announcement year; `price_usd` as given in the source).

---

# Session 9 files (teaching versions — all in `teaching/`)

| File | Built from | Planted problems |
|---|---|---|
| `s09_players_messy.csv` | `players_2023_24.csv` | "Chelsea" with extra spaces (2 rows), one age typed with a word, one repeated row |
| `s09_films_messy.csv` | `films_family.csv` | One length typed with a word, two empty lengths, one repeated row |
| `s09_apps_messy.csv` | `apps_ratings.csv` | "Strategy" written two other ways, one rating typed with a word, one repeated row |
| `s09_global_temp_messy.csv` | `backup/global_temp_annual.csv` (datasets/global-temp: GCAG = NOAA, GISTEMP = NASA; years to 2025) | One value typed with a unit, one repeated row. The **two sources in one table** are real, not planted. |

The "viral" posts and charts in the Session 9 notebooks are Codk teaching scenarios: their numbers are real values from these files, chosen to show one trick each. Every planted value is listed in `teaching/PLANTED.md` (Session 9 section).

---

# Session 10 files (clean — each adds real columns to an earlier Codk file)

| File | Built from | Added columns |
|---|---|---|
| `films_money.csv` (200 rows) | `films_family.csv` + tidytuesday `movies.csv` (FiveThirtyEight / OMDb) | `budget_m` and `revenue_m` — budget and worldwide box office in millions of **2013 US dollars** (`budget_2013`, `intgross_2013`); `votes_k` — IMDb votes in thousands (as of 2014) |
| `players_stats_2023_24.csv` (200 rows) | FBref via ISAR, same 200 players as `players_2023_24.csv` | `minutes`, `assists`, `yellow_cards` |
| `apps_numbers.csv` (200 rows) | `apps_ratings.csv` + the same Google Play snapshot | `reviews_k` (written reviews, thousands); `release_year` (13 apps have no release date in the source — left empty) |
| `weather_cities_geo.csv` (204 rows) | `weather_cities_days.csv` | `latitude` — each city's latitude from its Wikipedia coordinates, rounded to 0.1°; `month_num` (Jan = 1) |

---

# Sessions 11–12 — final-project backup datasets (clean)

Used when a student's own dataset is not suitable. Each meets the final-project minimum (≥ 50 rows, ≥ 2 number columns, ≥ 1 category column, no private personal data) and has score columns on similar scales.

| File | Rows | Built from | Notes |
|---|---|---|---|
| `final_backup_phones.csv` | 766 | `cleaned_all_phones.csv` (areebaa063/Phones-Price-Predictions-Model), phones announced 2021–2023 | `battery_k` = battery in thousands of mAh; `screen_inches`, `ram_gb`, `storage_gb`, `weight_g`, `price_usd` as in the source. Real oddities kept for cleaning: some rows are tablets or foldables (screens over 7 inches) and a few have tiny storage values. |
| `final_backup_players.csv` | 570 | Fantasy Premier League 2023-24 (`vaastav/Fantasy-Premier-League`, `data/2023-24/cleaned_players.csv`), players with at least 1 minute | `price_m` = end-of-season FPL price in £ millions (not a real transfer fee); `total_points`, `goals`, `assists`, `clean_sheets`, `minutes`. |
| `final_backup_films.csv` | 200 | `films_money.csv` + Metascore from tidytuesday `movies.csv` | `critics` = Metascore ÷ 10 (so 0–10 like `rating`); 30 films have no Metascore in the source (left empty). |
| `final_backup_cities.csv` | 204 | `weather_cities_geo.csv` | `sun_per_day` = monthly sunshine hours ÷ days in the month. |
