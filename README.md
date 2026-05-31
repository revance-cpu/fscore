# Flashscore Tennis HTTP Test API

Unofficial FastAPI/Vercel test wrapper for Flashscore tennis HTTP feeds.

This is meant to test the same kind of browser-free verifier path you can call
from `propose.py`, without Playwright/Chromium.

## Run locally

```bash
python3 -m pip install -r requirements.txt
python3 main.py
```

Open:

```text
http://127.0.0.1:3003/
```

## Key endpoints

```bash
curl "http://127.0.0.1:3003/v2/health"

curl "http://127.0.0.1:3003/v2/tennis/details?date=2026-05-31&tournament=Little%20Rock&home=Colton%20Smith&away=Michael%20Mmoh&proposed=Colton%20Smith&domain=both&exhaustive=true"

curl "http://127.0.0.1:3003/v2/debug/fetch?date=2026-05-31&source=feed&domain=both&exhaustive=true"

curl "http://127.0.0.1:3003/v2/debug/search?date=2026-05-31&q=Mmoh&domain=both"
```

## v1.1 fixes

- Fixed tournament parsing: xfeed match rows use `CX` as the home player name, not the tournament. Tournament is now preserved from `ZA` rows.
- `/v2/tennis/details` defaults to exhaustive mode so it tries every `f_2_0_X` feed candidate before returning `not_found`.
- Tournament filter is now a ranking bonus instead of a hard reject. Exact player-pair matches show in diagnostics even if Flashscore names the event differently.
- Added `/v2/debug/search` to search raw feed text for a player/tournament before parsing.

## Deploy to Vercel

Upload/import this folder to Vercel. `vercel.json` points Vercel to `app.py`, which imports the FastAPI app from `main.py`.
