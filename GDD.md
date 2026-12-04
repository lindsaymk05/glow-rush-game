# GLOW RUSH — Game Design Document

## Concept
Glow Rush is a one-screen, short arcade game set in an original nighttime garden. The player guides a small glowing garden spirit, collects 15 glowseeds, and avoids bugs that chase the player. A round lasts no more than 60 seconds.

## Audience and platform
Casual players; laptop and phone browsers. A single HTML file runs locally and can be hosted with GitHub Pages.

## Core loop
Move around the garden → collect a glowseed → avoid chasing bugs → repeat until 15 seeds are collected (win), all 3 hearts are lost (lose), or the 60-second timer ends (round ends; reaching 15 seeds still wins).

## Controls
- Desktop: Arrow keys or WASD.
- Touch/click: press and drag in the playfield to guide the character.
- Start, restart, and credits use on-screen buttons. Restart does not reload the page.

## Win / lose
- Win: collect 15 glowseeds before time expires.
- Lose: lose all 3 hearts or let the 60-second timer expire before collecting 15.

## Three tuning numbers
1. Round duration: 60 seconds.
2. Starting lives: 3 hearts.
3. Target: 15 glowseeds.
Additional difficulty ramp: bug speed increases by 13% every 12 seconds; bug spawn interval shortens as score rises.

## MVP
One screen, player movement, collectible seeds, chasing bugs, collision/lives, timer, score, win/lose screen, no-reload restart, keyboard and touch controls, credits screen.

## Stretch (not in MVP)
Sound effects, high-score persistence, additional garden layouts, cosmetic character choices, power-ups, difficulty settings, and a pause menu.

## Art and sound
Original CSS/canvas visuals: deep violet night garden, mint glowing player, gold star-shaped seeds, pink bugs, soft particle bursts and glow effects. No external assets, copyrighted characters, logos, or music. Audio is omitted in MVP.

## Success criteria
A new player can understand the goal within 10 seconds, finish a round in at most one minute, collect seeds, see clear collision feedback, reach a win or lose screen, and restart without reloading.
