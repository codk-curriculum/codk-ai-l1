
## phones_teaching.csv (Session 3 demo)

| Row | Column | Typed as | True value |
|---|---|---|---|
| Samsung Galaxy S23 | `price_usd` | `$706` | 706 |

## Session 5 teaching files

| File | Row | Column | Typed as | True value | Why it is a mistake |
|---|---|---|---|---|---|
| s05_players_teaching.csv | Declan Rice | `matches` | 380 | 38 | a 0 typed twice — a Premier League season has 38 matches |
| s05_films_teaching.csv | Up | `rating` | 83 | 8.3 | the decimal point is missing — IMDb ratings go from 1 to 10 |
| s05_apps_teaching.csv | Duolingo: Learn Languages Free | `rating` | 47 | 4.7 | the decimal point is missing — star ratings go from 1 to 5 |
| s05_weather_teaching.csv | Cairo Aug | `avg_temp_c` | 274 | 27.4 | the decimal point is missing — 274 °C is impossible on Earth |
| s05_demo_players_teaching.csv | Jurriën Timber | `age` | 150 | 23 | typing mistake — nobody plays at 150 |
| s05_demo_phones_teaching.csv | Galaxy A54 | `battery_mah` | 50 | 5000 | typing mistake — no phone has a 50 mAh battery |

## Session 7 teaching files

