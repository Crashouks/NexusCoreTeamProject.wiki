<html>
<body>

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
