# MERIDIAN standalone

John's personal command-center dashboard, as real static files. No server,
no build step, no Muse dependency to open it. It is a plain website you can
host anywhere and add to an iPhone home screen.

## Opening the downloaded files

Double-click `index.html` and it just works: the personal data is baked
into the file itself, so it renders with no server and no second file.
Weather and scores still fetch live, and check-offs still sync between
iPhone and Mac through Firebase. The baked-in data is a snapshot from the
last build; the hosted version (GitHub Pages) fetches a fresh `data.json`
every 5 minutes instead. To refresh the downloaded copy, re-download the
latest files.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app, personal data baked in. Inline CSS and JS, no frameworks, no npm. |
| `data.json` | Personal data snapshot, rebuilt by `generate_data.py`. Never hand-edited. The hosted version fetches this file live. |
| `generate_data.py` | Rebuilds `data.json` from real workspace files plus live public APIs. Run it every 15 minutes. |
| `manifest.json` | PWA manifest, so it installs like an app. |
| `icon.png` | 512x512 home-screen icon. |
| `README.md` | This file. |

## How the data works

Two paths, by design.

**1. Direct from source, fetched live by the app itself, no key needed.**
- Weather: Open-Meteo (`api.open-meteo.com`), Los Angeles, current plus 3-day.
- Sports: ESPN public site API (`site.api.espn.com`), NFL, college football,
  NBA, NHL, MLB scoreboards. The app filters to John's teams: Dallas Cowboys,
  USC Trojans, Miami Hurricanes, LA Dodgers.
- Fetched on load and every 15 minutes. If a fetch fails, the app keeps the
  last good value from `data.json` and marks it as a snapshot, never a fake.

**2. Personal data via `data.json`.**
Everything that needs his accounts (money, OLYMPUS, school, gym, meals,
picks, city, tasks) comes from `data.json`, which `generate_data.py` rebuilds
from workspace files. The app fetches `data.json` on load and every 15
minutes, and shows "Data updated HH:MM" at the top. Every section carries its
own `updated_at` and source note, and a section older than 2 hours gets a
STALE tag.

### What `generate_data.py` reads

| Section | Source file(s) |
|---|---|
| OLYMPUS price | `goals/olympus-corporate-dashboard/hidden_files/official-repricing-log.md` (last entry parsed) |
| Money | Newest `goals/homestead-city-upkeep/hidden_files/mirror-payload-*.json` (Keeper money line, Plaid), fallback `goals/olympus-corporate-dashboard/hidden_files/audit-2026-12-05.md`; betting app balances from `goals/polymarket-15-nfl-bankroll-test/hidden_files/betting-balances.json` |
| City | `goals/homestead-city-upkeep/hidden_files/latest-snapshot.json` |
| Gym | `goals/daily-workout-prep-and-diet-plan/files/christmas-transformation-plan-dec25.md` and `gym-training-log.md` |
| Meals | `goals/daily-workout-prep-and-diet-plan/files/meal-plan-dec05-21.md` |
| School | Curated finals-week list, verified against Canvas Dec 2 to 6, 2026 (see `MEMORY.md`) |
| Picks | `goals/polymarket-15-nfl-bankroll-test/hidden_files/tracked-picks-dec06-model.md`, `picks-settlement-dec05-model.md`, `picks-settlement-sat-dec05.md`, `tracked-picks-dec04-06.md` |
| Scout | Curated from `MEMORY.md`, verified Dec 4 to 6, 2026 |
| Tasks and jobs | Curated from `MEMORY.md` commitments |
| Weather, sports | Live Open-Meteo and ESPN fetches inside the generator (best effort, carried forward on failure) |

Run it from the dashboard folder:

```
python3 generate_data.py
```

It prints one line per section, OK or UNAVAILABLE with a reason. A section
that cannot be sourced is marked `available: false` in `data.json`, and the
app shows it as unavailable instead of inventing a number.

### `data.json` schema (top level)

- `generated_at`, `generated_at_label`, `timezone`
- `today`: date, weekday, classes, gym today, work pattern
- `weather`: temp_f, feels_like_f, humidity_pct, wind_mph, code, days[3]
- `olympus`: price, previous, change_pct, change_usd, all_time_high, is_all_time_high, history (last 14 days)
- `money`: checking, savings, credit_card_owed, plaid_net, net, betting_apps
- `school`: deadlines[], grades{}, spring, flags[]
- `gym`: plan, sessions_total/done/remaining, next_session, current_lifts{}, targets_by_dec25{}, macros{}, schedule[]
- `monkey`: health (0-100), state, state_label, state_note, streak, days[] (last 7, trained/logged/fed), today_needs
- `meals`: plan_range, today, next_days[], cook_sessions[], top_up
- `picks`: model_status, today_model_picks[], today_scan[], dec05_model_settled{}, dec05_scan_settled{}, real_record
- `sports`: leagues{nfl, cfb, nba, nhl, mlb: {games[], my_teams[]}}
- `scout`: artists[]
- `city`: score, stage, unlocked[], automations_7d, hours_saved, documents, projects, opportunities, top_agents[], achievements
- `tasks`: open_decisions[], job_hunt[]
- `countdowns`: stat_final, christmas_reveal, fall_done (days_left computed from the date)