| File | Row | Column | Typed as | True value | Why it is a problem |
|---|---|---|---|---|---|
| s07_players_messy.csv | David Raya | `age` | (empty) | 27 | cell left empty |
| s07_players_messy.csv | Emiliano Martínez | `age` | (empty) | 30 | cell left empty |
| s07_players_messy.csv | Neto | `age` | (empty) | 34 | cell left empty |
| s07_players_messy.csv | Bukayo Saka | (whole row) | appears twice | once | the same row was copied in twice |
| s07_players_messy.csv | Gabriel Martinelli | `position` | `forward` | Forward | same value written another way (should be `Forward`) |
| s07_players_messy.csv | Moussa Diaby | `position` | `Forward ` | Forward | same value written another way (should be `Forward`) |
| s07_players_messy.csv | Ollie Watkins | `position` | `FORWARD` | Forward | same value written another way (should be `Forward`) |
| s07_players_messy.csv | Cole Palmer | `goals` | `22 goals` | 22 | a word typed after the number |
| s07_players_messy.csv | Ben White | `matches` | `73` | 37 | digits swapped — a Premier League season has 38 matches |
| s07_films_messy.csv | Becoming Jane | `rating` | (empty) | 7.1 | cell left empty |
| s07_films_messy.csv | Finding Neverland | `rating` | (empty) | 7.8 | cell left empty |
| s07_films_messy.csv | Remember the Titans | `rating` | (empty) | 7.7 | cell left empty |
| s07_films_messy.csv | Finding Nemo | (whole row) | appears twice | once | the same row was copied in twice |
| s07_films_messy.csv | A Cinderella Story | `genre` | `comedy` | Comedy | same value written another way (should be `Comedy`) |
| s07_films_messy.csv | A League of Their Own | `genre` | `Comedy ` | Comedy | same value written another way (should be `Comedy`) |
| s07_films_messy.csv | Airplane! | `genre` | `COMEDY` | Comedy | same value written another way (should be `Comedy`) |
| s07_films_messy.csv | Toy Story | `minutes` | `81 min` | 81 | a word typed after the number |
| s07_films_messy.csv | Ratatouille | `year` | `2070` | 2007 | digits swapped — 2070 is in the future |
| s07_apps_messy.csv | AccuWeather: Daily Forecast & Live Weather Maps | `rating` | (empty) | 4.4 | cell left empty |
| s07_apps_messy.csv | GO Weather - Widget, Theme, Wallpaper, Efficient | `rating` | (empty) | 4.5 | cell left empty |
| s07_apps_messy.csv | The Weather Channel: Local Forecast & Weather Maps | `rating` | (empty) | 4.4 | cell left empty |
| s07_apps_messy.csv | Gaana Music: Bollywood Songs, Radio & MP3 Online | (whole row) | appears twice | once | the same row was copied in twice |
| s07_apps_messy.csv | Angry Birds Go! | `category` | `racing` | Racing | same value written another way (should be `Racing`) |
| s07_apps_messy.csv | Asphalt 8: Airborne | `category` | `Racing ` | Racing | same value written another way (should be `Racing`) |
| s07_apps_messy.csv | Beach Buggy Racing | `category` | `RACING` | Racing | same value written another way (should be `Racing`) |
| s07_apps_messy.csv | Candy Crush Saga | `installs_m` | `500M` | 500 | a letter typed after the number |
| s07_apps_messy.csv | Minecraft | `price_usd` | `-6.99` | 6.99 | minus sign typed by mistake — a price can't be negative |
| s07_weather_messy.csv | Beirut Dec | `sunshine_hours` | (empty) | 147.0 | cell left empty |
| s07_weather_messy.csv | Beirut Jan | `sunshine_hours` | (empty) | 131.0 | cell left empty |
| s07_weather_messy.csv | Beirut Feb | `sunshine_hours` | (empty) | 143.0 | cell left empty |
| s07_weather_messy.csv | Rabat Jul | (whole row) | appears twice | once | the same row was copied in twice |
| s07_weather_messy.csv | Cairo Feb | `city` | `cairo` | Cairo | same value written another way (should be `Cairo`) |
| s07_weather_messy.csv | Cairo Mar | `city` | `Cairo ` | Cairo | same value written another way (should be `Cairo`) |
| s07_weather_messy.csv | Cairo Apr | `city` | `CAIRO` | Cairo | same value written another way (should be `Cairo`) |
| s07_weather_messy.csv | Dubai Jun | `avg_temp_c` | `32.2°C` | 32.2 | a unit typed after the number |
| s07_weather_messy.csv | Riyadh Jul | `avg_temp_c` | `363` | 36.3 | the decimal point is missing — no city averages over 60 °C |
| s07_demo_phones_messy.csv | nova 11i | `ram_gb` | (empty) | 8 | cell left empty — every Huawei phone |
| s07_demo_phones_messy.csv | nova Y71 | `ram_gb` | (empty) | 8 | cell left empty — every Huawei phone |
| s07_demo_phones_messy.csv | nova Y91 | `ram_gb` | (empty) | 8 | cell left empty — every Huawei phone |
| s07_demo_phones_messy.csv | Galaxy S23 | (whole row) | appears twice | once | the same row was copied in twice |
| s07_demo_phones_messy.csv | Galaxy A02 | `brand` | `samsung` | Samsung | same value written another way (should be `Samsung`) |
| s07_demo_phones_messy.csv | Galaxy A03 | `brand` | `Samsung ` | Samsung | same value written another way (should be `Samsung`) |
| s07_demo_phones_messy.csv | Galaxy A03 Core | `brand` | `SAMSUNG` | Samsung | same value written another way (should be `Samsung`) |
| s07_demo_phones_messy.csv | iPhone 14 Pro Max | `price_usd` | `$1,213` | 1213 | a price typed as text with $ and a comma |
| s07_demo_phones_messy.csv | vivo S17 | `battery_mah` | `50` | 4600 | two zeros lost — no phone has a 50 mAh battery |
| s07_hook_weather.csv | Cairo Jan | `city` | `cairo` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Cairo Feb | `city` | `cairo` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Cairo Mar | `city` | `Cairo ` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Cairo Oct | `city` | `Cairo ` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Cairo Nov | `city` | `CAIRO` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Cairo Dec | `city` | `CAIRO` | Cairo | same city written another way (should be `Cairo`) |
| s07_hook_weather.csv | Riyadh Jul | `avg_temp_c` | `3630` | 36.3 | decimal point lost and an extra 0 typed — no city averages over 60 °C |
| s07_exit_check.csv | Declan Rice | `age` | (empty) | 25 | cell left empty (exit check) |
| s07_exit_check.csv | Gabriel Martinelli | `age` | (empty) | 23 | cell left empty (exit check) |
| s07_exit_check.csv | Kai Havertz | `age` | (empty) | 25 | cell left empty (exit check) |
| s07_exit_check.csv | Martin Ødegaard | `age` | (empty) | 25 | cell left empty (exit check) |
| s07_exit_check_parallel.csv | A Simple Wish | (whole row) | appears twice | once | the same row was copied in twice |
| s07_exit_check_parallel.csv | Arthur Christmas | (whole row) | appears twice | once | the same row was copied in twice |
| s07_hw_films_messy.csv | Akeelah and the Bee | `rating` | (empty) | 7.5 | cell left empty |
| s07_hw_films_messy.csv | Aquamarine | `rating` | (empty) | 5.2 | cell left empty |
| s07_hw_films_messy.csv | Arthur Christmas | `genre` | `animation` | Animation | same value written another way (should be `Animation`) |
| s07_hw_films_messy.csv | Astro Boy | `genre` | `Animation ` | Animation | same value written another way (should be `Animation`) |
| s07_hw_films_messy.csv | Cloudy with a Chance of Meatballs 2 | `genre` | `ANIMATION` | Animation | same value written another way (should be `Animation`) |
| s07_hw_films_messy.csv | Escape from Planet Earth | `minutes` | `89 min` | 89 | a word typed after the number |
| s07_hw_apps_messy.csv | 3D Bowling | `rating` | (empty) | 4.1 | cell left empty |
| s07_hw_apps_messy.csv | 3D Tennis | `rating` | (empty) | 4.2 | cell left empty |
| s07_hw_apps_messy.csv | 101-in-1 Games | `category` | `arcade` | Arcade | same value written another way (should be `Arcade`) |
| s07_hw_apps_messy.csv | Angry Birds Friends | `category` | `Arcade ` | Arcade | same value written another way (should be `Arcade`) |
| s07_hw_apps_messy.csv | Angry Birds Space | `category` | `ARCADE` | Arcade | same value written another way (should be `Arcade`) |
| s07_hw_apps_messy.csv | Adobe Photoshop Express:Photo Editor Collage Maker | `installs_m` | `100M` | 100 | a letter typed after the number |

