# sunstone-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/sina22331/sunstone-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/sina22331/sunstone-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Sunstone — The Solstice Maze.**

A warm terracotta-and-gold temple labyrinth game. You are **Inti**, a little
sun-priest in a gold sun-mask and red cloak, crossing four courts of a sun
temple at solstice noon.

**4 courts · 27 sun shards · 6 glyph blessings · 5 guardian kinds ·
rotating sun-gates · endless Eclipse mode · daily seed**

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts` and visit
http://127.0.0.1:8139/game/index.html). No network, no build step.

- **Move** — WASD / arrow keys, or click a tile and Inti pathfinds along the
  dotted turquoise route.
- **Sun shards** — gather every shard in a court to wake its great sun gate
  (the EXIT disc), then step onto it.
- **Sun switches** — tread a numbered gold disc to rotate its numbered stone
  gates open or shut.
- **Brass keys** — carry one into a locked gate to open it.
- **Guardian statues** — Condor, Jaguar, Serpent, Owl and Scorpion patrol the
  courts. A touch shoves you back, steals 8 seconds and fills the eclipse
  meter. If the eclipse fills, the court restarts and you keep your glyphs —
  there is no game over, only another dawn.
- **Glyph blessings** — between courts, choose 1 of 3: Swift Sandals,
  Sun Sight, Stone Skin, Shard Magnet, Brass Key Charm, Second Dawn.
- **Stone tablet map** — press `M`; ink spreads where you have walked.
  `P` pauses, `H` shows help.
- **Eclipse mode** — after Court IV, endless darker courts.
- **Seeds** — a daily seed by default; add `?seed=anything` for a fixed maze.

## Screenshots

`screenshots/` holds four real renders staged with `?shot=` modes
(`cover`, `map`, `glyphs`, `ledger`; see `shots.json`).

## Tech

One self-contained `game/index.html`: canvas rendering, seeded procedural
mazes, procedural WebAudio sound (starts on first click, toggle in the HUD),
zero network requests, no external assets. `main.ts` packages `game/` and
`screenshots/` with the vendored make.fun dossier builder.

MIT licensed — see `LICENSE`.
