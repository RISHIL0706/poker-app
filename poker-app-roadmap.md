# Building a Multiplayer Poker App (up to 12 players) — Full Learning Roadmap

You know some JS/HTML/CSS, you've never shipped a full project, and you want to *understand every layer* rather than rush to a demo. This roadmap is built around that. It's slower than a tutorial-copy-paste build, but you'll actually understand why every piece exists.

---

## 1. The Tech Stack — and why each piece was picked for you

| Layer | Choice | Why this one, for you specifically |
|---|---|---|
| Mobile app | **React Native (with Expo)** | Leverages the JS/HTML/CSS you already know. Expo removes native Android/iOS build pain while you're learning. One codebase → both platforms later. |
| Backend server | **Node.js + Express** | Same language (JS) on both ends — you only have to context-switch once, not twice, while learning. |
| Real-time sync | **Socket.IO (WebSockets)** | Poker is turn-based and live — players must see bets/folds instantly. This is the piece most tutorials skip explaining; it's the heart of "multiplayer." |
| Database | **PostgreSQL** | Structured data (users, chip balances, hand history) with real relationships — good for learning proper schema design and SQL, a skill that transfers everywhere. |
| In-memory game state | **Redis** (added later, not day 1) | Active table state (whose turn, pot size, cards dealt) needs to be fast and ephemeral — different job than PostgreSQL. You'll feel *why* you need it once your Postgres queries get slow under live play. |
| Auth | **JWT (JSON Web Tokens)** | Industry-standard, and simple enough to implement by hand once so you understand what "login" actually does under the hood. |
| Hosting | **Railway or Render** (backend), **Expo EAS** (mobile builds) | Free/cheap tiers, minimal DevOps overhead so you focus on the app, not server administration — for now. |

You will build the **poker engine itself from scratch** (deck, shuffling, hand evaluation, betting rounds) — no library. This is where most of the actual "software engineering" learning happens.

---

## 2. The Architecture (mental model before you write code)

```
[Mobile App - React Native]
        |  (WebSocket + REST API)
        v
[Backend Server - Node.js/Express + Socket.IO]
        |
        +--> [PostgreSQL]  (users, accounts, hand history — persistent)
        +--> [Redis]        (live table state — fast, temporary)
        +--> [Poker Engine] (pure game logic — no networking, no DB)
```

Key idea you should internalize early: **the poker engine has zero knowledge of the network, the database, or React Native.** It's pure logic — "given this game state and this action, what's the new state?" Everything else (server, sockets, UI, DB) is just plumbing that moves data in and out of that engine. Keeping this separation is the single biggest thing that separates a working app from a fragile mess.

---

## 3. Phase-by-Phase Build Plan

### Phase 0 — Environment & Tooling (before any poker code)
**Learn:** Git/GitHub properly (branches, commits, .gitignore), Node.js + npm, terminal basics, VS Code setup.
**Output:** An empty Git repo with a `README.md`, Node installed, and a "hello world" script running via `node index.js`. This is the scaffolding every future step sits on.

### Phase 1 — The Poker Engine (pure JS, no UI, no server)
**Learn:** Core JS (arrays, objects, classes, enums-as-objects), state machines, unit testing (Jest).
**Build, in order:**
1. `Deck` class — 52 cards, shuffle, deal. **Output:** you can log a shuffled deck to console and deal 2 cards to N players.
2. `HandEvaluator` — given 7 cards (2 hole + 5 community), determine the best 5-card hand and its rank (pair, flush, straight, etc). **Output:** a function that takes cards, returns a comparable hand strength — this is the trickiest logic in the whole project, and worth taking slow.
3. `BettingRound` state machine — tracks whose turn it is, current bet, pot, valid actions (fold/check/call/raise/all-in), and moves to the next street (pre-flop → flop → turn → river) when the round closes.
4. `GameTable` class — orchestrates a full hand: post blinds → deal → betting rounds → showdown → award pot → rotate dealer button.
**Output of Phase 1:** you can run a full poker hand for up to 12 simulated players entirely in the terminal (console.log output), with no networking or UI at all. This is your proof the *logic* is correct before anything else touches it.

