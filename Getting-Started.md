<html>
<body>
<!--StartFragment--><html><head></head><body><h3>Prerequisites</h3>

Tool | Version | Used by
-- | -- | --
.NET SDK | 10.x | API
Node.js | 18+ (LTS) | React client + cloud agent
MySQL | 8.x | Database (XAMPP/WAMP is fine)


<h3>Manual start (without the launchers)</h3>
<p><strong>Network mode (recommended on Windows):</strong></p>
<pre><code class="language-powershell">cd nexuscore
npm run dev:network
</code></pre>
<p><strong>Localhost only:</strong></p>
<pre><code class="language-bash">cd nexuscore
dotnet run --project NexusCore.Api --urls http://localhost:5000   # terminal 1
cd client &amp;&amp; npm run dev                                           # terminal 2
</code></pre>
<p><strong>Cloud agent:</strong></p>
<pre><code class="language-powershell">cd nexuscore\agent
npm install
npm start
</code></pre>
<h3>Visual Studio</h3>
<p>Open <code>nexuscore/NexusCore.Api/NexusCore.Api.sln</code> and press <strong>F5</strong>.</p>
<h3>Stopping the app</h3>
<ul>
<li><strong>Windows:</strong> run <code>stop.bat</code> in the project root</li>
<li><strong>Terminal:</strong> <code>Ctrl+C</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html>### Prerequisites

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

For multi-PC / remote testing (e.g. streaming to another device over Tailscale), see [[Testing Modes](https://claude.ai/chat/Testing-Modes)](Testing-Modes).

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