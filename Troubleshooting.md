<html>
<body>

---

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
