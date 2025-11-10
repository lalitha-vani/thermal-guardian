# Thermal Guardian (mini app)

Monorepo with **frontend (Vite + React)** and **backend (Express + Sharp)**.  
Goal: Analyze MATLAB-generated infrared frames to detect overheating hotspots and likely damaged zones.

## Project structure
```
thermal-guardian/
  frontend/      # React app (Home, Upload analysis, Live tracking)
  backend/       # Express API; also serves built frontend for one-click deploy
```

## Local development
```bash
# terminal 1: build frontend
cd frontend
npm i
npm run dev   # http://localhost:5173

# terminal 2: backend (optional)
cd backend
npm i
npm start     # http://localhost:10000
```

## One-click Render + GitHub deployment (single service)
1. Create a **new GitHub repo** and upload this entire `thermal-guardian` folder.
2. On **Render → New → Web Service**:
   - **Repository**: your repo
   - **Root Directory**: `backend`
   - **Build Command**:
     ```bash
     cd ../frontend && npm ci && npm run build && cd ../backend && npm ci && mkdir -p public && cp -r ../frontend/dist/* ./public/
     ```
   - **Start Command**:
     ```bash
     node server.js
     ```
   - Runtime: Node 18+
3. Open the Render URL → you will see the app. (Express serves the built frontend from `backend/public`)

> If GitHub web UI refuses nested folders for you, first **upload the provided zip** to a new repo, then **"Add file → Upload files"** supports zips; alternatively use Git desktop/CLI.

## Using the app
- **Home** → two big actions: *Live tracking* (play frame sequence) and *Upload analysis* (single image/folder/zip).
- **Temperature calibration**: default 20–120°C linear map. Adjust to match MATLAB scale or colormap.
- **Hotspots**: top clusters (≥ 90th percentile) outlined; label shows estimated peak °C.
- **Risk**: HIGH if peak > (max - 10°C) after calibration.

## MATLAB integration tips
- Export frames as `PNG` to a folder: `frame_0001.png, frame_0002.png, ...`
- Optional: produce a `frames.zip` to use directly in Live tracking.
- If you want server-side analysis: `POST /api/analyze` with `form-data` field `image` (file). Response includes clusters & stats.

## Notes
- We avoid heavy native deps; `sharp` compiles on Render build automatically.
- No camera hardware required; "live" is simulated via frame playback.