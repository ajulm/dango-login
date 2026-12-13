# Dango Login: Django Auth with Email OTP and reCAPTCHA

Signup and login app built on Django. Verifies new users with an emailed one-time code (Sendinblue) and blocks bots with Google reCAPTCHA.

## Setup (Docker)

```bash
cp .env.example .env   # fill in DJANGO_SECRET_KEY, api_key, secret, site_key
docker compose up --build
```

App: http://localhost:8000 (admin: `/admin/`). Runs gunicorn, bound to loopback only. Migrations and `collectstatic` run on start.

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
| `DJANGO_SECRET_KEY` | Django secret key (required, no default) |
| `DJANGO_DEBUG` | `True`/`False`, default `False` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hosts, default `localhost,127.0.0.1` |
| `api_key` | Sendinblue API key, sends verification emails |
| `secret` | reCAPTCHA secret key (server-side) |
| `site_key` | reCAPTCHA site key (rendered in templates) |

Never commit `.env`.

## Notes

- SQLite (`db.sqlite3`) is used; no DB container needed.
