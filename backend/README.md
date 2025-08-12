# Personal Finance Tracker - Backend

Minimal Express server for the Personal Finance Tracker.

## Quickstart

1) Install dependencies
```bash
cd backend
npm install
```

2) Run in development (auto-reload)
```bash
npm run dev
```

3) Health check
```bash
curl http://localhost:5000/healthz
```

## Environment
Create a `.env` file (optional):
```bash
PORT=5000
NODE_ENV=development
CORS_ORIGIN=*
```

## Endpoints
- GET `/healthz` → `{ status: 'ok' }`
- GET `/api/v1` → basic API info
