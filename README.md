<div align="center">
  <img src="./assets/logo.jpg" width="112" alt="AetherBot" />

  <h1>AetherBot</h1>
  <p>A modular, multi-purpose Discord bot built with <a href="https://discord.js.org/">discord.js</a> and <strong>ziplayer</strong>.</p>

  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/Node.js-24.x-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 24.x" />
  <img src="https://img.shields.io/badge/discord.js-v14-5865F2?style=flat-square&logo=discord&logoColor=white" alt="discord.js v14" />
</div>

---

## Features

- **Music & Web Audio Streaming** — Interactive player controls, queue management, search, multi-bot voice channel support, and an
  authenticated per-user browser Opus streaming API (`POST /api/stream/play`, `GET /api/stream/state` via SSE,
  `POST /api/stream/control`, and `/ws/stream`).
- **Voice Commands & AI Assistant** — Hands-free voice controls (English & Vietnamese) and an integrated Google Gemini AI
  assistant (`@google/generative-ai`).
- **Lyrics** — Real-time synced and plain lyrics powered by [Lrclib](https://lrclib.net).
- **Moderation & Server Automation** — Ban, kick, timeout, purge, auto-responder, giveaways, ticket system, custom animated
  welcome/goodbye cards, join-to-create voice channels, YouTube notifications, and per-guild custom slash commands.
- **Games, Economy & Localization** — Built-in mini-games (2048, blackjack, coinflip, slots, snake, battle, tic-tac-toe, wheel,
  hunting/lootboxes), leveling/XP, and multi-language support (`en`, `vi`, `ja`).
- **Built-in Web Server & Local Config UI** — Integrated Hono HTTP & WebSocket server with a localhost-only setup interface for
  managing `.env` and `config.js`.

---

## Quick Start

### Prerequisites

- **Node.js 24.x** and **npm**
- A [Discord Application](https://discord.com/developers/applications) with **Presence**, **Server Members**, and **Message
  Content** Privileged Gateway Intents enabled
- _(Optional)_ MongoDB URI (falls back automatically to SQLite or in-memory storage) and a Google Gemini API key

### 1. Install Dependencies

```bash
npm install --force
```

### 2. Configure the Bot

Launch the standalone localhost configuration editor:

```bash
node . --config
```

Open `http://localhost:2003/config` (or your configured `SERVER_PORT`), enter your Discord `TOKEN` in the **Environment (.env)**
section, verify the login, and adjust `config.js` as needed. Alternatively, copy `.env.example` → `.env` and `config.js.example` →
`config.js` manually.

### 3. Run

```bash
npm run dev     # Development mode (hot-reload)
npm run start   # Production mode
```

---

## Scripts

| Command                   | Description                                  |
| ------------------------- | -------------------------------------------- |
| `npm run dev`             | Start in development mode with hot-reload    |
| `npm run start`           | Start in production mode                     |
| `npm run deploy`          | Deploy slash and context commands to Discord |
| `npm test`                | Run the `node:test` test suite               |
| `npm run check`           | Check formatting with Prettier               |
| `npm run format`          | Format codebase with Prettier                |
| `npm run prisma:generate` | Regenerate Prisma clients (MongoDB & SQLite) |

---

## Architecture

AetherBot is file-driven — drop a module into the appropriate directory and the loader registers it automatically:

| Directory     | Purpose                                                           |
| ------------- | ----------------------------------------------------------------- |
| `commands/`   | Slash, context-menu, and prefix commands grouped by category      |
| `events/`     | Discord client, Node process, console, and music player listeners |
| `functions/`  | Button, modal, select-menu, AI, and player interaction handlers   |
| `extensions/` | Priority-ordered startup modules and Hono HTTP/WebSocket routes   |
| `startup/`    | Boot sequence, module loader, logger, and Prisma DB abstraction   |
| `lang/`       | Localization dictionaries (`en.js`, `vi.js`, `ja.js`)             |

---

## Contributing & License

Contributions are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md) for development guidelines and workflow checks.

Licensed under the **MIT License** — see [LICENSE](./LICENSE) for details.
