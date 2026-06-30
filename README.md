# RevenueMissionAgent Meeting Scheduler

Simple FastAPI + PostgreSQL app for the public RevenueMissionAgent blueprint page. Visitors first see how AI agents automate revenue work, then reveal the meeting intake by clicking a schedule CTA. They can request a blueprint meeting without creating an account and choose a one-hour India Standard Time slot between 8:00 AM and 5:00 PM. Accepted requests are stored in Postgres and trigger emails to the customer and `sales@rmagent.com`.

## Run With Docker

1. Copy `.env.example` to `.env` and set production-safe values.
2. Start the app:

```bash
docker compose up --build
```

3. Open `http://localhost:8000/`.

The legacy URL `http://localhost:8000/rma-schedule-meeting.html` also serves the new FastAPI-backed page.

## Email Behavior

Set `MEETING_LINK` to the meeting room or scheduler link you want customers and admins to receive.

If `SMTP_HOST` is empty, the app logs the customer/admin emails instead of sending them. For live email, configure:

```text
SMTP_HOST
SMTP_PORT
SMTP_USERNAME
SMTP_PASSWORD
SMTP_STARTTLS
EMAIL_FROM
```

## Security Notes

- No public signup, login, password, dashboard, or payment routes.
- Strict Pydantic validation for all submitted fields.
- Meeting time is constrained to one-hour IST slot starts from `08:00` through `16:00`.
- Honeypot field rejects basic bot submissions.
- Per-IP in-memory rate limiting protects the public form.
- Trusted hosts, security headers, and same-origin CORS defaults are enabled.
- Database and SMTP credentials are environment variables.
- Emails are plain text to avoid unsafe HTML injection.

For a multi-instance production deployment, replace the in-memory rate limiter with Redis or your edge provider's rate limit policy.

## Local Python Run

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
set DATABASE_URL=postgresql+psycopg://rma_scheduler:rma_scheduler@localhost:5432/rma_scheduler
uvicorn app.main:app --reload
```

## Tests

```bash
pytest
```
