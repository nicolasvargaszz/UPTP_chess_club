# UPTP Chess Club

Swiss-system tournament manager used to run the in-person tournaments of the UPTP Chess Club. Players follow pairings and standings from their phones; the organizer records results from an admin mode.

**Live:** [nicolasvargaszz.github.io/UPTP_chess_club](https://nicolasvargaszz.github.io/UPTP_chess_club/)

![UPTP Chess Club](uptp.jpg)

## What it does

- Automatic Swiss pairings, round after round.
- **Catch-up pairing** for real tournament schedules: when a round cannot finish on time, it pairs only the players with no pending game and leaves the late games open.
- Admin mode for entering results (`1-0`, `0-1`, `0.5-0.5`), editing players and importing or exporting a JSON backup.
- Mobile-first interface.

## Architecture

```mermaid
flowchart LR
    V[Players' phones] --> GP["GitHub Pages<br/>static index.html"]
    A[Organizer, admin mode] --> GP
    GP -- "no API: works offline" --> IDB[(IndexedDB)]
    GP -- "api-config.json" --> C["Caddy<br/>HTTPS via sslip.io"]
    C --> API["Node.js + Express<br/>bcrypt + JWT"]
    API --> DB[(SQLite)]
```

- **Offline first.** Without an API the app keeps the tournament in IndexedDB, so it still works in a room with bad Wi-Fi.
- **Shared state.** When `api-config.json` points to the API, every visitor reads the same SQLite database, and only the admin can write.
- **Auth.** The admin password is stored as a bcrypt hash and sessions are signed JWTs. Writes go through `PUT /api/state` behind that check; CORS only allows the Pages origin.
- **HTTPS without a domain.** GitHub Pages can only call an HTTPS API, so Caddy gets a certificate for an `sslip.io` hostname. The client also tries `nip.io` variants in case one DNS resolver fails.

API: `GET /api/health`, `GET /api/state`, `POST /api/login`, `PUT /api/state`.

## Run it locally

```bash
git clone https://github.com/nicolasvargaszz/UPTP_chess_club.git
cd UPTP_chess_club/server
npm install
cp .env.example .env   # set ADMIN_PASSWORD, JWT_SECRET (openssl rand -hex 32), CORS_ORIGIN
npm start              # http://localhost:3000/api/health
```

Then open `index.html` in a browser. With an empty `api-config.json` the app uses the browser database.

## Deploy

On a Debian or Ubuntu server with Node.js:

```bash
curl -fsSL https://raw.githubusercontent.com/nicolasvargaszz/UPTP_chess_club/main/server/deploy/setup-stable-api.sh -o setup-stable-api.sh
bash setup-stable-api.sh
```

The script installs dependencies, configures Caddy (`server/deploy/Caddyfile`), installs the API as a systemd service (`server/deploy/uptp-chess-api.service`) and keeps an existing `.env` untouched. Check it with `curl https://<your-host>/api/health`.

## For the organizer

1. Open the site and tap **Entrar admin** (top right), then type the admin password.
2. Go to **Partidas**, pick the result of each pending game and tap **Guardar**.
3. With **Auto emparejar** on, the next Swiss round is generated as soon as the current one is complete.
4. If a round runs late, use **Generar adelanto** to pair only the free players.

## Tech

HTML, Tailwind, vanilla JavaScript, IndexedDB, Node.js, Express, SQLite, bcrypt, JWT, Caddy, systemd, DigitalOcean.
