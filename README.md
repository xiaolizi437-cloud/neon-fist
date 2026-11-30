# NEON FIST v2 — Volt vs Ember

[![make.fun · best-two-player-fighting-game-20261129-1200](https://make.fun/badge/best-two-player-fighting-game-20261129-1200.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![rank](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/xiaolizi437-cloud/neon-fist/rank.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![reward](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/xiaolizi437-cloud/neon-fist/reward.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)

An original two-player fighting game for make.fun's "Make the best two-player
fighting game" bounty ([bounty page](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200)). One screen, one keyboard, two neon street fighters.

## How to play

Open `game/index.html` in desktop Chrome (or run `node serve.ts` and open
http://localhost:8080). No network, no build step, no files besides this one
page — all sound is synthesized with Web Audio.

- **P1 (VOLT, blue):** WASD to move and jump, **F** punch, **G** kick,
  **H** special — Volt Rush, a lightning dash that hits three times.
- **P2 (EMBER, red):** Arrow keys to move and jump, **K** punch, **L** kick,
  **P** special — a fireball.
- Hold **back** to block (blocking takes only 12% damage). **Enter** starts,
  **Esc** pauses, **M** mutes.

Best of 3 rounds, 90 seconds per round. Landing hits builds meter; a full
meter unlocks the special. Hits freeze the action for a beat, shake the
screen, burst sparks, and pop damage numbers. A KO plays out in slow motion
under a giant K.O.

## What's in v2

- A neon night-city arena: parallax building layers with lit windows and
  neon signs, a glowing moon, wet-asphalt ground with fighter reflections,
  falling rain and drifting embers.
- Vector-drawn fighters with distinct poses for idle, walk, jump, attack,
  block, hit and KO, plus weapon glow, a block shield arc, and a Volt Rush
  lightning aura.
- Heavier game feel: hit-stop, screen shake, spark bursts, delayed
  health-bar drain with a white damage ghost, big combo counters, slow-mo KO.
- HUD with gradient health bars, low-health flash, meter bars with MAX glow,
  round pips, timer, and animated ROUND / FIGHT! / K.O. announcements.
- Synthesized sounds for punches, kicks, blocks, specials, fireballs and KO,
  plus a low bass pulse under the fight.

## Screenshots

`?shot=start` title screen, `?shot=play` mid-fight, `?shot=special` Volt
Rush, `?shot=live` a live exchange. `?demo=1` runs an AI vs AI attract mode.

## License

MIT — see LICENSE.
