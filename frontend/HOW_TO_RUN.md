# Khadamat - How To Run (From Zero)

This guide explains how to run the Khadamat project on a new Windows PC after copying the project folder.

## 1. What You Are Running

Khadamat has two parts that must run together:

| Part | Path | Purpose | Local URL |
|---|---|---|---|
| Frontend app (Expo / React Native Web) | project root | The user interface (web + mobile codebase) | `http://localhost:8081` |
| Backend API (Express / Node.js) | `server/` | REST API, auth, requests, offers, messages, notifications | `http://localhost:5000/api` |

The frontend talks to the backend on port `5000`.

## 2. Prerequisites

Install these before running the project:

1. **Node.js 20 or newer** (LTS recommended).
   - Download: https://nodejs.org/
   - npm is installed automatically with Node.js.
2. **A code editor / terminal** (PowerShell or Windows Terminal is fine).
3. **MongoDB Atlas account** (optional).
   - Not required for local testing. If MongoDB is not configured or unreachable, the backend automatically uses an in-memory mock store.
   - Mock-store data is temporary and resets when the backend stops.

Verify installation:

```powershell
node -v
npm -v
```

Expected: Node `v20+` and npm `v10+` (newer is fine).

## 3. Copy The Project To The New PC

Copy the whole project folder, for example:

```text
D:\opencode\anwer-main
```

Do **not** copy these folders if they exist (they are large or machine-specific):

- `node_modules/` (root)
- `server/node_modules/`
- `.expo/`
- `.expo-bundle-check/`

If you already copied them, delete them and reinstall dependencies on the new PC.

## 4. Install Dependencies

Open PowerShell and install dependencies for both parts.

### 4.1 Frontend dependencies

```powershell
cd D:\opencode\anwer-main
npm install
```

### 4.2 Backend dependencies

```powershell
cd D:\opencode\anwer-main\server
npm install
```

### If `npm install` fails with an `ERESOLVE` peer dependency error

This project already includes a root `.npmrc` with:

```ini
legacy-peer-deps=true
```

That setting is required because `@iconscout/react-native-unicons@2.2.2` declares an old React peer range while this project uses React 19.2 (Expo 57). The package works correctly with this project's React version.

If the `.npmrc` was removed, run:

```powershell
cd D:\opencode\anwer-main
npm install --legacy-peer-deps
```

## 5. Configure Backend Environment (Optional)

The backend can run without a `.env` file in mock mode. For persistent data, configure MongoDB.

1. Copy the example file:

```powershell
cd D:\opencode\anwer-main
Copy-Item server\.env.example server\.env
```

2. Open `server\.env` and set values:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/munafizeen?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
```

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `MONGODB_URI` | Recommended | MongoDB Atlas connection string. If missing/unreachable, backend falls back to in-memory mock store. |
| `JWT_SECRET` | Recommended | Secret used to sign login tokens. Set a real secret for any shared deployment. |
| `PORT` | No | Backend port. Keep `5000` for local development because the frontend expects port `5000`. |
| `GROQ_API_KEY` | Optional | Enables server-side voice transcription (`whisper-large-v3-turbo`). |
| `OPENAI_API_KEY` | Optional | Optional fallback for server-side voice transcription. |
| `GEMINI_API_KEY` | Optional | Optional fallback for server-side voice transcription. |

If no transcription API key is set, the web app can still transcribe voice notes locally in the browser (Whisper model download happens on first use).

## 6. Run The Project

You need **two terminals**: one for backend, one for frontend.

### Terminal 1 - Start backend

```powershell
cd D:\opencode\anwer-main\server
npm start
```

For auto-restart during development:

```powershell
npm run dev
```

Backend should show something like:

```text
Khadamat Backend API running on http://localhost:5000
```

If MongoDB is not connected, it may show:

```text
Running in resilient fallback mode (In-Memory Mock Store Active)
```

This is normal for local testing without MongoDB.

### Terminal 2 - Start frontend (web)

```powershell
cd D:\opencode\anwer-main
npm run web
```

Or:

```powershell
npx expo start --web --port 8081
```

When Expo is ready, open:

```text
http://localhost:8081
```

## 7. Quick Check

After both terminals are running, verify:

1. Backend health:

```powershell
curl.exe http://localhost:5000/api/health
```

Expected JSON includes `"status":"online"`.

2. Backend requests endpoint:

```powershell
curl.exe http://localhost:5000/api/requests
```

3. Frontend:
   - Open `http://localhost:8081`
   - The home screen should load.
   - Creating/loading data requires the backend to be running.

## 8. Running On Android / iOS (Optional)

The project is an Expo app, so it can also run on mobile targets.

Start Expo:

```powershell
cd D:\opencode\anwer-main
npm run start
```

Then use:

- `npm run android` for Android
- `npm run ios` for iOS (macOS only)
- Expo Go / emulator from the Expo terminal menu

### Important for real phone testing

The frontend API client (`src/services/api.js`) uses:

- Web: `http://<current-hostname>:5000/api`
- Native fallback: `http://localhost:5000/api`

For a real phone, `localhost` means the phone itself, not your PC. Make sure:

- The phone and PC are on the same Wi-Fi network.
- The backend is running on the PC.
- Port `5000` is allowed through Windows Firewall.
- The app is opened from the same machine hostname/IP context that resolves to the PC.

If needed, update the API base URL logic in `src/services/api.js` to point to your PC LAN IP (for example `http://192.168.1.10:5000/api`).

## 9. Useful Commands

### Frontend (root)

```powershell
npm run start     # Expo interactive dev server
npm run web       # Expo web
npm run android   # Expo Android
npm run ios       # Expo iOS
```

### Backend (`server/`)

```powershell
npm start         # Run API server
npm run dev       # Run API server with --watch
```

## 10. Common Problems

### Port 5000 already in use

Find and stop the process using port 5000:

```powershell
Get-NetTCPConnection -LocalPort 5000 -State Listen
Stop-Process -Id <PID> -Force
```

### Port 8081 already in use

Start Expo on another port:

```powershell
npx expo start --web --port 8082
```

Note: the backend still needs to run on port `5000` unless you also change `src/services/api.js`.

### Backend says MongoDB warning / mock fallback

This means MongoDB was not connected. The app can still run with temporary in-memory data. To use real persistent data, check:

- `server/.env` exists
- `MONGODB_URI` is correct
- Your IP/network is allowed in MongoDB Atlas
- The database user/password are correct

### `npm install` fails

Make sure:

- Node.js 20+ is installed
- You are in the correct folder (`D:\opencode\anwer-main` for frontend, `D:\opencode\anwer-main\server` for backend)
- `node_modules` from another machine was deleted before reinstalling
- Root `.npmrc` still contains `legacy-peer-deps=true`

### App opens but data does not load

Check that the backend is running:

```powershell
curl.exe http://localhost:5000/api/health
```

If the backend is down, start it first, then refresh the web app.

## 11. Project Structure (Quick Reference)

```text
.
├── App.js                 # Frontend app entry
├── package.json           # Frontend dependencies/scripts
├── HOW_TO_RUN.md          # This guide
├── src/                   # Frontend source code
├── server/
│   ├── server.js          # Backend entry
│   ├── package.json       # Backend dependencies/scripts
│   ├── .env.example       # Backend environment template
│   ├── routes/            # API routes
│   ├── models/            # MongoDB models
│   └── lib/               # DB connection, mock store, geo helpers
└── vercel.json            # Backend deployment config
```
