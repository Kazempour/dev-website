---
title: "Pulling my Garmin data home: an extract-and-dashboard pipeline"
date: 2026-08-31
description: "Why I stopped trusting the Garmin app to hold my health history, and built a small Python pipeline that pulls it into SQLite and serves a LAN dashboard plus a daily report."
---

I wear a Garmin watch, and for years I treated the data it collected as something that lived *inside the app*. Steps, sleep, HRV, training load, VO₂ Max, the workouts Garmin suggests for me — all of it trapped behind a login, rendered only the way Garmin wanted to render it, and exportable only as awkward CSV dumps if at all. A few weeks ago I decided to pull it home: into a database I own, behind a dashboard I control, with a daily summary I actually read.

This is what I built, the mistakes I made along the way, and the parts I'd do differently.

## The walled garden problem

Garmin has an official Health API, but it's aimed at enterprise partners — clinics, insurers, wellness programs. There is no sanctioned "give me my own data every morning" endpoint for a personal account. So the realistic option for a self-hoster is `garminconnect`, an unofficial Python library that talks to the same mobile/SPA endpoints the Garmin Connect app uses.

I'll be blunt about the trade-off, because it matters: this is not an official integration. Garmin can rate-limit it (HTTP 429) or reshuffle the endpoints, and there's no SLA. For a personal dashboard that's an acceptable risk, but it shapes two design choices: I cache aggressively, and every fetch is wrapped so one failed endpoint can't sink the whole nightly sync.

## The shape of it

The pipeline is small on purpose. Three pieces, one database between them.

![Garmin health data pipeline: Garmin Connect -> ingest.py -> SQLite -> (Flask dashboard, Anna's daily report), run by a daily cron](/images/garmin-health-drawio.png)

- **`ingest.py`** — authenticates and pulls a day's worth of metrics, then normalizes them into the database. Run via `python manage.py sync --days N`.
- **SQLite (`garmin.db`)** — the store. Raw API responses on one side, tidy normalized tables on the other.
- Two consumers read from it: a **Flask dashboard** (`web.py`) and a **daily report** (`report.py`) that my assistant bot posts to me on Discord.

The daily orchestration is a single cron at 07:00: sync, regenerate the report, post it. The dashboard is a systemd service so it survives reboots on its own.

## The decision that saved me: store the raw JSON first

My first version pulled each endpoint and parsed it straight into a table. That felt clean until Garmin returned a field I'd misread, or a nested object in a shape I hadn't seen, and I had no way to fix it without hitting the API again — which is exactly when you get rate-limited.

So I flipped the order. For every (user, date, endpoint) I write the **raw response** into a `raw_response` / `raw_blob` table *first*, then derive the normalized rows from that local copy. The dashboard and report never touch the network. If I get a parser wrong, I re-run the parse step against the stored blob. The whole 30-day backfill and the full reference archive — every reachable Garmin endpoint, even the ones that come back empty — cost me one pull, and nothing is ever lost.

That "store everything, even the empty parts" habit paid off more than once. Garmin exposes a `training_readiness` metric, a `pregnancy` block, golf stats, and plenty more that simply return nothing for my account. Probing and archiving them empty, rather than special-casing them away, means my reference archive is complete and auditable. When I later wanted to check something the dashboard doesn't surface, I just queried the blob:

```bash
sqlite3 data/garmin.db \
  "SELECT payload FROM raw_blob WHERE user_id='vahid' AND endpoint='devices';"
```

## Authentication, and the overnight surprise

Authentication uses the mobile SSO flow: email and password, plus a one-time MFA code the first time. `curl_cffi` is the dependency that makes the TLS impersonation work; without it the login silently fails. Tokens land in `data/.garmin_tokens/<user>/` and auto-refresh, so after the first login there's no password in the loop.

The first real bug I hit had nothing to do with auth. My dashboard kept showing zeros and blanks for "today" — steps 0, sleep 0, resting HR missing — even though yesterday was fine. The reason is dumb in hindsight: **Garmin syncs overnight.** When I looked at the dashboard at 7am, the watch hadn't finished pushing the current day yet, so there was no row, and my query returned `None`, which I'd coerced to `0`.

The fix was to stop asking for "today" and instead ask for "the latest day that actually has data," then *say so* in the UI. The header now reads something like "data as of 2026-08-30 (latest synced)" when the current day isn't in yet. It's a small honesty signal, but it keeps the dashboard from looking broken in the nine-hour window before the watch catches up. If you build anything off a wearable's sync schedule, bake this in from day one.

## The dashboard

`web.py` is a Flask app bound to the LAN and fronted by HTTP Basic auth. There are two kinds of users: an **owner** who has a Garmin account (me), and a **viewer** who can read the owner's data but has no watch of their own (my assistant bot, Anna). That split turned out to be the interesting part — more on her below.

It renders thirteen charts off a single JSON payload: steps and sleep over 30 days, resting HR, hourly heart rate for the day, intensity minutes, stress buckets, VO₂ Max, weight and body-fat, fitness age versus chronological age, respiration, SpO₂, training-load balance, and a 52-week steps history. The one thing I'd flag if you copy this: **vendor Chart.js locally.** I started with the CDN and the charts died the first time the LAN had no outbound path; a `chart.umd.min.js` sitting in `static/` removed the dependency entirely.

It's LAN-only on purpose — bound behind basic auth and a scoped firewall rule that only admits my trusted VLAN. My health data is not something I want facing the open internet, even behind a password.

## The part I actually read: Anna's daily report

The dashboard is nice, but a wall of charts is easy to ignore. The thing I actually open every morning is the report, and the reason it works is that it's written by a second bot, Anna, in her own voice — not a dump of numbers.

It's a short humanized Markdown summary: steps against goal, sleep against goal, the week's intensity minutes versus the 150-minute guideline, recovery signals (resting HR, overnight HRV, Body Battery), performance (VO₂ Max trend, fitness age), body composition, and a couple of vitals (respiration, SpO₂). Then a habit nudge that's conditional on what the data shows — *block a 30-minute workout today* when the week's intensity is behind, *screens off early* when sleep is short, *two short walks* when steps are low. It lands in my Discord DMs, which is where I already am.

The viewer/user model exists precisely for this. Anna has no Garmin account, so there's no `owner` row to pull from — she reads mine. The same code path serves both the dashboard and the report, which meant I got the multi-account shape right once instead of bolting it on later.

## Trade-offs I'm comfortable with

A few honest notes, because this is a personal project, not a product:

- It depends on an **unofficial** library. If Garmin changes the endpoints, a sync breaks until I catch it. The per-endpoint error handling keeps one breakage from taking down the rest, and the cached raw blobs mean I re-parse instead of re-pull.
- It's **Python 3.12+** (the library needs it) with `curl_cffi` for login. On an arm64 host the wheels compile slowly, so I install in the background and walk away.
- It's **LAN-only**. No cloud sync, no phone app, no public URL. For me that's a feature; if you want remote access, put it behind Tailscale rather than exposing the port.
- The code lives in a private repo. I'm not publishing it, but the architecture here is the whole story — there's no secret sauce, just the raw-first store and the overnight-sync fallback.

## What I'd tell myself at the start

Store the raw response before you parse it. Assume the current day's data doesn't exist yet when you render it, and label the date you're actually showing. Vendor your frontend dependencies. And make the thing a human being would read — the charts are for digging, but the one-paragraph report is what changes behavior.

That last point is the real lesson. I didn't build this to stare at more graphs. I built it so that every morning, in plain language, something tells me whether I moved enough, slept enough, and recovered enough — and what to do about it today.
