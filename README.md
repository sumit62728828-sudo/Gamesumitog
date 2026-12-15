# WARZONE INDIA

Mobile-first 3D online multiplayer battle royale (Three.js + Socket.IO + Node/Express + SQLite).
Original low-poly assets only, generated in code. No Free Fire / PUBG assets.

## Build status

| Phase | Content | Status |
|---|---|---|
| 1 | Project setup, register/login, 3D lobby, friends, party, matchmaking queue | **Done (this delivery)** |
| 2 | 3D world, player character controller, camera, mobile controls | next |
| 3 | Airplane, jump, freefall, parachute | planned |
| 4 | Real multiplayer rooms + sync (matchmaker already forms matches) | planned |
| 5-8 | Weapons/combat, loot crates, safe zone, night/snow, deploy tuning | planned |

### What works in Phase 1
- Account registration / login, scrypt-hashed passwords, unique 8-digit Player ID, avatar choice,
  "remember me" sessions (stored as SHA-256 hashes), logout, login lockout, rate limiting.
- SQLite persistence (accounts, inventory, friends, sessions) via Node's built-in `node:sqlite`.
- 3D lobby: animated soldier (procedural, IK arms holding the weapon, idle/look/weapon-check animation),
  drag-to-rotate, Day / Night / Snow stage, Low/Medium/High quality.
- Level + XP, gold, diamonds, weapon collection + shop (server-priced), skins + wardrobe preview, settings.
- Friends (by username or Player ID), party invites (up to 4), leader controls mode/environment.
- Real Socket.IO matchmaking for Solo/Duo/Squad x Day/Night/Snow: live waiting count, timer, duplicate-entry
  prevention, disconnect handling. Target 50; empty slots are filled with configurable bots that are
  **never counted as real players**. The match room itself (airplane + battlefield) arrives in Phases 3-4.

## Run locally

Requires **Node.js >= 22.13** (uses the built-in `node:sqlite`).

```bash
npm install
npm start            # http://localhost:3000
npm test             # server-logic tests (no network needed)
```

Open `http://localhost:3000` on desktop, or on your phone via your PC's LAN IP (same Wi-Fi).
Open two browsers/accounts to test friends, party and matchmaking together.

### Test checklist (Phase 1)
1. Create account -> lobby appears with your username, Lv.1, 1,500 gold, 100 diamonds.
2. Reload page -> you stay logged in. Settings -> Log out -> back at login.
3. Skins: preview, buy `Desert Storm` (800 gold), equip; soldier changes. Weapons: buy `SM9 Cheetah`, equip.
4. Switch Day / Night / Snow -> environment blends smoothly.
5. Two accounts: add friend by username -> accept -> invite to team -> party bar shows both.
6. Press START -> queue overlay with timer and player count; after the wait time a "Match found" card appears.
   Cancel works. Logging into the same account elsewhere replaces the old session.

## Environment variables

| Name | Default | Meaning |
|---|---|---|
| `PORT` | 3000 | HTTP port (Render sets it) |
| `NODE_ENV` | development | `production` enables caching |
| `DATA_DIR` | `./data` | Folder for `warzone.db`. Mount a persistent disk here on Render |
| `CLIENT_ORIGIN` | empty | CORS origin, only if the client is hosted on another domain |
| `MATCH_TARGET_PLAYERS` | 50 | Match size |
| `MIN_REAL_PLAYERS` | 1 | Real players needed before a match may start |
| `MATCH_MAX_WAIT_SEC` | 25 | Max wait before starting with bots |
| `BOTS_ENABLED` | true | Fill empty slots with bots (false = real players only, min 2) |
| `SESSION_DAYS_REMEMBER` | 30 | "Remember me" session length |
| `SESSION_HOURS_SHORT` | 12 | Session length without "remember me" |

## Deploy to Render

1. Push this folder to a GitHub repo.
2. Render -> New -> Blueprint (uses `render.yaml`) or New Web Service: build `npm install --omit=dev`,
   start `npm start`, health check `/healthz`, Node 22.
3. Add a **persistent disk** mounted at `/var/data` and set `DATA_DIR=/var/data`.
   Without a disk the free tier wipes the SQLite file on every deploy/restart (accounts are lost).
4. Socket.IO works as-is: WebSocket with long-polling fallback, `trust proxy` is set for Render's proxy.
   Keep a **single instance** (game rooms live in memory).

## Layout

```
client/   index.html, css/, js/ (main, auth, lobby, lobbyScene, character, weaponModels, panels, ...)
server/   server.js, authentication.js, database.js, matchmaking.js, party.js, friends.js, inventory.js, ...
shared/   config.js, weapons.js, events.js  (used by both client and server)
tests/    phase1.test.js
```
Three.js is served from `node_modules` at `/vendor/three`, so no CDN is needed.
