# dango-login

Django login/signup app with email OTP verification (Sendinblue) and Google reCAPTCHA.

## Setup (Docker)

```bash
cp .env.example .env   # fill in api_key, secret, site_key
docker compose up --build
```

App: http://localhost:8000 (admin: `/admin/`). Migrations run on start.

## Setup (local)

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

## Environment variables

| Name | Purpose |
|------|---------|
| `api_key` | Sendinblue API key, sends verification emails |
| `secret` | reCAPTCHA secret key (server-side) |
| `site_key` | reCAPTCHA site key (rendered in templates) |

Never commit `.env`.

## Notes

- SQLite (`db.sqlite3`) is used; no DB container needed.
- `DEBUG=True` and a hard-coded `SECRET_KEY` in `main/settings.py` — dev only.
