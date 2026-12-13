# REUNORA

REUNORA is a humanitarian aid and emergency-response coordination platform for Bangladesh. It combines a web dashboard and citizen portal with an API for coordinating cases, NGOs, volunteers, alerts, messages, and reporting.

## Features

- Operations dashboard with case, NGO, volunteer, and analytics views
- Citizen portal for submitting aid requests
- NGO and volunteer registration and coordination
- Emergency alerts, case evidence uploads, and partner messaging
- AI insights and chat endpoints
- CSV and executive-summary exports
- FastAPI interactive API documentation

## Technology

- Frontend: HTML, CSS, and vanilla JavaScript
- Backend: Python, FastAPI, and SQLAlchemy
- Database: MySQL/MariaDB when configured and available; otherwise SQLite
- Maps: Leaflet with OpenStreetMap tiles; no API key or billing account is required for local/demo use

## Requirements

- Windows 10 or later
- Python 3.12 recommended
- Node.js/npm (optional; required only for the `npm start` shortcut)
- MySQL/MariaDB is optional; the application falls back to SQLite

Python 3.12 is recommended because the backend pins Pydantic 2.9.2 and its compiled dependencies, which may not have prebuilt wheels for newer Python versions.

## Start the system on Windows

The commands below use PowerShell and assume the terminal is open in the project root (the folder containing this `README.md`). Python 3.12 is recommended.

### First-time setup

1. Copy the environment template:

   ```powershell
   Copy-Item .\backend\.env.example .\backend\.env
   ```

2. Generate a private key:

   ```powershell
   py -3.12 -c "import secrets; print(secrets.token_urlsafe(32))"
   ```

   Put the generated value in `backend\.env` as `SECRET_KEY`. The API refuses to start without it.

3. Confirm that Python 3.12 is installed:

   ```powershell
   py -3.12 --version
   ```

   If this command is not recognized, install Python 3.12 and enable the Python launcher during installation.

4. Create the virtual environment and install the backend dependencies:

   ```powershell
   py -3.12 -m venv .\backend\.venv
   .\backend\.venv\Scripts\python.exe -m pip install -r .\backend\requirements.txt
   ```

5. If you are starting with an empty database and want the sample/demo records, seed it once:

   ```powershell
   .\backend\.venv\Scripts\python.exe .\backend\seed.py
   ```

   The backend creates missing database tables when it starts. It attempts to connect to MySQL and falls back to `backend\carebridge.db` (SQLite) if MySQL is unavailable. You do not need to configure a maps API key for local use.

### Start the server

After setup, run this from the project root whenever you want to start REUNORA:

```powershell
npm start
```

This runs the Windows launcher, which starts the backend and opens the landing page. Keep the terminal open while using the app and stop the server with **Ctrl+C**. Alternatively, start the backend directly:

```powershell
.\backend\.venv\Scripts\python.exe -m uvicorn main:app --app-dir .\backend --host 127.0.0.1 --port 8000 --reload
```

If port `8000` is already in use, stop the other server process or change `--port 8000` in the direct command to another port and use that port in the URLs below.

Open these URLs after the server starts:

- Landing page: <http://127.0.0.1:8000/app/landing.html>
- Operations dashboard: <http://127.0.0.1:8000/app/index.html>
- Citizen portal: <http://127.0.0.1:8000/app/user-portal.html>
- API documentation: <http://127.0.0.1:8000/docs>
- Health check: <http://127.0.0.1:8000/api/health>

## Database configuration

By default, the backend attempts to connect to MySQL at `127.0.0.1:3306` using the `root` user and database `carebridge`. If the connection fails, it automatically uses SQLite.

To configure MySQL or other settings, edit the `backend\.env` file created during first-time setup:

Set `DB_TYPE`, `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DATABASE` as needed.

Do not commit `backend\.env` or share production secrets.

## Demo access

The seeded demo administrator account is:

- Email: `argho@carebridge.org`
- Password: `demo123`

Use demo credentials for local testing only. Change or disable them before deploying the application.

## API overview

All API routes use the `/api` prefix. Available groups include:

| Area | Base path |
| --- | --- |
| Authentication | `/api/auth` |
| Cases | `/api/cases` |
| NGOs | `/api/ngos` |
| Volunteers | `/api/volunteers` |
| Alerts | `/api/alerts` |
| Messages | `/api/messages` |
| Analytics | `/api/analytics` |
| AI insights and chat | `/api/ai` |
| Exports | `/api/export` |

For endpoint details and request schemas, use the interactive docs at `/docs`.

## Project layout

```text
.
├── backend/
│   ├── main.py              # FastAPI application
│   ├── database.py          # Database configuration and sessions
│   ├── models.py            # SQLAlchemy models
│   ├── routers/             # API route modules
│   ├── seed.py              # SQLite/demo data seeder
│   └── requirements.txt     # Python dependencies
├── assets/                  # Static assets
├── index.html               # Operations dashboard
├── landing.html             # Public landing page
├── user-portal.html         # Citizen portal
└── start.ps1                # PowerShell launcher
```

## Author

[Khan Israk Ahmed](https://github.com/KhanIsrakAhmed)
