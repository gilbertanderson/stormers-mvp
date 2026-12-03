# Stormers — The Two Ships

A playable slice of **Stormers**, a game in development. Two crews, two hulls, one boarding
channel: lay a plan for your raiders, then press Space and watch it either work or fall apart.

**Play it:** [3D build](https://gilbertanderson.com/stormers-mvp/) · [2D build](https://gilbertanderson.com/stormers-mvp/two-ships-2d/), in your browser with no download.

![The Two Ships: two hulls joined by a boarding channel, with raiders and their planned routes](docs/screenshot.jpg)

This is a browser build of the *The Two Ships* mission from the Unity prototype
(*Stormers: Hull Raiders*). It is not a port of the engine — it is the same map, the same
spawns and the same class numbers, re-implemented in plain JavaScript on three.js so the
mission can be played without a download.

There are two playable builds of *The Two Ships*, side by side:

| Build | What it is | Play |
| --- | --- | --- |
| three.js build (this repo's root) | The full 44 × 22 deck of both hulls, fog of war and chest runs — the slice described below. | **https://gilbertanderson.github.io/stormers-mvp/** |
| Canvas 2D build (`two-ships-2d/`) | A smaller 28 × 17 deck built to try the messier half of the mission: pry, axe, powder keg and smoke, breaches instead of planks only, and both crews raiding. Plain Canvas 2D, no three.js, no dependencies. | **https://gilbertanderson.github.io/stormers-mvp/two-ships-2d/** |

## Play it locally

No build step, no dependencies to install — but it uses ES modules, so it has to be served
over HTTP rather than opened from disk.

```sh
python -m http.server 8123
# or
npx serve .
```

Then open <http://127.0.0.1:8123/>.

The rules test runs headless, with no browser:

```sh
node test/sim.mjs
```

## How it plays

You are the **Pirates**, boarding the **Vikings** across three planks. You win by carrying the
Viking chest back to your own, or by leaving none of them standing.

The game runs in two phases:

- **Planning** — nothing moves. Click a raider, then click deck to lay a path. Each click adds a
  waypoint; paths are routed around bulkheads, so you are choosing a route, not drawing one.
- **Running** — press Space. Raiders walk their plans. You can pause back into planning at any
  time, keep what is left of the route, and change your mind.

Combat is automatic and simultaneous on both sides. Whoever is spotted first reacts first: your
raiders and theirs both engage anything in reach with a clear line, or anything inside their
view cone — so walking a crew down the open deck presents everyone to everyone at once. A
front-facing target is partly blocked; spearmen block more.

Chests start guarded, facing the hatches behind them, so a chest cannot simply be walked off.
Whoever carries one is a beacon: it is visible through the fog, and it can be taken off them.

Stars are for lives, not for speed: no raider lost is three stars, one lost is two, anything
else is one.

### Controls

Every action has an on-screen button as well as a key, so the slice plays with a mouse, a
keyboard, or touch alone.

| Mouse | Touch | Key | Action |
| --- | --- | --- | --- |
| Click a raider, then deck | Tap a raider, then deck | | Select, then plot a waypoint |
| Click a crew name | Tap a crew name | `N` | Select / cycle raiders |
| Right-click or **Step back** | **Step back** | `Backspace` | Step the current plan back |
| **Hold** | **Hold** | `H` | Hold at the last waypoint instead of pushing on |
| **Run** or the phase banner | **Run** or the phase banner | `Space` | Run the plan / pause back to planning |
| **Reveal** | **Reveal** | `F` | Reveal the whole deck |
| **Restart** | **Restart** | `R` | Restart the mission |
| Middle-drag | One-finger drag | `WASD` | Pan |
| Wheel | Pinch | | Zoom |
| | | `Esc` | Clear the current plan |

`Tab` moves between the on-screen controls like any page. Game messages (who is down, who
has the chest) show under the objective and are read out by screen readers.

## What is and is not in the slice

Implemented:

- The full 44 × 22 deck plan of both hulls, ported cell for cell, with bulkheads, hatches,
  three boarding planks and the water between them.
- Five raider classes with the prototype's real numbers — speed, reaction time, reach, attack
  interval, accuracy falloff by range, frontal block, view cone, and the pistoleer's noise.
- Path planning around walls, per-waypoint holds, both crews moving and fighting at once.
- Fog of war from each raider's view cone, broken by bulkheads.
- Chests: guarded, carryable, visible through the fog while carried, and a win condition.
- Win / loss with star scoring, and restart.

Not implemented, and deliberately so — these exist in the Unity prototype and not here:

- Go-codes and called shots.
- Charges and the breach action (blowing a hull open rather than using a plank).
- The Viking crew defends. It does not raid: it does not plan, does not push across a plank,
  and does not go for your chest.
- Anything persistent: no saves, no progression, no unlocks.

### One warning

A straight march down the open deck is a losing plan. The mission is built around bulkheads,
hatches and timing; if you line your crew up in the open you will get a musket volley and an
axeman for your trouble. Split across the planks.

## Where the numbers come from

Everything mechanical here is transcribed from the Unity project, not invented for the web
build:

| Here | Source of truth |
| --- | --- |
| `src/map.js` — deck plan | `Assets/HullRaiders/Scripts/HullRaidersLevels.cs`, `TheTwoShips()` |
| `src/map.js` — classes, roster, spawns | `Assets/HullRaiders/Scripts/HullRaidersClasses.cs` |
| `src/game.js` — rules | `stormers-core`'s `Unit`, `UnitPlan`, `Pathfinder`, `Chest`, `Commander` and `Mission` |

If the mission changes in Unity, `src/map.js` has to change with it — the deck plan is written as
ASCII rows in the same shape as the C# level data for exactly that reason.

## The code

| File | What it does |
| --- | --- |
| `src/map.js` | Deck plan, palette, class table, spawns, map parsing (walkability, sight, surfaces) |
| `src/game.js` | Rules: BFS routing, planning, running, vision, combat, chests, scoring |
| `src/view.js` | three.js scene, camera and input geometry — instanced deck, planks, fog, paths, noise, tracers |
| `src/main.js` | DOM HUD and controls, keyboard, mouse and touch input, and the frame loop; exposes `window.stormers` for poking at a live game |
| `test/sim.mjs` | Headless rules test that drives `game.js` with no renderer |

`vendor/three/` holds three.js r171 (module build). Nothing else is vendored and there is no
package manager involved.

## Licence

three.js is MIT licensed — see `vendor/three/LICENSE`. The game code and the mission data are
© the Stormers project.
