# flashscore-tennis-http-api

Unofficial Flashscore tennis HTTP test API for Vercel/FastAPI.

This is meant to test whether Flashscore can be fetched from Vercel/EC2 without Playwright/Chromium. It is **not** a browser renderer. It tries Flashscore's HTTP/XHR-style feed candidates first and falls back to static HTML/SEO parsing for debugging.

## Deploy to Vercel

Upload this folder to GitHub, then import it in Vercel.

Files needed:

```text
main.py
app.py
requirements.txt
vercel.json
README.md
```

## Local run

```bash
python3 -m pip install -r requirements.txt
python3 main.py
```

Open:

```text
http://127.0.0.1:3003/
```

## Core endpoints

```text
GET /v2/health
GET /v2/tennis?date=2026-05-31&source=auto
GET /v2/tennis/details?date=2026-05-31&tournament=Little%20Rock&home=Colton%20Smith&away=Michael%20Mmoh&proposed=Colton%20Smith
GET /v2/debug/fetch?source=feed&date=2026-05-31
GET /v2/debug/raw?source=feed&date=2026-05-31
```

## What to check

For the details endpoint, a good response looks like:

```json
{
  "verdict": "verified_win",
  "verified": true,
  "safe_to_buy_yes": true
}
```

If you see `match_count: 0`, check:

```text
/v2/debug/raw?source=feed&date=2026-05-31
```

Look at:

```json
"contains_delimiters": {"tilde": true, "section": true, "field": true}
```

If all delimiters are false and the response is an HTML challenge/block page, Flashscore is blocking the serverless HTTP request.

## Env vars

```text
FLASHSCORE_API_PORT=3003
FLASHSCORE_API_TIMEOUT=18
FLASHSCORE_API_CACHE_TTL=25
FLASHSCORE_DEBUG_FETCH_CHARS=2500
FLASHSCORE_X_FSIGN=SW9D1eZo
```

`FLASHSCORE_X_FSIGN` is env-overridable because Flashscore can change it.