Every section has `available`, `updated_at`, and `source`.

## Hosting on GitHub Pages (free)

1. Create a repo, for example `meridian-dashboard`, and push this folder's
   contents to the `main` branch (just these files, nothing else from the
   workspace).
2. In the repo, Settings, Pages, Source: Deploy from a branch, branch `main`,
   folder `/ (root)`. Save. The site goes live at
   `https://<username>.github.io/meridian-dashboard/` within a minute or two.
3. Open that URL on the iPhone, tap Share, Add to Home Screen. It opens
   full screen with its own icon, like a real app.

Note: this repo is public by default on the free plan, and `data.json`
contains John's real money and school data. Use a private repo with Pages
only if the plan supports it, or accept that anyone with the link can read
the snapshot. Do not put the repo link anywhere public.

## Keeping the data fresh (hourly)

The app only stays fresh if `data.json` is regenerated. The intended loop,
run on the machine that owns the workspace:

1. A cron job runs `python3 generate_data.py` in this folder every hour on
   the hour (minimum), or every 15 minutes if the machine is awake.
2. The same job commits and pushes `data.json` to the GitHub repo, so Pages
   serves the new snapshot. Example:

```
cd ~/workspace/standalone-dashboard
python3 generate_data.py
git add data.json
git commit -m "data refresh" --allow-empty
git push
```

3. The app itself refetches `data.json` every 15 minutes, and fetches weather
   and sports live on every load, so the phone side needs no action.

Until that loop exists, the snapshot is only as fresh as the last manual run
of `generate_data.py`. The app always shows the snapshot's real age at the
top, so staleness is visible, never hidden.

## Interactive features (synced between iPhone and Mac)

Everything you tap is stored in the browser with localStorage, under keys
starting `meridian.v1.`, and synced live to your other devices through
Firebase (anonymous sign-in, Realtime Database), so checks and logs survive
a reload and show up on your Mac and iPhone alike. The `data.json` feed
stays read-only. Interactive state is per day: homework checks, workout
sets, food entries, water, and focus sessions all reset with a new date key
each morning.

- **Quick actions**: four big buttons under the clock (Today's workout, Log
  food, Homework, Focus timer). Each jumps to its section and flashes it.
- **Homework**: every deadline is tappable. Tap to expand details, tap the
  round check (or the Mark done button) to check it off. Filter chips filter
  by class. Done items stay visible, struck through, with a green check.
- **Workout**: the next session (today, or the next training day) renders as
  a checklist of exercises and sets from the Christmas plan. Tap a set to
  check it off, watch the progress bar, or tap Mark whole workout done.
- **Food log**: quick-add buttons for his usual foods (calories approximate,
  protein from the meal plan), a custom entry (name, calories, optional
  protein), running totals against 2,279 cal and 142.5g protein, and a water
  tracker (8 glasses). Tap the x to remove an entry. Clear today's log needs
  a second tap to confirm.
- **Focus timer**: 25 min focus, 5 min break, Pomodoro style. Start, pause,
  resume, reset, switch mode. When focus ends it beeps, counts the session,
  and starts the break automatically. Sessions today are counted and saved.

## Typography

Three fonts, loaded from Google Fonts with solid system fallbacks so the app
still looks right offline (no network, fonts fall back to Georgia, the system
sans, and Snell Roundhand or Apple Chancery on Apple devices).

- **Playfair Display** (elegant serif): display headlines, the brand mark,
  the clock, and the big numbers (OLYMPUS price, net money, city score,
  countdowns).
- **Inter** (clean modern sans): all body text, data, labels, and lists.
- **Great Vibes** (formal calligraphic script): accents only, never body text
  or numbers. Three spots: the tagline under the brand, the "counting down"
  flourish above the countdowns, and the sign-off at the bottom.

## What is NOT in here

- No health data, ever. That topic is closed.
- No exact home address unit, no account numbers, no full email addresses.
- No invented values. A section with no fresh source shows as unavailable.
- Paper picks are never mixed into OLYMPUS real-money figures.
- No em dashes anywhere in visible text, per John's style rule.

## What still needs a real iOS widget

A web app cannot make a true iOS home-screen widget. That needs a native
Swift and WidgetKit build with Xcode on a Mac, reading the same `data.json`
(the app's data feed is already widget-ready: one JSON file, everything in
it). Claude Code on his Mac is the route for that part.
