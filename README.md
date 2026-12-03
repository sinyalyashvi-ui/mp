# MOODIFY - Every Mood Deserves a Melody

Full-stack emotion-based music platform: React + Vite + Tailwind frontend, FastAPI + PostgreSQL backend,
Razorpay subscriptions, Firebase auth, licensed-provider playback (Spotify Web Playback SDK, YouTube IFrame).

## Run locally
1. `cp .env.example .env` and fill in the keys you have.
2. `docker compose up -d db redis` (schema.sql loads automatically). Optional dev data:
   `psql postgresql://moodify:moodify@localhost:5432/moodify -f backend/db/seed_sandbox.sql`
3. Backend: `cd backend && python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && uvicorn app.main:app --reload`
   API docs: http://localhost:8000/docs
4. Frontend: `cd frontend && npm install && npm run dev` -> http://localhost:5173
5. Tests: `cd backend && pytest`

## Make a user an admin
`UPDATE users SET role='admin' WHERE email='you@example.com';`

## Real music (important)
Sandbox rows are NOT playable by design. To get real songs: set SPOTIFY_* and/or YOUTUBE_API_KEY, then search
(the search API upserts provider results into `tracks`). Spotify playback needs the listener's own Spotify Premium
and an OAuth route with the `streaming` scope (integration point, see below).

## Status: built vs. integration points
BUILT: mood catalogue (22 emojis), multi-mood blend engine, Mood Mixer, generate/surprise/match-vibe/next-track,
feedback, persistent player + queue, YouTube adapter, search/explore, playlists/favourites/history, guest merge,
email auth + Firebase token login, mood journey + privacy, AI DJ (Anthropic API + fallback), Razorpay
subscribe/verify/webhook/cancel/history, admin stats, i18n (en/hi/ar + RTL), themes, visualizer, consent-first detect UI.
INTEGRATION POINTS (need your keys/licences, NOT faked): Spotify OAuth route + SpotifyAdapter wiring,
Apple Music, password-reset email, face-expression model, lyrics provider (e.g. Musixmatch licence),
downloads/offline (provider-permitted only), remaining 17 UI languages, sleep timer, group listening, kids mode,
car mode, wrapped, quizzes, full admin UI, e2e tests.

## Payments flow
Frontend -> POST /payments/subscribe -> Razorpay Checkout -> POST /payments/verify (HMAC check) and/or webhook
(signature check). `is_premium` is only ever set in backend code after verification.

## Deploy
Backend: container (backend/Dockerfile) behind HTTPS (Render/Fly/AWS). Managed Postgres + Redis with daily backups.
Frontend: `npm run build`, host `dist/` on Vercel/Netlify/S3+CDN. Set FRONTEND_ORIGIN and VITE_API_URL.
Point the Razorpay webhook at https://YOUR-API/api/payments/webhook.
