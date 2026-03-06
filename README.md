# Crypto Social Tracker Beta v3

This beta tracks both crypto-focused social posts and Reddit threads.

## Features
- Manual or JSON-feed ingestion for X-like posts
- Reddit subreddit thread ingestion from public Reddit JSON endpoints
- Token and narrative detection
- Alert scoring
- Telegram alerts for high-signal posts
- Basic dashboard with links back to source posts/threads

## Quick start
1. Create a virtualenv
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env`
4. Start the app: `uvicorn app:app --reload`
5. Open `http://127.0.0.1:8000`

## Test Reddit ingestion
Use one or more public subreddit JSON URLs.

Example:
```bash
curl -X POST http://127.0.0.1:8000/reddit_poll_once \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://www.reddit.com/r/CryptoCurrency/new.json?limit=10","https://www.reddit.com/r/Bitcoin/new.json?limit=10"]}'
```

Or set `REDDIT_URLS` in `.env` and call:
```bash
curl -X POST http://127.0.0.1:8000/reddit_poll_once
```

## Test a mock JSON feed
```bash
python -m http.server 9000
curl -X POST http://127.0.0.1:8000/poll_once \
  -H "Content-Type: application/json" \
  -d '{"url":"http://127.0.0.1:9000/sample_feed.json"}'
```

## Public deployment
I cannot publish a public live URL from this environment, but the app is ready for deployment on Render, Railway, or Fly.io.

### Render setup
- New Web Service
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
- Add env vars from `.env.example`

Once deployed, Render will give you a public HTTPS link.


## GitHub + Render quick deploy
1. Create a new GitHub repo.
2. Upload every file in this folder, including `render.yaml`.
3. In Render, choose **New +** → **Blueprint**.
4. Connect your GitHub repo and select it.
5. Render will detect `render.yaml` and create the web service automatically.
6. Add any secret values when prompted:
   - `FEED_URL`
   - `FEED_BEARER_TOKEN`
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
7. Deploy. Render will give you a public HTTPS URL.

## Railway quick deploy
- Create a new project from your GitHub repo.
- Railway will detect the `Procfile`.
- Set the same environment variables from `.env.example`.
- Deploy to get a public URL.

## Notes
- The SQLite database works for beta testing. For heavier public traffic, switch to Postgres later.
- Reddit public JSON endpoints may rate-limit aggressive polling, so keep the interval reasonable.
