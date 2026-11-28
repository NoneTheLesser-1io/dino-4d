# 4D Dino Run — Reconstructed Specification

This specification is derived from the behavior and content of `dino.html`. It records the current implementation rather than assumptions about features that may have existed before.

## Overview

4D Dino Run is a single-player, endless browser runner. The player controls a dinosaur in one of two lanes and alternates between the Present and Echo phases. The goal is to survive as long as possible, collect Echo crystals for bonus score, and beat the locally saved best score.

## Platform and runtime

- Entry point: `dino.html`.
- Implementation: standalone HTML, inline CSS, vanilla JavaScript, and Canvas 2D.
- External packages, assets, build steps, and server-side components: none.
- Best-score storage key: `fourDDinoBest` in `localStorage`; the game continues if browser storage is disabled.
- Canvas pixel ratio is capped at 2; rendering dimensions follow the canvas element.

## Game states

| State | Behavior |
| --- | --- |
| Title (`title`) | Displays instructions and a Start running button. |
| Playing (`playing`) | Advances the simulation, score, hazards, collectibles, and energy. |
| Paused (`paused`) | Stops gameplay updates and shows Resume and Restart actions. |
| Game over (`over`) | Shows the collision reason and final score, with Run again and Back to title actions. |

Starting or restarting a run resets score, crystals, energy, speed, timers, obstacles, collectibles, lane, phase, jump state, and phase cooldown. The best score is retained. A new best is saved at the end of a run.

## Controls

| Action | Keyboard | On-screen button |
| --- | --- | --- |
| Jump / start from title or game over | Space or Up Arrow | Jump |
| Switch between lanes | Left or Right Arrow | Lane |
| Switch phase | A | Phase |
| Pause or resume | Escape | — |
| Start or resume | Enter | — |

Lane switching is immediate and alternates between the far and near lane. Jumping is ignored while already airborne or when gameplay is not active. Phase switching is ignored outside a run, during cooldown, and when entering Echo with less than 18 energy.

## Rules and scoring

### Score and difficulty

- Survival score increases by 12 points per second.
- Collecting an Echo crystal adds 100 points.
- Run speed starts at 350 pixels per second and increases with score (`350 + score × 1.45`), capped at 650.
- Obstacle spawn delay is based on `max(0.82, 1.45 - score / 1800)`, multiplied by a random factor from 0.82 to 1.24.
- Score is shown as a whole number padded to at least five digits.

### Lanes and jumping

- There are two lanes: far (lane 0) and near (lane 1).
- The far lane is drawn smaller and higher to suggest depth.
- The dinosaur can jump in either lane. Jump velocity starts at 650 pixels per second and gravity is 1750 pixels per second squared.
- Cacti use vertical and horizontal overlap for collision, so a sufficiently high jump clears them.
- Rift obstacles collide on horizontal overlap regardless of jump height; the player must change lanes or have the rift be inactive in the current phase.
- Pterosaurs spawn throughout the run, beginning after 2.5 seconds and then every 5.5–7.5 seconds, alternating between lanes. They fly across the sky at a height intersected by the dinosaur’s jump in either lane; the far-lane collision band is widened to account for its smaller scale. A pterosaur collides with the dinosaur only when they overlap horizontally and vertically, so staying grounded while one passes is safe. Pterosaurs are unaffected by phase.

### Phases and energy

- Present is phase 0; Echo is phase 1.
- Phase changes have a 0.35-second cooldown.
- Echo drains 22 energy per second. At zero, the player is returned to Present and phase switching is disabled for 1.1 seconds.
- Present restores 15 energy per second, up to 100.
- Echo energy is displayed as a percentage and the meter changes to a low-energy color at 25% or below.
- Obstacles are assigned Present, Echo, or both phases. Both-phase obstacles are always active; other obstacles collide only when their phase matches the player’s.
- Inactive obstacles remain visible at reduced opacity.

### Obstacles

- Each spawn is a cactus (72% probability) or rift (28%).
- Obstacles alternate between the far and near lanes, starting in the far lane for each run.
- An obstacle has an 18% chance to affect both phases; otherwise it is assigned to one phase. Both-phase cacti and rifts use both phase colors to distinguish them from single-phase hazards.
- A collision ends the run and reports whether a cactus or phase rift caused it.
- A pterosaur collision ends the run with a midair-collision message.

### Crystals

- Crystals spawn in a random lane, initially after 2.8 seconds and then every 3.5–6 seconds.
- They can be collected only while in Echo and in their lane.
- Collection adds one crystal to the counter, awards 100 score, and restores 8 energy up to the 100-point maximum.
- Crystals are drawn dimly in Present and brightly in Echo.

## Visual and layout behavior

- Dark framed game panel with a canvas playfield, phase indicator, live HUD, and control hints.
- Present uses warm orange/green colors; Echo uses purple/blue/cyan colors.
- The playfield includes animated clouds, sun, distant terrain, two running lanes, cacti, rifts, crystals, and a hand-drawn dinosaur.
- The game panel and playfield adapt to viewport width; mobile layout stacks the footer controls and wraps the HUD.
- The canvas is resized with `ResizeObserver` where supported and with the window resize event.

## Accessibility

- Main game, field, canvas, controls, and energy meter have accessible labels.
- Score and status values are in a live region; energy exposes meter values.
- Dialogs use dialog semantics and label the title; action buttons receive focus when a dialog opens.
- Keyboard focus indicators are styled. CSS includes a reduced-motion preference rule.

## Running the game

No installation or build is required. The simplest option is to open `dino.html` directly in a modern browser; this standalone game should run without a server.

An optional local server can be useful for testing in a web-server context or avoiding browser-specific restrictions on local files. If using Python, create and activate a virtual environment first:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m http.server 8000
```

Then open `http://localhost:8000/dino.html`. Stop the server with Ctrl+C; run `deactivate` to exit the virtual environment.
