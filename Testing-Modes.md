<html>
<body>
<!--StartFragment--><html><head></head><body><p>NexusCore can run in three topologies depending on how many physical PCs you have available. All three reuse the same launchers (<code>start-site-network.bat</code>, <code>start-cloud-gaming.bat</code>) — only <strong>where</strong> each component runs changes.</p>

Mode | PCs | Networks | Best for
-- | -- | -- | --
One PC | 1 | Same machine | Local development, trying the store and cloud stream locally
Two PCs | 2 | Different networks (joined via Tailscale) | Windows server + a player laptop — the most common demo setup
Three PCs | 3 | Three separate networks | Site host, gaming PC, and player are all different machines


<p>All three machines must be able to reach <strong>PC 1's host URL</strong>. PC 2 doesn't need to reach PC 3 directly — the player connects to PC 1's website, which coordinates streaming via PC 2's agent.</p>
<p>See <a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a> for remote/multi-PC issues.</p></body></html><!--EndFragment-->
</body>
</html>NexusCore can run in three topologies depending on how many physical PCs you have available. All three reuse the same launchers (`start-site-network.bat`, `start-cloud-gaming.bat`) — only **where** each component runs changes.

| Mode | PCs | Networks | Best for |
|------|-----|----------|----------|
| **One PC** | 1 | Same machine | Local development, trying the store and cloud stream locally |
| **Two PCs** | 2 | Different networks (joined via Tailscale) | Windows server + a player laptop — the most common demo setup |
| **Three PCs** | 3 | Three separate networks | Site host, gaming PC, and player are all different machines |

## 1) One PC (local)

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
3. Complete [[Cloud Gaming Setup](https://claude.ai/chat/Cloud-Gaming-Setup)](Cloud-Gaming-Setup), saving `config.json` to `nexuscore/agent/config.json` with:
   ```json
   "apiUrl": "http://localhost:5000/api"
   ```
4. Run `start-cloud-gaming.bat`.
5. Open http://localhost:5173, log in, go to **Cloud → Stream Now**, and pick your **Real** server.

**Notes:** No Tailscale required. `PUBLIC_API_URL` / `PUBLIC_WEB_URL` can stay empty in `.env`, and `NETWORK_MODE=1` still works since localhost is always allowed.

## 2) Two PCs, different networks (Tailscale)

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
5. Complete [[Cloud Gaming Setup](https://claude.ai/chat/Cloud-Gaming-Setup)](Cloud-Gaming-Setup) — since the agent runs on the same PC, use `"apiUrl": "http://localhost:5000/api"`.
6. Run `start-cloud-gaming.bat`.

**On PC B (player)**

```bash
sudo tailscale up
tailscale status    # must list the Windows machine
```

Open `http://100.69.4.120:5173` (the Tailscale IP — **not** `localhost`), log in, choose **Stream Now → Real server**, then click the game view for keyboard/mouse control.

## 3) Three PCs, three networks (split)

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

See [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) for remote/multi-PC issues.