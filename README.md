# Neon Striker — 5-a-Side Soccer

[![make.fun bounty](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/bushipoppy-droid/neon-striker-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/bushipoppy-droid/neon-striker-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Entry for the [make.fun "Make the best soccer game" bounty](https://make.fun/bounty/best-soccer-game-20261207-1600).

A fast, polished 5-a-side arcade soccer game in **one self-contained HTML file**.
No installs, no downloads, no accounts, no internet needed — all graphics are drawn
with Canvas and all sound is synthesised with WebAudio at runtime.

You are the **blue** team, attacking the goal on the **right**. Beat the red CPU
before the clock runs out. Level at full time? A 30-second **golden goal** decides it.

![Live gameplay](screenshots/01-cover-gameplay.jpg)
![Gameplay](screenshots/02-gameplay.jpg)

## How to run

- **Simplest:** open `game/index.html` in any modern desktop browser
  (Chrome, Edge, Firefox, Safari) — double-click it or drag it into the browser
  window. It runs fully offline from the file.
- Optional local server (not required): `npx serve game` or
  `python3 -m http.server --directory game`, then open the printed address.
- Works with keyboard + mouse on desktop, and with touch controls on phones/tablets.

## How to play

1. Pick a **difficulty** (Rookie / Pro / Legend) and **match length** (1, 2 or 3 minutes).
2. Press **Kick Off**. You control the blue player with the glowing gold ring.
3. Dribble, pass and shoot your way to the right-hand goal. Your teammates make
   supporting runs on their own — feed them, then get on the end of the return ball.
4. When defending, switch to the nearest player and time your tackle. A mistimed
   slide tackle leaves you on the turf while play goes on.
5. Throw-ins, corners and goal kicks restart play quickly. There are no offsides —
   pure arcade flow. Goalkeepers dive, parry, catch and rush loose balls, so
   placement beats raw power: overcharged shots spray wide.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | `W A S D` or arrow keys | Left virtual stick |
| Sprint | Hold `Shift` (uses stamina) | Push the stick to its edge |
| Shoot | Hold `Space` to charge, release to strike | Hold / release **SHOOT** |
| Aim a shot | Hold `W`/`S`, or point with the mouse | Stick direction |
| Pass | `X` (aim with movement keys or mouse) | **PASS** |
| Through pass | `Z` — plays a teammate into space | **THRU** |
| Tackle (defending) | `X` | **PASS** |
| Slide tackle (defending) | `Space` — longer reach, slower recovery | **SHOOT** |
| Switch player | `C` or `Tab` | **SWITCH** |
| Keeper distribution | `X` while your keeper holds the ball | **PASS** |
| Pause / resume | `P` or `Esc` (or the ❚❚ button) | ❚❚ button |
| Restart match | `R` (or the ↻ button) | ↻ button |
| Sound on/off | `M` (or the speaker button) | Speaker button |
| Start / play again | `Enter` | Tap the button |

## Features

- **Real match flow:** kick-offs, goals with confetti celebrations, throw-ins,
  corners, goal kicks, match clock, golden goal, full-time stats screen
  (goals, shots, on target, saves, passes, possession).
- **Team AI:** opponents press, contain, mark, dribble, pass under pressure and
  shoot for the corners; your teammates make support runs and hunt loose balls.
  Three difficulties change AI speed, reactions, tackling, shot accuracy and
  goalkeeping.
- **Goalkeepers** who track the ball, dive at shots, parry or catch, rush loose
  balls in the box and distribute to the most open teammate.
- **Ball physics:** dribbling touches (sprinting knocks the ball further ahead —
  faster, but easier to steal), weighted passes with lead, charged shots with
  spray when overhit, post deflections, blocks and interceptions.
- **Presentation:** floodlit stadium with an animated crowd, striped pitch with
  full markings, kit numbers, run cycles, shadows, ball trail, grass particles,
  screen shake, live commentary ticker, stamina and shot-power meters, and a
  menu attract mode (AI vs AI behind the menu).
- **Synthesised audio:** kicks, tackles, post clang, whistles, goal roar — no
  audio files. Mutable with `M`.
- **Fully self-contained:** a single `game/index.html` (~60 KB), zero external
  requests, works offline from `file://`, responsive layout, HiDPI-aware canvas.

## Tips

- Aim for the corners: hold `W` or `S` as you release `Space`.
- A through pass (`Z`) to your forward beats a dribble into traffic.
- Sprint in open space, ease off near defenders to keep the ball close.
- On Legend, pass early — the press arrives fast.

## Screenshots

More captures are in the [`screenshots/`](screenshots/) folder: live gameplay,
a goal celebration, and the menu screen.

## License

MIT — see [LICENSE](LICENSE).
