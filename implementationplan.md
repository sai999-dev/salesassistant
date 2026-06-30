# RevenueMissionAgent Meeting Scheduler Implementation Plan

## Goal

Build a simple, secure meeting scheduling application for RevenueMissionAgent. Public visitors can request a growth meeting without creating an account. The system stores validated requests in PostgreSQL and sends automated meeting details to both the customer and the admin address `sales@rmagent.com`.

## Product Rules

- Public visitors must not see login, signup, account creation, password, dashboard, or payment flows.
- The first screen is the actual meeting request experience.
- The page name is `Schedule Your Revenue Agent Blueprint`.
- Site name is `RevenueMissionAgent`.
- Admin-created RevenueMissionPortal access is mentioned only as a post-onboarding step.
- Submissions show the required success screen after the backend accepts the request.
- Customers select one-hour IST slots from 8:00 AM through 5:00 PM; no free-form time or timezone picker is shown.
- The meeting intake form is hidden on initial page load and revealed only after a schedule meeting CTA is clicked.

## Architecture

- `FastAPI` serves the page, static assets, health endpoint, and meeting request API.
- `PostgreSQL` stores meeting requests.
- `SQLAlchemy` handles database access with parameterized queries.
- `Pydantic` validates and normalizes inbound data.
- SMTP settings are environment-driven. If SMTP is not configured, emails are written to logs so local development remains fast.
- Docker Compose runs the API and PostgreSQL together.

## Data Flow

1. Visitor completes the public schedule form.
2. Browser submits JSON to `POST /api/meeting-requests`.
3. Backend validates field lengths, email format, allowed industry, allowed goals, meeting date, allowed one-hour IST slot, fixed IST timezone, and anti-spam honeypot.
4. Backend stores the request in PostgreSQL with a generated request id and status.
5. Backend sends a customer email containing the meeting link and request summary.
6. Backend sends an admin email to `sales@rmagent.com` containing full meeting details.
7. Frontend shows the success screen.

## Security Controls

- No public account creation or authentication surface.
- Strict request validation and length limits.
- Server-side slot validation rejects arbitrary times and non-IST timezone values.
- Honeypot field for basic bot filtering.
- Per-IP in-memory rate limiting for meeting submissions.
- Security headers middleware.
- Trusted host middleware driven by environment.
- Same-origin CORS by default.
- Environment variables for secrets and SMTP credentials.
- Database credentials are provided through Docker/environment, not hardcoded.
- Plain-text email rendering avoids unsafe HTML injection.
- No stack traces returned to customers.

## Files To Create Or Update

- `implementationplan.md`
- `app/main.py`
- `app/config.py`
- `app/database.py`
- `app/models.py`
- `app/schemas.py`
- `app/email_service.py`
- `app/security.py`
- `app/templates/schedule.html`
- `app/static/styles.css`
- `app/static/app.js`
- `tests/test_validation.py`
- `requirements.txt`
- `Dockerfile`
- `docker-compose.yml`
- `.env.example`
- `README.md`

## Verification Checklist

- [x] Python files compile.
- [x] Pydantic validation rejects invalid payloads.
- [x] Frontend posts to the FastAPI endpoint.
- [x] Docker Compose configuration is present for app plus PostgreSQL.
- [x] README explains local setup and email configuration.
- [x] Plan is updated after implementation.

## Implementation Status

Completed:

- FastAPI app, page route, health route, and meeting request API.
- PostgreSQL-ready SQLAlchemy model and Docker Compose database service.
- Strict schema validation, honeypot, rate limiting, trusted hosts, and security headers.
- Automated customer/admin email flow with SMTP configuration and development logging fallback.
- Premium RevenueMissionAgent meeting page with reusable frontend component functions.
- One-hour IST slot picker from 8:00 AM to 5:00 PM, replacing free-form time/timezone controls.
- CTA-triggered booking reveal so visitors first see the premium RevenueMissionAgent story, not a heavy form.
- Generated project-local visual asset for the growth system panel.
- Tests and local verification using a temporary SQLite database.

Local note:

- Docker Compose config validates, but Docker Desktop's Linux engine was not running during verification, so the app/PostgreSQL containers could not be started in this session.
