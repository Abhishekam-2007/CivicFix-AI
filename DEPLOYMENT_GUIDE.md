# CivicFix AI — Production Deployment Guide (Netlify + Persistent Node.js Backend)

This guide covers deploying **CivicFix AI** publicly with **Netlify** for the React/Vite frontend (`client/dist`) and a **persistent Node.js host** (Render, Railway, or Fly.io) for the Express + Socket.IO backend (`server/`).

> **Important Architecture Notes**
> - **Do not deploy `server/` to serverless functions** (e.g., Netlify Functions or AWS Lambda): Socket.IO requires a persistent Node.js server with long-lived WebSocket/HTTP connections.
> - **Database & Uploads Persistence**: The local JSON file (`server/data/civicfix-db.json`) and local `server/uploads/` directory are intended for local development. On cloud PaaS hosts with ephemeral filesystems, attach a **MongoDB database (`MONGODB_URI`)** and either a **persistent disk mount** for `server/uploads` or external object storage so user accounts, complaints, and images are not wiped on redeploy.

---

## 1. Frontend Build & Netlify Configuration

### Build Commands & Directories
- **Base Directory (Git deploy)**: `client`
- **Frontend Build Command**:
  - From repo root: `npm run build --prefix client`
  - Inside `client/`: `npm run build`
- **Netlify Publish Directory**:
  - From repo root / Drag-and-Drop: `client/dist`
  - With `netlify.toml` (`base = "client"`): `dist`

### Exact Folder to Drag and Drop into Netlify
Upload ONLY this folder via Netlify Drop (`https://app.netlify.com/drop`):

```text
client/dist
```

Do **not** drag and drop the root `cia3/` folder or `client/` directly—`client/dist` contains the compiled `index.html`, `assets/`, and `_redirects` (`/* /index.html 200`) needed so refreshing `/dashboard`, `/login`, `/admin`, `/map`, or `/complaints/:id` never returns a 404.

### Netlify Environment Variables (Required for Git Builds)
Set these in **Netlify → Site configuration → Environment variables** before triggering a build (Vite bakes `VITE_*` variables into the bundle at build time):

| Variable | Example Value | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | `https://your-civicfix-backend.onrender.com/api` | Production backend REST API base URL |
| `VITE_SOCKET_URL` | `https://your-civicfix-backend.onrender.com` | Production Socket.IO server URL |

> **Drag-and-Drop Note**: If deploying via manual drag-and-drop instead of Git, create `client/.env.production` locally with your production backend URLs, run `npm run build --prefix client`, and then drag and drop the freshly built `client/dist` folder. Do not commit `.env.production` with private URLs/secrets if not desired.

---

## 2. Backend Hosting Requirements & Configuration

### Hosting Requirements
Deploy `server/` to a persistent Node.js platform such as **Render Web Service**, **Railway**, or **Fly.io**:
- **Root Directory**: `server`
- **Build Command**: `npm install`
- **Start Command**: `npm start` (`node server.js`)
- **Health Check Path**: `/api/health`
- **Node Version**: Node 20+ (LTS)
- **Database**: MongoDB (e.g., MongoDB Atlas or managed MongoDB container).
- **Persistent Storage**: Attach a persistent volume at `/app/uploads` (or `server/uploads`) if storing uploaded complaint images locally on the server.

### Backend Environment Variables
Set these in your backend host's Environment Variables panel:

| Variable | Required | Example / Value | Notes |
| --- | --- | --- | --- |
| `NODE_ENV` | Yes | `production` | Enables production CORS enforcement, `combined` logging, and strips dev hints |
| `PORT` | Auto/Yes | `5001` (or host-injected) | `server.js` automatically reads `process.env.PORT` |
| `STORAGE_MODE` | Yes | `mongodb` | Enforces real database persistence (`auto` also works if `MONGODB_URI` is set) |
| `MONGODB_URI` | Yes | `mongodb+srv://...` | MongoDB connection string for users, complaints, notifications, departments |
| `JWT_SECRET` | Yes | `<64-char random hex>` | Required in production; server refuses to start if missing |
| `JWT_EXPIRES_IN` | No | `7d` | JWT token expiration |
| `CLIENT_URL` | Yes | `https://your-site.netlify.app` | Comma-separated allowed Netlify domain(s) for CORS and Socket.IO |

---

## 3. Step-by-Step: Connecting Frontend and Backend

1. **Deploy the Backend (`server/`)**:
   - Create a Web Service on Render or Railway pointing to `server/`.
   - Add `NODE_ENV=production`, `STORAGE_MODE=mongodb`, `MONGODB_URI`, and a strong `JWT_SECRET`.
   - Deploy and copy the live HTTPS URL (e.g., `https://civicfix-api.onrender.com`).
   - Verify `https://civicfix-api.onrender.com/api/health` returns HTTP `200` with `"database": "connected"`.
2. **Deploy the Frontend (`client/dist`) to Netlify**:
   - **Git Deploy**: Connect your repo (Netlify uses root `netlify.toml`), set `VITE_API_URL=https://civicfix-api.onrender.com/api` and `VITE_SOCKET_URL=https://civicfix-api.onrender.com`, and deploy.
   - **Drag-and-Drop Deploy**: Set those two variables in `client/.env.production` locally, run `npm run build --prefix client`, then drag and drop `client/dist` into Netlify Drop.
3. **Lock Down Backend CORS**:
   - Copy your live Netlify URL (e.g., `https://civicfix-app.netlify.app` — no trailing slash needed).
   - Set `CLIENT_URL=https://civicfix-app.netlify.app` in your backend host environment variables and restart/redeploy the backend.

---

## 4. Post-Deployment Verification Checklist

After both frontend and backend are live:

1. **SPA Route Refresh Check**:
   - Visit `/`, `/login`, `/register`, `/map`, and refresh the browser (`Cmd+R` / `F5`) on `/dashboard`, `/admin`, and `/map` — confirm every route renders without a Netlify `Page Not Found` error.
2. **Registration & Login**:
   - Register a new citizen account at `/register`, log out, and log back in at `/login`. Verify `GET /api/auth/me` returns `200`.
3. **Complaint Reporting & Image Upload**:
   - Go to `/report`, upload a `.png` or `.jpg` image, click **Suggest Category & Priority**, select a location on the map (or **Capture GPS Location** over HTTPS), and submit.
   - Confirm redirect to `/complaints/CFX-...`, verify the uploaded image renders, and confirm the map marker appears at the saved coordinates.
4. **Real-Time Socket.IO Notifications**:
   - Open two browser windows: one logged in as an **Authority** user (`/authority`) and one as a **Citizen** (`/dashboard`).
   - Confirm the top bar shows `Live Socket Connected`.
   - Submit a new complaint from the Citizen window and confirm the Authority window receives a real-time notification toast and bell increment.
   - Assign/resolve the complaint from the Authority window and confirm the Citizen window receives a real-time notification and can click **Confirm Resolved**.
