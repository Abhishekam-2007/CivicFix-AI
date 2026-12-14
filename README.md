# CivicFix AI — Smart City Problem Reporting & Resolution Platform (Local Mode)

A full-stack MERN application enabling citizens to report civic infrastructure issues with GPS coordinates, multi-image local uploads, rule-based smart triage, live OpenStreetMap visualization, Socket.IO real-time updates, and municipal authority/admin triage workflows — **running 100% locally with zero external API keys or paid accounts required**.

---

## Local Architecture Overview

- **Frontend (`client/`)**: React 18 + Vite, Tailwind CSS (Light & Dark Mode), React Router v7, Axios, Lucide React icons, Recharts analytics, Leaflet & OpenStreetMap, Socket.IO Client.
- **Backend (`server/`)**: Node.js + Express, Hybrid Persistence (`Mongoose` with local MongoDB Community Server when available, or automatic **Persistent JSON Storage Adapter** at `server/data/civicfix-db.json` when `mongod` is unavailable), JWT (`bcryptjs` password hashing + auto-generated local secret), Role-Based Access Control (`citizen`, `authority`, `admin`), Zod validation, Multer local uploads (`server/uploads/`), Helmet, CORS, Rate Limiting, Socket.IO.
- **Classification Engine**: Local modular rule-based classifier (`server/services/aiService.js`) analyzing descriptions, image filenames, and category hints, returning structured JSON clearly labeled as rule-based suggestions (`aiVerified: false`, `isRuleBased: true`).

---

## Quick Start (Zero External Accounts Needed)

### 1. Install Dependencies
```bash
npm run install:all
```

### 2. Configure Local Environment Files
Copy templates (already preconfigured for local mode):
```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

### 3. Seed Development Data (Recommended for First Run)
```bash
npm run seed
```
Seeded sample credentials (password: `Demo@1234`):
- **Citizen**: `citizen@civicfix.city`
- **Municipal Authority**: `authority@civicfix.city`
- **System Admin**: `admin@civicfix.city`

### 4. Start Backend and Frontend Servers
```bash
# Terminal 1 — Backend API + Socket.IO (http://localhost:5001)
npm run dev:server

# Terminal 2 — Frontend Vite Dev Server (http://localhost:5173)
npm run dev:client
```

Open `http://localhost:5173` in your browser.

---

## Environment Variables (Local Mode)

### `server/.env`
| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `5001` | Express & Socket.IO server port (avoids macOS AirPlay on 5000) |
| `NODE_ENV` | `development` | Environment mode |
| `STORAGE_MODE` | `auto` | `auto` (MongoDB if running, else persistent JSON), `json`, or `mongodb` |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017/civicfix_ai` | Local MongoDB URI (if installed) |
| `JWT_SECRET` | Auto-generated | Local signing secret (auto-persisted to `server/data/.jwt-secret` in dev if omitted) |
| `CLIENT_URL` | `http://localhost:5173` | Allowed CORS & Socket.IO origins |

### `client/.env`
| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:5001/api` | Backend REST API URL |
| `VITE_SOCKET_URL` | `http://localhost:5001` | Backend Socket.IO URL |

---

## Testing & Verification

Run all backend tests (both MongoDB and Persistent JSON Storage suites):
```bash
npm run test:server
```

Build the production frontend bundle:
```bash
npm run build:client
```
