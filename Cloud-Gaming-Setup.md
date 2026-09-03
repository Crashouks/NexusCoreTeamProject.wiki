<html>
<body>

One-time setup to enable game streaming from a "Real" server PC.

1. Go to **Admin → Cloud → Add Machine**. Set tier to **Real**, and configure an **Agent password** (and optionally a **Player password**).
2. Click **Games** on that server row (or use the games table when editing a game) to choose which titles this server provides, and set each game's `.exe` path.
3. Click **Save** — this downloads `config.json`. Save it as `nexuscore/agent/config.json`.
4. Run **`start-cloud-gaming.bat`**. The Admin → Cloud page should then show **Agent: Connected**.

> Cloud streaming must also be enabled per-game: **Admin → Games → Edit → Cloud**.

See [[Configuration Reference](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-configuration-reference)](#page-configuration-reference) for the exact contents of `config.json`, and [[Testing Modes](https://claude.ai/chat/fd1405e5-f1bf-478e-a223-97dcdc532f7b#page-testing-modes)](#page-testing-modes) for how `apiUrl` changes depending on your network setup.

---
