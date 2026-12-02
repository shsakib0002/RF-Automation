# RF-Automation

Full-stack ISP radio-link monitoring dashboard. The backend serves radio link status over an API, and the frontend is a single-page dashboard that displays it.

## What it does

- Backend (`rf-automation-backend`): an Express server that exposes link status at `GET /api/links` and a health check at `GET /health`.
- Frontend: a single `index.html` dashboard ("RF Automation | Radio Link Monitor") that presents radio links grouped by POP.

## Tech stack

- Backend: Node.js, Express, CORS, dotenv, Google APIs (`googleapis`, `google-auth-library`)
- Frontend: plain HTML/CSS/JavaScript (single `index.html`)

## Structure

```
RF-Automation/
├── backend/
│   ├── server.js            # Express app: /api/links, /health
│   ├── src/
│   │   ├── controllers/     # Link-status controller
│   │   └── services/        # Link-data services (Google APIs)
│   ├── package.json
│   └── Dockerfile
└── frontend/
    └── index.html           # Monitoring dashboard
```

## How to run

Backend (from `backend/`):

```bash
npm install
npm start
```

The server listens on `PORT` (default `3000`). Check it is up at `GET /health`, which returns "Backend Active".

Frontend: open `frontend/index.html` in a browser and point it at the running backend.
