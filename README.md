# NEON FIST — Volt vs Ember

[![make.fun · best-two-player-fighting-game-20261129-1200](https://make.fun/badge/best-two-player-fighting-game-20261129-1200.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![rank](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/xiaolizi437-cloud/neon-fist/rank.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![reward](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/xiaolizi437-cloud/neon-fist/reward.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)

An original two-player fighting game, built for make.fun's
**"Make the best two-player fighting game"** bounty: https://make.fun/bounty/best-two-player-fighting-game-20261129-1200

Two fighters share one screen on a neon rooftop at dusk:
**VOLT**, a lightning-fast striker, against **EMBER**, a heavy flame
brawler. Best of 3 rounds, 90 seconds a round, first to 2 rounds wins.

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

No build step, no network requests, no libraries — just open
`game/index.html` in a desktop browser.

## Controls

| | Move | Jump | Block | Punch | Kick | Special |
|---|---|---|---|---|---|---|
| **P1 — VOLT** | A / D | W | S | F | G | H — Volt Rush |
| **P2 — EMBER** | ← / → | ↑ | ↓ | K | L | P — Fireball |

- **Enter** — start / rematch · **Esc** — pause · **M** — mute
- Specials cost 50 meter. Meter builds when you land hits, take hits,
  or block. Blocking only chips 12% damage.
- VOLT is faster with a dashing multi-hit rush; EMBER hits harder and
  throws a fireball.

## Files

- `game/index.html` — the whole game, one file (Canvas + Web Audio)
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to
  `/output` and writes `/output/dossier.json` (run with
  `MAKEFUN_OUTPUT_DIR=out node main.ts`)
- `vendor/makefun-game.ts` — make.fun's library, copied unchanged
- `screenshots/` — real renders of the game (`?shot=start|play|end`)
- `serve.ts` — tiny static server for local play

## License

MIT — see `LICENSE`.
