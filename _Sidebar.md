<html>
<body>

## Page: Home

**NexusCore** is a game library web application with built-in cloud gaming support. It lets you browse and manage a game catalog through a web client, and stream games from a "real" Windows PC to a browser anywhere on the network (or across networks via Tailscale).

### Tech stack

| Layer | Technology |
|---|---|
| API | C# / ASP.NET Core (.NET 10) |
| Client | React + Vite |
| Cloud agent | Node.js (Windows-only, handles screen stream + input + game launch) |
| Database | MySQL 8.x |

### Core capabilities

- Game library browsing and management (Admin panel for adding/editing games)
- User accounts with role-based access (Admin, Developer, and standard users)
- Cloud gaming: stream a game running on a "Real" server PC to any browser, with keyboard/mouse passthrough
- Flexible network topologies: everything on one PC, split across two PCs (via Tailscale), or fully split across three PCs

### Wiki contents

- [[Getting Started](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-getting-started)](#page-getting-started)
- [[Testing Modes: One, Two, and Three PCs](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-testing-modes)](#page-testing-modes)
- [[Cloud Gaming Setup](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-cloud-gaming-setup)](#page-cloud-gaming-setup)
- [[Configuration Reference](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-configuration-reference)](#page-configuration-reference)
- [[Architecture & Project Structure](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-architecture--project-structure)](#page-architecture--project-structure)
- [[Troubleshooting](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-troubleshooting)](#page-troubleshooting)
- [[Contributing](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-contributing)](#page-contributing)

---

## Page: Getting Started

### Prerequisites

| Tool | Version | Used by |
|------|---------|---------|
| [[.NET SDK](https://dotnet.microsoft.com/download)](https://dotnet.microsoft.com/download) | 10.x | API |
| [[Node.js](https://nodejs.org/)](https://nodejs.org/) | 18+ (LTS) | React client + cloud agent |
| [[MySQL](https://dev.mysql.com/downloads/)](https://dev.mysql.com/downloads/) | 8.x | Database (XAMPP/WAMP is fine) |

> MySQL must be running on port **3306** before starting the app.

### Quick start (Windows)

1. Clone the repo:
   ```powershell
   git clone https://github.com/Crashouks/NexusCore.git
   cd NexusCore
   ```
2. Start **MySQL**.
3. Double-click **`start-site-network.bat`** — this launches the website and API.
4. Open **http://localhost:5173** and sign in with a [[default account](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#default-login-accounts)](#default-login-accounts).

On first run, the launcher automatically creates `.env` files, installs dependencies, seeds the database, and starts both the API and the Vite client. If seeding fails, edit `nexuscore\.env` and set `DB_PASSWORD`.

For multi-PC / remote testing (e.g. streaming to another device over Tailscale), see [[Testing Modes](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-testing-modes)](#page-testing-modes).

### Quick start (macOS / Linux — server only)

The cloud **agent is Windows-only**, but the website and API can run on macOS/Linux:

```bash
git clone https://github.com/Crashouks/NexusCore.git
cd NexusCore/nexuscore

cp .env.example .env
cp client/.env.example client/.env
# Edit .env — set DB_PASSWORD if needed

npm run setup
npm run seed
npm run dev
```

Open **http://localhost:5173**.

### Launchers

| File | Purpose |
|------|---------|
| `start-site-network.bat` | Website + API (binds `0.0.0.0` — reachable via localhost, Tailscale IP, or LAN) |
| `start-cloud-gaming.bat` | Cloud agent (screen stream + game launch on the host PC) |
| `stop.bat` | Stops processes on ports 5000 / 5173 |

Always run the site first, then the cloud agent in a **second** terminal/window.

### Default login accounts

Created automatically by `npm run seed` (runs on first Windows start).

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@nexuscore.com` | `admin123` |
| Developer | `dev@nexuscore.com` | `dev123` |

> ⚠️ These are seed/demo credentials — change or remove them before any real deployment.

### URLs

| Service | URL |
|---------|-----|
| Web app (local) | http://localhost:5173 |
| API (local) | http://localhost:5000 |
| Swagger | http://localhost:5000/swagger |

### Manual start (without the launchers)

**Network mode (recommended on Windows):**
```powershell
cd nexuscore
npm run dev:network
```

**Localhost only:**
```bash
cd nexuscore
dotnet run --project NexusCore.Api --urls http://localhost:5000   # terminal 1
cd client && npm run dev                                           # terminal 2
```

**Cloud agent:**
```powershell
cd nexuscore\agent
npm install
npm start
```

### Visual Studio

Open `nexuscore/NexusCore.Api/NexusCore.Api.sln` and press **F5**.

### Stopping the app

- **Windows:** run `stop.bat` in the project root
- **Terminal:** `Ctrl+C`

---

## Page: Cloud Gaming Setup

One-time setup to enable game streaming from a "Real" server PC.

1. Go to **Admin → Cloud → Add Machine**. Set tier to **Real**, and configure an **Agent password** (and optionally a **Player password**).
2. Click **Games** on that server row (or use the games table when editing a game) to choose which titles this server provides, and set each game's `.exe` path.
3. Click **Save** — this downloads `config.json`. Save it as `nexuscore/agent/config.json`.
4. Run **`start-cloud-gaming.bat`**. The Admin → Cloud page should then show **Agent: Connected**.

> Cloud streaming must also be enabled per-game: **Admin → Games → Edit → Cloud**.

See [[Configuration Reference](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-configuration-reference)](#page-configuration-reference) for the exact contents of `config.json`, and [[Testing Modes](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-testing-modes)](#page-testing-modes) for how `apiUrl` changes depending on your network setup.

---

## Page: Testing Modes

NexusCore can run in three topologies depending on how many physical PCs you have available. All three reuse the same launchers (`start-site-network.bat`, `start-cloud-gaming.bat`) — only **where** each component runs changes.

| Mode | PCs | Networks | Best for |
|------|-----|----------|----------|
| **One PC** | 1 | Same machine | Local development, trying the store and cloud stream locally |
| **Two PCs** | 2 | Different networks (joined via Tailscale) | Windows server + a player laptop — the most common demo setup |
| **Three PCs** | 3 | Three separate networks | Site host, gaming PC, and player are all different machines |

### 1) One PC (local)

Everything — MySQL, website, API, cloud agent, and the game — runs on a single Windows PC.

| Component | Where | How |
|-----------|-------|-----|
| MySQL | This PC | XAMPP / WAMP / MySQL on port 3306 |
| Website + API | This PC | `start-site-network.bat` |
| Cloud agent | This PC | `start-cloud-gaming.bat` (second window) |
| Browser | This PC | http://localhost:5173 |

**Steps**

1. Start MySQL.
2. Run `start-site-network.bat`.
3. Complete [[Cloud Gaming Setup](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-cloud-gaming-setup)](#page-cloud-gaming-setup), saving `config.json` to `nexuscore/agent/config.json` with:
   ```json
   "apiUrl": "http://localhost:5000/api"
   ```
4. Run `start-cloud-gaming.bat`.
5. Open http://localhost:5173, log in, go to **Cloud → Stream Now**, and pick your **Real** server.

**Notes:** No Tailscale required. `PUBLIC_API_URL` / `PUBLIC_WEB_URL` can stay empty in `.env`, and `NETWORK_MODE=1` still works since localhost is always allowed.

### 2) Two PCs, different networks (Tailscale)

- **PC A (Windows)** — the cloud server: site, API, MySQL, agent, and the game.
- **PC B (any OS, e.g. Kali)** — player only: Tailscale + a browser. No NexusCore install needed on PC B.

Both PCs must be signed into the **same Tailscale account (tailnet)**, even across different Wi-Fi networks or countries.

```
  PC A (Windows)                         PC B (any OS)
  ┌─────────────────────┐                ┌──────────────────┐
  │ MySQL               │   Tailscale    │ tailscale up      │
  │ start-site-network  │◄──────────────►│ browser only      │
  │ start-cloud-gaming  │   100.x.x.x    │                    │
  │ game + agent        │                │ open player URL   │
  └─────────────────────┘                └──────────────────┘
```

**On PC A (Windows server)**

1. Install and connect Tailscale (`tailscale up`). Note the Tailscale IP (e.g. `100.69.4.120`).
2. Edit `nexuscore/.env`:
   ```env
   NETWORK_MODE=1
   PUBLIC_API_URL=http://100.69.4.120:5000/api
   PUBLIC_WEB_URL=http://100.69.4.120:5173
   ```
   (replace with your own Tailscale IP)
3. Run `stop.bat`, then `start-site-network.bat`.
4. Allow inbound **TCP 5000** and **5173** through Windows Firewall.
5. Complete [[Cloud Gaming Setup](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-cloud-gaming-setup)](#page-cloud-gaming-setup) — since the agent runs on the same PC, use `"apiUrl": "http://localhost:5000/api"`.
6. Run `start-cloud-gaming.bat`.

**On PC B (player)**

```bash
sudo tailscale up
tailscale status    # must list the Windows machine
```

Open `http://100.69.4.120:5173` (the Tailscale IP — **not** `localhost`), log in, choose **Stream Now → Real server**, then click the game view for keyboard/mouse control.

### 3) Three PCs, three networks (split)

Site, gaming agent, and player each run on a separate machine, potentially on entirely different networks. They still need a reachable URL between them — Tailscale or a tunnel like ngrok.

| PC | Role | Runs | Network |
|----|------|------|---------|
| 1 — Host | Website + API + MySQL | `start-site-network.bat` | Any |
| 2 — Gaming | Cloud agent + games (Windows) | `start-cloud-gaming.bat` only | Any |
| 3 — Player | Browser only | Nothing from the repo | Any |

```
  PC 1 (Host)              PC 2 (Gaming PC)           PC 3 (Player)
  ┌──────────────┐         ┌─────────────────┐        ┌─────────────┐
  │ MySQL        │         │ agent + games   │        │ browser     │
  │ site + API   │◄────────│ apiUrl = PUBLIC │        │ open PUBLIC │
  │ PUBLIC_* URLs│  API    │ _API_URL        │        │ _WEB_URL    │
  └──────┬───────┘         └─────────────────┘        └──────▲──────┘
         │                                                    │
         └──────────────── PUBLIC_WEB_URL ────────────────────┘
                    (Tailscale / ngrok — all PCs must reach the host)
```

**On PC 1 (host)**

1. Connect Tailscale, or set up ngrok / Cloudflare Tunnel for a public HTTPS URL.
2. Set `nexuscore/.env`:
   ```env
   NETWORK_MODE=1
   PUBLIC_API_URL=http://100.x.x.x:5000/api
   PUBLIC_WEB_URL=http://100.x.x.x:5173
   ```
   Use your Tailscale IP or tunnel URL (e.g. `https://abc.ngrok-free.app/api`).
3. Run `start-site-network.bat`. Open firewall ports 5000 and 5173 if using a Tailscale IP.
4. Go to **Admin → Cloud** and note the **Player website** and **Agent API** URLs shown there.

**On PC 2 (gaming PC — Windows only)**

1. Clone the repo (or just copy `nexuscore/agent/`).
2. From PC 1's admin UI, **Admin → Cloud → Save** downloads `config.json`. Set:
   ```json
   "apiUrl": "http://100.x.x.x:5000/api"
   ```
   This must be PC 1's `PUBLIC_API_URL` — not `localhost`, unless the agent is running on PC 1 itself.
3. Install agent dependencies: `cd nexuscore/agent && npm install`.
4. Run `start-cloud-gaming.bat`. PC 1's admin panel should show **Agent: Connected**.

**On PC 3 (player)**

1. Join the same Tailscale tailnet as PC 1 (or use the ngrok/tunnel web URL).
2. Open the `PUBLIC_WEB_URL` from PC 1's `.env` (e.g. `http://100.x.x.x:5173`).
3. Log in → **Stream Now** → pick the **Real** server tied to PC 2's agent.

**Reachability options for 3-network setups**

| Method | PC 1 exposes | PC 2 agent `apiUrl` | PC 3 browser opens |
|--------|--------------|---------------------|---------------------|
| Tailscale (recommended) | Tailscale IP | `http://100.x.x.x:5000/api` | `http://100.x.x.x:5173` |
| ngrok / tunnel | `https://xyz.ngrok.app` | `https://xyz.ngrok.app/api` | `https://xyz.ngrok.app` |

All three machines must be able to reach **PC 1's host URL**. PC 2 doesn't need to reach PC 3 directly — the player connects to PC 1's website, which coordinates streaming via PC 2's agent.

---

## Page: Configuration Reference

### `nexuscore/.env`

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=          # MySQL password
DB_NAME=nexuscore

# Remote / Tailscale (set before running start-site-network.bat)
NETWORK_MODE=1
PUBLIC_API_URL=http://100.69.4.120:5000/api
PUBLIC_WEB_URL=http://100.69.4.120:5173
```

Leave `PUBLIC_*` values empty for same-LAN-only use — the network launcher auto-detects your IP.

### `nexuscore/client/.env`

Use `VITE_API_URL=/api` so remote browsers can reach the API through the Vite proxy. `start-site-network.bat` keeps this in sync automatically.

### `nexuscore/agent/config.json`

Downloaded from **Admin → Cloud → Save** (or the **Agent** button). See `nexuscore/agent/config.example.json` for the template. The key field is `apiUrl`, which must point at wherever the API is reachable from the agent's PC — see [[Testing Modes](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-testing-modes)](#page-testing-modes) for the correct value in each setup.

---

## Page: Architecture & Project Structure

```
NexusCore/
├── start-site-network.bat    # Website + API launcher
├── start-cloud-gaming.bat    # Cloud agent launcher (Windows)
├── stop.bat
└── nexuscore/
    ├── NexusCore.Api/        # C# ASP.NET Core API
    ├── client/               # React + Vite frontend
    ├── agent/                # Cloud agent (screen stream + input + game launch)
    ├── schema.sql
    └── seed.js
```

### Components

- **NexusCore.Api** — ASP.NET Core (.NET 10) backend. Serves the REST API and Swagger docs at `/swagger`.
- **client** — React + Vite frontend, the game library UI, admin panel, and streaming player.
- **agent** — Windows-only Node.js process that runs on the machine actually hosting the games. Handles screen capture/streaming, keyboard/mouse input passthrough, and launching game executables. Connects out to the API using the `apiUrl` set in `config.json`.
- **schema.sql / seed.js** — database schema and seed script that creates the default Admin/Developer accounts and sample data.

### How a stream request flows

1. Player logs into the website (served by the API/client) and requests **Stream Now** on a **Real** server.
2. The website/API coordinates with the agent registered for that server (matched via `serverId` in `config.json`).
3. The agent streams its screen and accepts input back through the connection it established to the API.
4. In multi-PC setups, the player never talks to the agent directly — everything is coordinated through PC 1's API, which is why the agent's `apiUrl` and the player's URL don't need to reach each other.

---

## Page: Troubleshooting

### General

| Problem | Fix |
|---------|-----|
| MySQL connection failed | Start MySQL, set `DB_PASSWORD` in `.env`, run `npm run seed` |
| Port 5000 or 5173 already in use | Run `stop.bat`, wait a few seconds, then start again |
| Empty store / no games listed | Run `npm run seed` from `nexuscore` |
| Need agent logs | Check `nexuscore/agent/logs/agent.log` |

### Remote / multi-PC

| Problem | Fix |
|---------|-----|
| Site won't load on the player PC | Check firewall on the host; confirm `start-site-network.bat` is running; use the host's **Tailscale IP**, not its LAN IP from a different network |
| `ping` / Tailscale fails | Confirm both sides are on the same Tailscale account; run `tailscale up` |
| Agent shows Offline (split setup) | `config.json`'s `apiUrl` must be PC 1's `PUBLIC_API_URL`; double check `serverId` and the agent password |
| "Cannot reach game server" | Hard refresh on the player; confirm `client/.env` has `VITE_API_URL=/api` |
| Stream fails to start | Make sure you picked a **Real** server mapped to the connected agent, not a fake Free/Pro server |

---
