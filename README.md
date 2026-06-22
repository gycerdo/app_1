# AcoWaste Backend

Node + Express API backed by Neon Postgres. Deploys to Render.
Provides real auth + real nearby-user data for the Flutter app's radar/map screen.

## 1. Create the Neon database
1. Go to https://console.neon.tech → New Project (e.g. `acowaste`).
2. Open the project → **Connection Details** → copy the **pooled connection string**.
3. Paste it into `.env` as `DATABASE_URL` (see `.env.example`).

## 2. Local setup
```bash
cp .env.example .env
# fill in DATABASE_URL, JWT_SECRET, GEMINI_API_KEY
npm install
npm run migrate   # creates users, scans, pickup_requests tables in Neon
npm start         # runs on http://localhost:4000
```

## 3. Deploy to Render
1. Push this folder to a GitHub repo (or use Render's "Deploy from Git" with this repo).
2. Render → New → Web Service → connect the repo.
3. Render auto-detects `render.yaml`. If not, set manually:
   - Build command: `npm install`
   - Start command: `npm start`
4. In Render's **Environment** tab add:
   - `DATABASE_URL` = your Neon pooled connection string
   - `JWT_SECRET` = a long random string
   - `GEMINI_API_KEY` = your Gemini key (kept server-side only now)
5. After first deploy, open the Render **Shell** tab and run:
   ```bash
   npm run migrate
   ```
6. Your API is live at `https://YOUR-SERVICE.onrender.com`.

## API Reference

| Method | Path | Auth | Body / Query | Purpose |
|---|---|---|---|---|
| POST | `/auth/register` | – | `name, email, password, role(user\|collector\|coordinator), phone, vehicle_reg?` | Create account |
| POST | `/auth/login` | – | `email, password` | Get JWT |
| GET | `/users/nearby` | JWT | `?lat=&lng=&radius_km=` | Real collectors/coordinators near a point |
| POST | `/users/location` | JWT | `latitude, longitude, location_detail?, status?` | Collector/coordinator pushes live GPS |
| GET | `/users/me` | JWT | – | Current user profile |
| POST | `/scans` | JWT | detection fields + lat/lng | Save a real scan result |
| GET | `/scans/mine` | JWT | – | List my past scans |
| POST | `/scans/detect` | JWT | `image_base64, material_input` | Server-side Gemini vision call (key never leaves the server) |

All authenticated requests need header: `Authorization: Bearer <token>`.

## Notes
- Collector and coordinator accounts should call `POST /users/location` every ~30s
  (e.g. from a background timer) so the `/users/nearby` results reflect real,
  current positions instead of generated ones.
- `role` determines what the Flutter app shows after login: `user` → waste detection
  home, `collector` ("Mbeba Taka") → pickup/location screen, `coordinator` →
  oversight/dashboard screen.
