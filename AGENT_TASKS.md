# AGENT_TASKS.md — Glow Rush

Each task is ordered, independently testable, and has a playable acceptance check.

## Task 1 — Running game shell
**Goal:** Create a blank game screen and a running animation loop.
**Steps:** Create `index.html`; add responsive page layout, canvas, and `requestAnimationFrame` loop.
**Acceptance checks:** Open the file in a browser; the canvas appears; animation loop runs without console errors; layout fits laptop and phone widths.

## Task 2 — Player and controls
**Goal:** Add a visible player that moves.
**Steps:** Draw the player; implement Arrow/WASD movement; clamp player to the playfield.
**Acceptance checks:** Each direction works; diagonal movement is not faster; player cannot leave the playfield.

## Task 3 — Touch movement
**Goal:** Make the game playable on touchscreens.
**Steps:** Convert pointer coordinates to canvas coordinates; support press/drag; prevent page scrolling over the canvas.
**Acceptance checks:** On a phone or touch emulator, dragging moves the player; the page does not scroll during play.

## Task 4 — Collectible glowseeds
**Goal:** Add collectible star-shaped glowseeds and score.
**Steps:** Spawn one seed; detect overlap; remove collected seed; increment score; spawn another.
**Acceptance checks:** Touching a seed increases score exactly once and a new seed appears.

## Task 5 — Chasing bugs
**Goal:** Add hazards that pursue the player.
**Steps:** Spawn bugs at edges; move them toward player; cap bug count.
**Acceptance checks:** Bugs visibly chase the player and remain inside the canvas.

## Task 6 — Lives and collision feedback
**Goal:** Make collisions meaningful and readable.
**Steps:** Start with three hearts; detect bug collision; subtract one heart; add temporary invulnerability and visual feedback.
**Acceptance checks:** A collision removes one heart, not several in the same instant; player visibly flashes; zero hearts ends the round.

## Task 7 — Timer and difficulty ramp
**Goal:** Keep each round under one minute and increase pressure.
**Steps:** Add 60-second timer; increase bug speed over time; shorten spawn interval modestly as score rises.
**Acceptance checks:** Timer counts down; bug pressure increases; timer reaching zero ends the round.

## Task 8 — Win and game-over states
**Goal:** Add clear outcomes.
**Steps:** Win at 15 seeds; lose at zero hearts or timer expiry before target; display score and outcome.
**Acceptance checks:** Both win and lose can be reached and each shows the correct message.

## Task 9 — Restart without reload
**Goal:** Let players immediately play again.
**Steps:** Reset all round state; wire restart button to reset and start.
**Acceptance checks:** Restart begins a fresh round with 0 score, 3 hearts, and 60 seconds; browser page does not reload.

## Task 10 — Credits and visual polish
**Goal:** Add credits and clear feedback.
**Steps:** Add credits screen with exact required phrase; add glow, particle feedback, readable HUD, responsive sizing and visible focus states.
**Acceptance checks:** Credits display “Made with AI: ChatGPT” and describe what the student made; controls and HUD remain readable on mobile.

## Task 11 — Final smoke test
**Goal:** Verify the full loop.
**Steps:** Test desktop keyboard, touch drag, win, lose, restart, and credits.
**Acceptance checks:** All screens work; no game-breaking errors; game is playable locally before deployment.
