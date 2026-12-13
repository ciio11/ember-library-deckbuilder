# Ember Library · 烬火图书馆

[![make.fun](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ciio11/ember-library-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ciio11/ember-library-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

Entry for the make.fun bounty [Make the best roguelike deckbuilder game](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600) ($100, 50 places).

A complete, original roguelike deckbuilder that plays offline in a desktop browser from its own files. The library is burning after midnight and its pages refuse to vanish: choose your route floor by floor, fight the guards with a deck you build as you climb, and face the Ember Curator on floor 12.

## How to play

Open `game/index.html` in a desktop browser (or the identical `index.html` at the repo root). No network, no build step, no dependencies.

- **Route choice** — every floor offers two nodes: battle, elite, shop, rest or event. Floor 6 is an elite, floor 11 a rest, floor 12 the boss.
- **Card combat** — 3 energy and 5 cards a turn; the enemy's intent (attack value, block, buff, poison, weaken) is shown before you play, so every turn is a decision between striking and shielding.
- **Statuses** — block, strength, thorns, poison, vulnerable (+50% damage taken) and weak (-25% damage dealt), all tracked on screen.
- **Deckbuilding** — win a battle and draft 1 of 3 cards (or skip for gold); elites drop relics; shops sell cards and relics, remove cards and heal; rests heal or upgrade a card.
- **Content** — 27 original cards (all upgradeable), 9 enemies including 2 elites and the boss, 10 relics, 4 branching events, seeded runs, keyboard play (1-9 to play a card, Space/Enter to end turn, Esc closes panels).

## Layout

- `game/index.html` — the whole game (HTML + CSS + JS, single file, zero external resources)
- `main.ts` — Node 22 entry program: copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's library, copied unchanged
- `screenshots/` — real renders of the game (battle, route choice, draft, title)
- `shots.json` — the screenshot queries (`?shot=battle|choice|draft` with a fixed seed)

## Self-test

The game logic was tested headlessly before submission: 96 logic checks (card data, seeded determinism, combat flow, drafting, progression) and 300 simulated full runs with a greedy bot (13.3% wins, average floor 8.9, every run terminating cleanly), plus render checks for every screen.
