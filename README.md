# ReSight

**Recent arXiv papers, explained in plain language.**

ReSight pulls the latest research from arXiv by topic and uses Gemini to
summarize each abstract, so you can decide what's worth reading in full.

🔗 **Live demo:** [teal-belekoy-21ea97.netlify.app](https://teal-belekoy-21ea97.netlify.app/home)

## Features
- Browse recent papers by field (AI, robotics, neuroscience, computer vision, and more)
- Gemini-generated plain-language summaries, with a labeled abstract-based fallback when Gemini is unavailable
- Accounts: JWT auth, email OTP verification, password reset
- Reading list, likes, and topic subscriptions
- Scheduled email digests

## Engineering highlights
- Verification codes stored as HMAC-SHA256 digests, expiring after 5 minutes and invalidated after 5 wrong attempts
- Digest scheduler guarded by a PostgreSQL advisory lock, so multiple workers can't send duplicate emails
- Admin and manual-send endpoints protected by server-only tokens and disabled when unset
- Graceful degradation: summaries fall back to labeled abstract-based text if Gemini is unavailable
- Unit tests with mocked Gemini and email clients

## Architecture
Static frontend (Netlify) → FastAPI (Render) → PostgreSQL (Supabase)
External: arXiv API, Gemini API, SMTP

## Tech stack
FastAPI, SQLAlchemy, PostgreSQL, vanilla JavaScript/HTML/CSS, Gemini API

## Requirements

- Python 3.10 or later
- PostgreSQL
- SMTP credentials for signup verification, password reset, and manual
  digests
- A Gemini API key is optional; without it, the feed displays abstract-based
  fallback summaries

## Backend setup

For macOS/Linux, use `python3 -m venv .venv && source .venv/bin/activate`
in place of the PowerShell commands above, and `.venv/bin/python` in place
of `.\.venv\Scripts\python.exe`.

A `GET /health` endpoint is available for uptime monitoring (used to keep
the free-tier backend awake).

From the repository root in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
if (-not (Test-Path backend\.env)) { Copy-Item backend\.env.example backend\.env }
```

Edit `backend/.env` with a PostgreSQL SQLAlchemy URL and a unique random
`JWT_SECRET_KEY` of at least 32 characters. Set the SMTP sender and password
for email features. Do not commit `.env` files or place credentials in source
control. The API reads these settings from the process environment or
`backend/.env`; process environment values take precedence.

Start PostgreSQL, then start the API from the repository root:

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --app-dir backend --reload
```

The API is available at `http://127.0.0.1:8000`; interactive API docs are at
`http://127.0.0.1:8000/docs`.

## Frontend setup and deployment

In another terminal, serve the static frontend from the repository root:

```powershell
.\.venv\Scripts\python.exe -m http.server 5500 --directory frontend
```

Open `http://127.0.0.1:5500`. The default API URL is local for `localhost` and
`127.0.0.1`; a non-local frontend defaults to a same-origin API (normally
through a reverse proxy). For a separately hosted frontend, configure the
public API URL by setting `window.RESIGHT_API_BASE_URL` in the deployment's
runtime bootstrap before `config.js` loads. The API URL is public configuration,
not a secret.

Set `CORS_ALLOWED_ORIGINS` on the backend to a comma-separated list of exact
frontend origins, including the deployed origin (scheme and host, and port when
nonstandard). Do not use `*` with credentials.

Use a production ASGI server configuration behind HTTPS, inject secrets through
the hosting platform's secret manager, and configure database network access
and backups before deployment. The application does not deploy infrastructure.

## Digests and email

The automated digest scheduler is **disabled by default**. To opt in, set
`DIGEST_SCHEDULER_ENABLED=true` and choose `DIGEST_INTERVAL_MINUTES` of at least
1440 (one day). The scheduler allows only one digest job instance at a time and
uses a PostgreSQL advisory lock to prevent concurrent sends from multiple API
workers/instances.
`POST /digest/send` is a separate, authenticated manual operation and emails
all subscribed users. It also requires the server-only `X-Digest-Token` header
matching `DIGEST_MANUAL_TOKEN`; without that optional secret, manual sending is
disabled. The token must be at least 32 characters. Keep it out of the frontend
and do not invoke the endpoint as part of tests.
The article create/update/delete API also requires the server-only
`X-Article-Admin-Token` header matching `ARTICLE_ADMIN_TOKEN`; those routes are
disabled when that secret is unset. This token must also be at least 32
characters.

Signup verification and password-reset verification codes expire after five
minutes, and each code is invalidated after five incorrect attempts. Re-sending
is suppressed while a code is still valid; reset requests return an
account-neutral response whether or not an email was sent. New codes are stored
as HMAC-SHA256 digests using `JWT_SECRET_KEY`; unexpired legacy plaintext codes
remain verifiable during rollout.
Email endpoints require working SMTP configuration. Configure ingress or
reverse-proxy rate limits for login and account/email endpoints; the app does
not rely on a process-local limiter that would be bypassed by multiple workers.

## Tests

From the repository root:

```powershell
$env:PYTHONDONTWRITEBYTECODE = "1"
.\.venv\Scripts\python.exe -m unittest discover -s backend\tests -v
```

The focused tests use fake users and mocked Gemini/email clients; they do not
connect to PostgreSQL, call arXiv/Gemini, send email, or start a scheduler.
Python syntax can be checked with:

```powershell
$env:PYTHONDONTWRITEBYTECODE = "1"
.\.venv\Scripts\python.exe -c "from pathlib import Path; files=[p for p in Path('backend').rglob('*.py') if '__pycache__' not in p.parts]; [compile(p.read_text(encoding='utf-8'), str(p), 'exec') for p in files]; print(f'Python syntax OK for {len(files)} source files')"
```

