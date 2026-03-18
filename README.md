# GrowthMap (SDGP)

GrowthMap is a career guidance platform with:

- React + Vite frontend
- Node.js + Express backend (main API)
- MongoDB for persistence
- Optional Python/Flask ML service

This README explains how to run the project locally.

## 1. Prerequisites

Install the following:

- Node.js 18+ (recommended: latest LTS)
- npm 9+
- Python 3.10+ (only if you need the Flask ML service)
- MongoDB connection (local MongoDB or MongoDB Atlas URI)

## 2. Project Structure

- frontend: React client (Vite)
- backend: Express API and seed scripts
- dataset: model/training/testing scripts and ML artifacts
- docs: project documentation

## 3. Environment Setup

Create or update backend/.env:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
FRONTEND_ORIGIN=http://localhost:5173
JOB_TRENDS_SIM_INTERVAL_MS=15000
```

Notes:

- PORT defaults to 5000 if omitted.
- FRONTEND_ORIGIN is used for Socket.IO CORS.
- JOB_TRENDS_SIM_INTERVAL_MS controls job trend live simulation frequency.

## 4. Install Dependencies

From project root, run in separate terminals:

### Backend dependencies

```bash
cd backend
npm install
```

### Frontend dependencies

```bash
cd frontend
npm install
```

## 5. Seed Job Trends Data (recommended before first run)

```bash
cd backend
node seed.js
```

Expected output includes:

- Connected to MongoDB for monthly job trends seeding...
- Job trend data seeded successfully: ...

## 6. Run the Application

Run backend and frontend in separate terminals.

### Terminal A: Start backend

```bash
cd backend
npm run dev
```

Backend URL:

- http://localhost:5000

### Terminal B: Start frontend

```bash
cd frontend
npm run dev
```

Frontend URL:

- http://localhost:5173

## 7. Verify Core Endpoints

### Job trends roles

```bash
curl http://localhost:5000/api/job-trends/roles
```

### Job trends data

```bash
curl "http://localhost:5000/api/job-trends?role=AI%20Engineer&months=24"
```

### Job trends stats

```bash
curl "http://localhost:5000/api/job-trends/stats?role=AI%20Engineer&months=24"
```

Frontend page:

- http://localhost:5173/job-trends

## 8. Optional: Run Python ML Service

Only needed for Python/Flask-based ML endpoints.

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install flask flask-cors pymongo numpy joblib python-dotenv scikit-learn requests
flask --app app run --host 127.0.0.1 --port 5001
```

Important:

- Run Flask on 5001 to avoid conflict with Node backend on 5000.

## 9. Common Issues and Fixes

### 9.1 Missing script: dev

Cause:

- Running npm run dev from project root.

Fix:

- Run it inside backend or frontend folders.

### 9.2 macOS permission error for npm binaries

Example:

- bad interpreter: Operation not permitted
- Permission denied for nodemon or vite

Fix:

```bash
# run inside affected folder (backend or frontend)
xattr -dr com.apple.quarantine node_modules
chmod +x node_modules/.bin/*
```

### 9.3 Port already in use

Check and kill process:

```bash
lsof -nP -iTCP:5000 -sTCP:LISTEN
lsof -nP -iTCP:5173 -sTCP:LISTEN
kill -9 <PID>
```

### 9.4 No job trend data shown

Fix:

- Run backend seed script again:

```bash
cd backend
node seed.js
```

## 10. Helpful Commands

Build frontend:

```bash
cd frontend
npm run build
```

Syntax check backend files:

```bash
cd backend
node --check server.js
```

## 11. Additional Documentation

- docs/job-trends-feature.md: full Job Trends feature design and runbook
- docs/README.md: docs index