## Session 9 teaching files

| File | Row | Column | Typed as | True value | Why it is a problem |
|---|---|---|---|---|---|
| s09_players_messy.csv | Enzo Fernández | `club` | `Chelsea ` | Chelsea | extra space — makes a second 'Chelsea' group |
| s09_players_messy.csv | Nicolas Jackson | `club` | ` Chelsea` | Chelsea | extra space — makes a third 'Chelsea' group |
| s09_players_messy.csv | Đorđe Petrović | `age` | `23 yrs` | 23 | a word typed after the number |
| s09_players_messy.csv | Malo Gusto | (whole row) | appears twice | once | the same row was copied in twice |
| s09_films_messy.csv | The Lion King | `minutes` | `89 min` | 89 | a word typed after the number |
| s09_films_messy.csv | Conan the Destroyer | `minutes` | (empty) | 103 | cell left empty |
| s09_films_messy.csv | Ghostbusters | `minutes` | (empty) | 105 | cell left empty |
| s09_films_messy.csv | Shrek | (whole row) | appears twice | once | the same row was copied in twice |
| s09_apps_messy.csv | Boom Beach | `category` | `strategy` | Strategy | same category written another way (should be `Strategy`) |
| s09_apps_messy.csv | Castle Clash: Heroes of the Empire US | `category` | `Strategy ` | Strategy | same category written another way (should be `Strategy`) |
| s09_apps_messy.csv | 2048 Number puzzle game | `rating` | `4.4 stars` | 4.4 | a word typed after the number |
| s09_apps_messy.csv | Bid Wars - Storage Auctions and Pawn Shop Tycoon | (whole row) | appears twice | once | the same row was copied in twice |
| s09_global_temp_messy.csv | GCAG 2019 | `anomaly_c` | `0.8873°C` | 0.8873 | a unit typed after the number |
| s09_global_temp_messy.csv | GCAG 2016 | (whole row) | appears twice | once | the same row was copied in twice |
