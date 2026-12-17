<div align="center">

<img src="docs/hero.gif" alt="Selecting a bishop on screen, the physical board moving it, then the capture animation" width="720" />

# Wizard Chess

A chessboard that moves its own pieces when you play on screen.

[**Live demo**](https://515-wizard-chess.vercel.app/) · [**Case study**](https://junction.work/wizard-chess)

</div>

---

## About

Wizard Chess is a physical chessboard driven by a web app. You pick a piece and a square on screen, confirm the move, and a magnet on a CoreXY gantry under the board slides the real piece into place.

Built by a team of three for TECHIN 515 at the University of Washington Global Innovation Exchange (GIX), April–June 2026. This repository is the web companion. The demo site runs in Local Play, so it works without a board.

## Features

- **Local Play:** play in the browser against a friend or Stockfish. Nothing is sent to a server.
- **Online rooms:** create a room, share the 4-letter code or invite link, and play from two devices. The server checks every move.
- **Physical board:** link an ESP32 board to a room. Confirmed moves are replayed on the board.
- **Confirm before anything moves:** pick a piece, then a square, then Confirm. A wrong click never sends a real piece across the board.
- **Move status:** after Confirm, the screen shows *Sending* and then *Robot moving*. The next turn starts once the board reports that it finished the move.
- **Capture animations:** each piece has its own attack animation that plays before a capture.

## How it works

1. The browser sends the move to the WebSocket broker (`server.mjs`).
2. The broker validates it with chess.js, enforces turns, and tells both players it was accepted.
3. If a board is linked, the broker forwards the move to the ESP32 and waits for the board's `done` message (9 s timeout) before the next turn begins. Without a board, the turn advances right away.

The board connects on `/device` and stays unclaimed until a player presses **Link Board**, so a public deploy never drives a board by accident.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · chess.js · Stockfish 18 (Web Worker) · `ws` WebSocket broker · ESP32 firmware (separate)

## Run locally

```bash
npm install
npm run dev   # UI + WebSocket broker on http://localhost:3000
```

Open `/game` and choose **Local Play**, or **Create Room** to play online.

## Deploy

Vercel can't host WebSockets, so the broker runs as a separate service.

| Service | Setting |
|---|---|
| **Render** (broker) | Build `npm install` · Start `BROKER_ONLY=true node server.mjs` |
| **Vercel** (UI) | Env `NEXT_PUBLIC_WS_URL=wss://<your-app>.onrender.com/ws` (Production) |
| **ESP32** | Connect to `wss://<your-app>.onrender.com/device` |

Don't set `NEXT_PUBLIC_DISABLE_BOARD_SYNC`; it turns the socket off entirely. Render's free tier sleeps after 15 minutes, so the first connection can take about 30 seconds.

To run everything on one host instead (Railway, Render), use `npm start`. The UI and broker share `$PORT`, and no env vars are needed.

## Team

| | Role |
|---|---|
| **Su Hyun Jung** ([@junction-su](https://github.com/junction-su)) | Interaction design, web app, Hall sensor PCB |
| **Keochonodom (Dom) Taing** ([@Dom-Taing](https://github.com/Dom-Taing)) | ESP32 firmware, motors, back-end |
| **Youngpyung Lee** | Physical board and enclosure |

Team repository: [Dom-Taing/Wizard_chess](https://github.com/Dom-Taing/Wizard_chess)
