<html>
<body>

---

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