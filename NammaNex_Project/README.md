# NammaNex — 3xRV Hackathon'26

**Citizen-first AI for Bengaluru civic services**

NammaNex brings four capabilities into one citizen journey:
1. Kannada / English complaint intake.
2. Similar-complaint detection using issue category, text overlap and location.
3. Explainable department suggestions.
4. Ticket IDs, status tracking and status history.

## Run the full-stack MVP locally

Requirements: Python 3.10+

```bash
cd NammaNex_Project
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000** in your browser.

The FastAPI backend serves the web app and provides the API. SQLite database `nammanex.db` is created automatically on first run.

## Try the demo
1. Register a new account with your name, email and password (8+ characters).
2. Submit: `There is a large pothole near the bus stop` with location `Jayanagar 4th Block`.
3. Submit a similar report at the same location to trigger duplicate detection.
4. View your dashboard and open a ticket to see its current status and history.
5. Try Kannada sample text such as `ರಸ್ತೆಯಲ್ಲಿ ಗುಂಡಿ ಇದೆ` (the category rules include common Kannada issue terms).

## Architecture

Browser UI (HTML/CSS/JavaScript)
→ FastAPI REST API
→ authentication + issue classification + duplicate matching + routing logic
→ SQLite database (users, reports, application records and status history).

## What's implemented vs. integration-ready

**Implemented in this MVP**
- Responsive homepage and dashboard.
- Registration and login with password hashing and signed session tokens.
- Report submission and retrieval through API.
- SQLite persistence for users, reports, tickets and status history.
- Rule-based issue categorisation and transparent department suggestions.
- Similar-report detection based on category, location and overlapping words.
- Ticket tracking and status history.

**Next integrations for a production-grade hackathon build**
- Real AI / LLM API for robust Kannada-English translation, voice transcription and intent classification. Current MVP uses transparent keyword rules; it does not call an external AI model.
- Verified geocoding and interactive map provider (Google Maps / Mappls / OpenStreetMap-based service). Current MVP stores area/landmark text; no live map or GPS tracking is enabled.
- Approved civic department / BBMP integration and verified service-level workflows. Current routing is a recommendation only, not an official submission.
- Production database (PostgreSQL), HTTPS, secure secret management, rate limiting, email/OTP verification, backups and privacy review.
- Admin dashboard and role provisioning. Status-update endpoint is admin-only; create an admin role through controlled database setup before demoing official updates.

## Important demo safety notes
- This is a local hackathon prototype using sample data. It is not connected to BBMP or any government database.
- Do not enter real sensitive personal information.
- Before deployment, replace `CHANGE_THIS_DEMO_SECRET_BEFORE_DEPLOYMENT` in `main.py` with a secure environment-managed secret, restrict CORS, and complete security testing.
