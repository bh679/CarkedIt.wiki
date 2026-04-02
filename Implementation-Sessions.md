# Implementation Sessions — CarkedIt Online

[Home](Home) > Implementation Sessions

---

## Execution Order

```
Session 0 (Wiki)           ✓ Complete
    |
    v
Session 1 (Schema)         ✓ Complete — carkedit-api
    |
    v
Session 2 (Die Phase API)  ✓ Complete — carkedit-api
    |
    v
Session 3 (Living/Bye API) <-- PARALLEL --> Session 4 (Client Die Phase)
    ✓ Complete                               ✓ Complete
    |                                           |
    +----------> Session 5 (Client Living/Bye) <+
                      ✓ Complete
                      |
                      v
                Session 6 (Content + Polish)  <- Opus (pending)

--- Online Multiplayer Track ---

Session 7 (Online Lobby)       ✓ Complete — carkedit-online
    |
    v
Session 8 (Online Die Phase)   ✓ Complete — carkedit-online + carkedit-api
    |
    v
Session 9 (Online LIVE/BYE)    ✓ Complete — carkedit-online (PR #10)
    |
    v
Session 10 (Online Eulogy)     <- Pending
```

---

## Session Details

### Session 0: Wiki Game Design Doc
- **Model:** Opus
- **Repo:** carkedit-client (wiki)
- **Status:** Complete

### Session 1: Schema + Data Foundation
- **Model:** Sonnet
- **Repo:** carkedit-api
- **Scope:** Update Card/Player/GameState schemas, create card data file, deck utilities, stub handlers
- **Files:** `src/schema/Card.ts`, `src/schema/Player.ts`, `src/schema/GameState.ts`, `src/data/cards.ts`, `src/utils/deck.ts`, `src/rooms/GameRoom.ts`
- **Verify:** Server starts (`npm run dev`), `curl /health` returns ok

### Session 2: Die Phase Server Logic
- **Model:** Sonnet
- **Repo:** carkedit-api
- **Scope:** startGame(), reveal_die, end_die_turn, living_setup transition
- **Files:** `src/rooms/GameRoom.ts`, `src/phases/DiePhase.ts`
- **Verify:** Server starts, manual Colyseus client test of Die flow

### Session 3: Living/Bye Phase Server Logic
- **Model:** Sonnet
- **Repo:** carkedit-api
- **Can run PARALLEL** with Session 4
- **Scope:** submit_card, reveal_submission, end_convince_turn, select_winner, bye phase, game_over
- **Files:** `src/rooms/GameRoom.ts`, `src/phases/LivingPhase.ts`, `src/phases/ByePhase.ts`
- **Verify:** Full server-side game flow test with Colyseus clients

### Session 4: Client UI — Cards + Die Phase
- **Model:** Sonnet
- **Repo:** carkedit-client
- **Can run PARALLEL** with Session 3
- **Scope:** Text-based card rendering, Die phase UI, phase routing, scoreboard
- **Files:** `js/cards.js`, `js/game.js`, `js/main.js`, `js/die-phase.js`, `index.html`, `css/style.css`
- **Verify:** Screenshots of Die phase UI with placeholder cards

### Session 5: Client UI — Living/Bye/GameOver
- **Model:** Sonnet
- **Repo:** carkedit-client
- **Scope:** Submission/convincing/selection UI, game-over screen, phase transition animations
- **Files:** `js/living-phase.js`, `js/scoreboard.js`, `js/game.js`, `index.html`, `css/style.css`
- **Verify:** Full end-to-end Playwright walkthrough

### Session 6: Card Content + Polish
- **Model:** Opus
- **Repos:** carkedit-api + carkedit-client
- **Scope:** 50 Die cards, 100 Living cards, 100 Bye cards, CSS polish, edge cases, final wiki update
- **Files:** `src/data/cards.ts`, `css/style.css`, wiki pages
- **Verify:** Full game playtest with real card content

---

## Online Multiplayer Track

These sessions add real-time online multiplayer to the existing shared-device game.

### Session 7: Online Lobby + Room Management
- **Model:** Sonnet/Opus
- **Repo:** carkedit-online + carkedit-api
- **Status:** Complete
- **Scope:** Colyseus room create/join, lobby UI with room codes, ready toggles, player sync
- **PRs:** carkedit-online #1–#8 (lobby polish), carkedit-api #1–#7

### Session 8: Online Die Phase (Phase 1)
- **Model:** Sonnet/Opus
- **Repo:** carkedit-online + carkedit-api
- **Status:** Complete
- **Scope:** Online die card reveal/end-turn flow, autoStartOnReady setting, ESM migration
- **PRs:** carkedit-api #8 (online phase1), #9 (ESM migration)
- **Files:** `js/network/client.js` (state sync), `js/screens/phase1.js` (online branch)

### Session 9: Online LIVE/BYE Phase (Phase 2 & 3)
- **Model:** Opus
- **Repo:** carkedit-online
- **Status:** Complete
- **PR:** [carkedit-online #10](https://github.com/bh679/carkedit-online/pull/10)
- **Scope:** Simultaneous card submission, convince/reveal flow, Living Dead selection, Bye phase transition
- **Key design:** Players submit cards simultaneously (not turn-based). Living Dead sees round prompt in `hand--living-dead-container` without Start Round button. Server already supported this — no API changes needed.
- **Files changed:**
  - `js/state.js` — 11 new online phase tracking fields
  - `js/network/client.js` — `syncLivingPhaseState()`, `serverCardToLocal()`, phase/convince/submitted-card listeners
  - `js/screens/phase2-3.js` — `renderOnline()` with submit/convince/select sub-renderers
  - `js/managers/game-manager.js` — online action guards, server message routing
  - `css/screens/phase.css` — `.online-progress` submission counter style

### Session 10: Online Eulogy (Phase 4)
- **Status:** Pending
- **Scope:** Wildcard reveal, eulogist selection, eulogy delivery, final scoring
