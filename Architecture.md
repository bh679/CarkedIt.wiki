# Architecture — CarkedIt Online

[Home](Home) > Architecture

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Client** | Vanilla JavaScript, HTML5, CSS3 |
| **Server** | Node.js, TypeScript, Colyseus 0.17 |
| **Real-time** | Colyseus WebSocket (automatic state sync) |
| **Database** | In-memory (Colyseus room state) |
| **Hosting** | carkedit.com |

---

## Repository Structure

```
CarkedIt/              # Orchestrator (Playwright E2E tests, port management)
carkedit-client/       # Frontend (vanilla JS, Colyseus SDK via CDN)
carkedit-api/          # Backend (Colyseus game server, TypeScript)
```

---

## Game State Schema

For the full field-level schema reference (GameState, Player, Card), see the
[Game State Schema](https://github.com/bh679/carkedit-api/wiki/Game-State-Schema)
page in the API wiki.

---

## Phase State Machine

```
lobby
  | (all players ready, min 2)
  v
die_phase
  | (all players revealed + ended turn)
  v
living_setup
  | (cards dealt)
  v
living_submit <-----------------------+
  | (all non-Living-Dead submit)      |
  v                                    |
living_convince                        |
  | (all players revealed)            |
  v                                    |
living_select                          |
  |--- next Living Dead --------------+
  | (all players done)
  v
bye_setup
  | (cards dealt)
  v
bye_submit <---------------------------+
  | (all non-Living-Dead submit)       |
  v                                     |
bye_convince                            |
  | (all players revealed)             |
  v                                     |
bye_select                              |
  |--- next Living Dead ---------------+
  | (all players done)
  v
game_over
```

---

## Client-Server Messages

| Message | Direction | Phase | Payload |
|---------|-----------|-------|---------|
| `ready` | Client -> Server | lobby | _(none)_ |
| `set_name` | Client -> Server | lobby | `{ name: string }` |
| `reveal_die` | Client -> Server | die_phase | _(none)_ |
| `end_die_turn` | Client -> Server | die_phase | _(none)_ |
| `submit_card` | Client -> Server | living/bye_submit | `{ cardIndex: number }` |
| `reveal_submission` | Client -> Server | living/bye_convince | _(none)_ |
| `end_convince_turn` | Client -> Server | living/bye_convince | _(none)_ |
| `select_winner` | Client -> Server | living/bye_select | `{ cardIndex: number }` |

For the full API reference (REST + WebSocket), see the
[API Endpoints](https://github.com/bh679/carkedit-api/wiki/API-Endpoints)
page in the API wiki.

---

## Port Configuration

| Service | Default Port |
|---------|------|
| Client (http-server) | 4500 |
| API (Colyseus) | 4501 |
| Feature branches | 4502+ |

---

## Client Configuration

The client determines its API server URL via a `config.json` file. In local development
(same origin), no config is needed. In production, config.json points to the Colyseus
proxy.

See [Client Configuration](https://github.com/bh679/carkedit-client/wiki/Client-Configuration)
in the client wiki for full setup details.
