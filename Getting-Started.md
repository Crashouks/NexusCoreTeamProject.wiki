<html>
<body>

<h3 dir="ltr" style="">Prerequisites</h3>

<div dir="ltr" style="">
Tool | Version | Used by
-- | -- | --
.NET SDK | 10.x | API
Node.js | 18+ (LTS) | React client + cloud agent
MySQL | 8.x | Database (XAMPP/WAMP is fine)

</div>

<h3 dir="ltr" style="">Manual start (without the launchers)</h3>

<p dir="ltr" style=""><strong>Network mode (recommended on Windows):</strong></p>

<div role="group" aria-label="powershell code" tabindex="0" style=""><div><div></div></div><div>powershell</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-powershell" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>cd nexuscore
</span><span>npm run dev:network</span></span></code></pre></div></div>

<p dir="ltr" style=""><strong>Localhost only:</strong></p>

<div role="group" aria-label="bash code" tabindex="0" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">cd</span> <span style="color: rgb(155, 233, 99);">nexuscore</span>
</span><span><span style="color: rgb(112, 184, 255);">dotnet</span> <span style="color: rgb(155, 233, 99);">run</span> <span style="color: rgb(155, 233, 99);">--project</span> <span style="color: rgb(155, 233, 99);">NexusCore.Api</span> <span style="color: rgb(155, 233, 99);">--urls</span> <span style="color: rgb(155, 233, 99);">http://localhost:5000</span>   <span style="color: rgb(129, 136, 152);"># terminal 1</span>
</span><span><span style="color: rgb(112, 184, 255);">cd</span> <span style="color: rgb(155, 233, 99);">client</span> <span style="color: rgb(211, 215, 222);">&amp;&amp;</span> <span style="color: rgb(112, 184, 255);">npm</span> <span style="color: rgb(155, 233, 99);">run</span> <span style="color: rgb(155, 233, 99);">dev</span>                                           <span style="color: rgb(129, 136, 152);"># terminal 2</span></span></span></code></pre></div></div>

<p dir="ltr" style=""><strong>Cloud agent:</strong></p>

<div role="group" aria-label="powershell code" tabindex="0" style=""><div><div></div></div><div>powershell</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-powershell" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span>cd nexuscore\agent
</span><span>npm install
</span><span>npm start</span></span></code></pre></div></div>

<h3 dir="ltr" style="">Visual Studio</h3>

<p dir="ltr" style="">Open <code>nexuscore/NexusCore.Api/NexusCore.Api.sln</code> and press <strong>F5</strong>.</p>

<h3 dir="ltr" style="">Stopping the app</h3>

<ul dir="ltr" style="">
<li><strong>Windows:</strong> run <code>stop.bat</code> in the project root</li>
<li><strong>Terminal:</strong> <code>Ctrl+C</code></li>
</ul>

<!--EndFragment-->
</body>
</html>Page: Getting Started
Prerequisites
Tool	Version	Used by
[.NET SDK](https://dotnet.microsoft.com/download)	10.x	API
[Node.js](https://nodejs.org/)	18+ (LTS)	React client + cloud agent
[MySQL](https://dev.mysql.com/downloads/)	8.x	Database (XAMPP/WAMP is fine)

MySQL must be running on port 3306 before starting the app.

Quick start (Windows)
Clone the repo:
powershell
   git clone https://github.com/Crashouks/NexusCore.git
   cd NexusCore
Start MySQL.
Double-click start-site-network.bat — this launches the website and API.
Open http://localhost:5173/ and sign in with a [default account](https://github.com/Crashouks/NexusCoreTeamProject/wiki/_new#default-login-accounts).

On first run, the launcher automatically creates .env files, installs dependencies, seeds the database, and starts both the API and the Vite client. If seeding fails, edit nexuscore\.env and set DB_PASSWORD.

For multi-PC / remote testing (e.g. streaming to another device over Tailscale), see [Testing Modes](https://github.com/Crashouks/NexusCoreTeamProject/wiki/_new#page-testing-modes).

Quick start (macOS / Linux — server only)

The cloud agent is Windows-only, but the website and API can run on macOS/Linux:

bash
git clone https://github.com/Crashouks/NexusCore.git
cd NexusCore/nexuscore

cp .env.example .env
cp client/.env.example client/.env
# Edit .env — set DB_PASSWORD if needed

npm run setup
npm run seed
npm run dev

Open http://localhost:5173/.

Launchers
File	Purpose
start-site-network.bat	Website + API (binds 0.0.0.0 — reachable via localhost, Tailscale IP, or LAN)
start-cloud-gaming.bat	Cloud agent (screen stream + game launch on the host PC)
stop.bat	Stops processes on ports 5000 / 5173

Always run the site first, then the cloud agent in a second terminal/window.

Default login accounts

Created automatically by npm run seed (runs on first Windows start).

Role	Email	Password
Admin	admin@nexuscore.com	admin123
Developer	dev@nexuscore.com	dev123

⚠️ These are seed/demo credentials — change or remove them before any real deployment.

URLs
Service	URL
Web app (local)	http://localhost:5173/
API (local)	http://localhost:5000/
Swagger	http://localhost:5000/swagger
Manual start (without the launchers)

Network mode (recommended on Windows):

powershell
cd nexuscore
npm run dev:network

Localhost only:

bash
cd nexuscore
dotnet run --project NexusCore.Api --urls http://localhost:5000   # terminal 1
cd client && npm run dev                                           # terminal 2

Cloud agent:

powershell
cd nexuscore\agent
npm install
npm start
Visual Studio

Open nexuscore/NexusCore.Api/NexusCore.Api.sln and press F5.

Stopping the app
Windows: run stop.bat in the project root
Terminal: Ctrl+C