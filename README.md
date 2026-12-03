# Sundown Sprint — Harbor Loop

An original top-down circuit racer built for make.fun's
"Make the best racing game" bounty. No assets and no network: every shape,
sound and name in the game is produced by its own code in a single HTML file.

## The game

Race **3 laps** of the Harbor Loop — a palm-lined coastal circuit with a
chequered start/finish straight, red-and-white kerbs, grandstands and a
harbour on the final corner — against **three rival cars**. Quarter-track
gates keep every lap honest, grass and gravel slow you down, and the finish
line ends the race with your position, total time and best lap.

HUD: lap counter (LAP n / 3), race time, best lap, live speed in km/h,
race position (n / 4) and a throttle bar.

## Controls

| Input | Action |
| --- | --- |
| ↑ / W | Accelerate |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| Mouse hold + move | Hold to accelerate, mouse steers |
| R | Restart race |
| P | Pause |
| Enter / button | Start |

## Run it

Open `game/index.html` in a desktop browser (Chrome) — it plays fully
offline from that one file.

```sh
node main.ts   # publishes game/ + screenshots/ into ./out (or $MAKEFUN_OUTPUT_DIR)
```

Screenshot scenes used for `screenshots/` are built into the game:
`game/index.html?demo=start|race|finish`. A headless self-test that drives
a full 3-lap race through the real physics lives at `game/index.html?test=1`.

## Layout

- `main.ts` — entry program (Node 22+); deterministic, no network
- `vendor/makefun-game.ts` — output-publishing helper (see its header note)
- `game/index.html` — the whole game: track, cars, physics, HUD, sounds
- `screenshots/` — 1-start.jpg, 2-play.jpg, 3-end.jpg, rendered from the game itself
- `LICENSE` — MIT
