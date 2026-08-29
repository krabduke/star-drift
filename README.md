# Star Drift

A tiny, pretty, no-build browser arcade game — one HTML file, zero dependencies.

Pilot a glowing little ship through a deep-space field, weaving through drifting
asteroids to grab sparkling stars. The longer you survive, the faster the field
falls — and every 22 seconds the wave counter ticks up, bringing denser traffic
and new meteor formations. Three lives. Each hit shakes the screen. Your best
score is remembered locally.

![Star Drift gameplay](docs/screenshot.png)

## How to play

| | |
|---|---|
| **Steer** | Mouse or touch (the ship follows), or `WASD` / arrow keys |
| **Start / restart** | Click a button, or press `Space` / `Enter` |
| **Restart mid-run** | `R` |
| **Score** | Each star is worth `25 + 5 × (wave − 1)` |

### Waves

- **Wave 1** — drifting spread rocks. Learn the water.
- **Wave 2+** — falling **walls** with gaps to thread, angled **streams** of
  fast debris, slow dense **clusters** you can bait around.
- **Wave 3+** — huge lazy **rollers**.
- **Wave 5+** — walls and streams get weightier; **wave 6+** walls park a small
  rock in the gap.

Asteroid speed scales with both survival time and wave number (capped), so it
stays *hard to master* without becoming unplayable.

## Run it

Just open `index.html` in a browser — that's the whole build step.

```sh
# or serve it
npx serve .
```

Add `?autostart` to the URL to jump straight into a run (used for automated
smoke-testing).

## Tech notes

- Single `index.html`, vanilla JS + Canvas 2D. No frameworks, no assets —
  every sprite (ship, rocks, stars, glows) is generated procedurally at runtime.
- Pre-rendered rock sprites and radial glow sprites + additive blending keep it
  at 60fps with dozens of particles on screen.
- Twinkling 3-layer parallax starfield, seamlessly tiling nebula, screen shake,
  flickering engine trail, respawn shield, particle bursts, floating score text.
- Best score persists via `localStorage` (`stardrift.best`).

## License

MIT — see [LICENSE](LICENSE).
