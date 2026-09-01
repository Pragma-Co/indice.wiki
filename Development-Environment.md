<html>
<body>
<!--StartFragment--><h1 dir="ltr"></h1>

<p dir="ltr">This document describes how to set up the Índice development environment on your machine. The backend runs entirely in Docker (no need to install Python or a database locally); the frontend runs directly with Node.js.</p>

<h2 dir="ltr">Requirements</h2>

<h3 dir="ltr">Backend</h3>

<ul dir="ltr">
<li>Docker Engine 24.0+ with Compose plugin v2.20+ (Linux), or Docker Desktop 4.30+ (Windows/macOS)</li>
<li>Git</li>
<li>Minimum hardware: 2 CPU cores (4 recommended), 4 GB RAM (8 GB recommended on Windows, since WSL2 shares memory with the host), ~5 GB of free disk space</li>
</ul>

<blockquote>
<p dir="ltr">Windows: it is recommended to use the WSL2 backend with Docker Desktop.</p>

</blockquote>

<h3 dir="ltr">Frontend</h3>

<ul dir="ltr">
<li>Node.js 20.19+ (any Node 20 LTS or newer; Node 22 LTS recommended)</li>
<li>npm 10+ (bundled with Node.js)</li>
<li>Git</li>
<li>Backend running (see section above)</li>
<li>Minimum hardware: any dual-core machine, 2 GB RAM, ~300 MB of free disk space</li>
</ul>

<p dir="ltr">Check your versions:</p>

<div role="group" aria-label="Código" tabindex="0"><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">docker --version
docker compose version
node --version
npm --version</code></pre></div></div>

<h2 dir="ltr">Stack</h2>

<div dir="ltr">
Technology | Version | Role
-- | -- | --
Python | 3.12 | Language (inside the container)
Django | 5.2 LTS | Web framework / API
PostgreSQL | 17 | Relational database
MongoDB | 8.2 | Non-relational (document) database
Docker Compose | v2 | Service orchestration
Vue | 3.5 | UI framework
Vite | 7.3 | Dev server, build tool and API proxy

</div>

<p dir="ltr">There is no Dev Container or database seed command in this project — data is versioned and applied through Django migrations.</p><!--EndFragment-->
</body>
</html>