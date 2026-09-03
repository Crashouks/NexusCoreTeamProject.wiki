<html>
<body>

---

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
