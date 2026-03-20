# Implementation Sessions — CarkedIt Online

[Home](Home) > Implementation Sessions

---

## Execution Order

```
Session 0 (Wiki)           <- Complete
    |
    v
Session 1 (Schema)         <- Sonnet, carkedit-api
    |
    v
Session 2 (Die Phase API)  <- Sonnet, carkedit-api
    |
    v
Session 3 (Living/Bye API) <-- PARALLEL --> Session 4 (Client Die Phase)
    |                                           |
    +----------> Session 5 (Client Living/Bye) <+
                      |
                      v
                Session 6 (Content + Polish)  <- Opus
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