### Phase 2 — Backend Server & API skeleton
**Learn:** Express routing, REST basics, environment variables, request/response cycle.
**Build:** An Express server with routes like `POST /tables` (create a table), `GET /tables/:id` (fetch state). Wire your Phase-1 `GameTable` class into it — one table lives in server memory for now.
**Output:** You can use Postman/curl to create a table and see JSON game state come back. Still no real-time, still no UI — just confirming the engine works behind an HTTP interface.

### Phase 3 — Real-Time Multiplayer (Socket.IO)
**Learn:** WebSockets vs HTTP (why polling doesn't work well for this), Socket.IO rooms/namespaces, broadcasting events.
**Build:** Convert table actions (join, bet, fold) into socket events. Each table = a Socket.IO "room." When one player acts, the server updates `GameTable` state and broadcasts the new state to everyone in that room.
**Output:** Using two browser tabs with a simple test client (plain HTML + JS, no React Native yet), you can join the same table from two tabs and see actions from one reflected instantly in the other. This is the moment "multiplayer" becomes real and testable.

### Phase 4 — Database: Users & Persistence
**Learn:** SQL fundamentals, schema design, an ORM (Prisma is a good fit for Node), password hashing (bcrypt), JWT auth flow.
**Build:** Tables for `users`, `hands_played`, `chip_transactions`. Signup/login endpoints. Auth middleware that protects socket connections (only logged-in users can join a table).
**Output:** You can register, log in, get a JWT, and use it to join a poker table — with your chip balance actually persisted between sessions instead of resetting.

### Phase 5 — Mobile App (React Native + Expo)
**Learn:** React Native components, navigation (React Navigation), state management (start with `useState`/Context, no Redux yet), consuming a socket connection from RN.
**Build:** Screens: Login → Lobby (list/create tables) → Table (seats arranged around a virtual "table," cards, pot, action buttons). Connect it to your Phase 3 socket server.
**Output:** A real installable app (via Expo Go on your phone) where you can log in and see a live poker table UI, even if it's ugly. This is your first true end-to-end slice.

### Phase 6 — Scaling the Table to 12 Players
**Learn:** Seat management, disconnect/reconnect handling, turn timers, side pots (the hard part of multi-way all-ins).
**Build:** Proper seat assignment for up to 12 players, a countdown timer per turn (auto-fold on timeout), reconnect logic (a dropped player shouldn't break the table), and correct side-pot math when multiple players go all-in for different amounts.
**Output:** A table that survives real conditions — someone closes the app mid-hand, two people go all-in with different stack sizes, and the game still resolves correctly. This phase is where "toy project" becomes "real software."

### Phase 7 — Redis for Live State (once you feel Postgres strain)
**Learn:** Why in-memory state and disk-persisted state are different jobs; Redis pub/sub for scaling beyond one server instance.
**Build:** Move active table state out of plain server memory into Redis, so the server can restart (or run multiple instances) without losing live games.
**Output:** You understand — from direct experience, not just reading — why production systems split "hot" state from "durable" state.

### Phase 8 — Testing, Deployment, Polish
**Build:** Jest tests for the poker engine's edge cases (split pots, all-ins, exact straights/flushes), deploy the backend (Railway/Render), build the app via Expo EAS, write a proper README.
**Output:** A shareable app link/APK and a repo a future employer or teammate could actually read and understand.

### Stretch (only after 0–8 are solid)
In-app chat, spectator mode, tournament/blind-increase structure, hand history review, animations, sound.

---

## 4. How to actually use me through this

Don't try to consume this whole roadmap in one sitting. The way this works best:
- Come back **phase by phase**. Tell me which phase you're on and I'll walk you through the concepts, review your code, and explain *why*, not just *what*.
- When something breaks, paste the actual error and code — we debug it together rather than me guessing.
- I'll flag when you're about to skip a concept that'll bite you later (e.g., trying to add the UI before the engine is solid).

A realistic pace, going deep: Phase 1 alone (the poker engine) will likely take you longer than you expect if you're new to this — and that's fine, it's the part with the most transferable learning.
