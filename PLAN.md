# 4D Dino Run — Reconstructed Plan

This plan is reconstructed from the current `dino.html`. It describes the work implied by the implementation; it is not claimed to be the original development plan.

## Product goal

Build a small, responsive, single-player endless runner in which a dinosaur survives by jumping, changing between two lanes, and shifting between the Present and Echo phases. Reward risk-taking in Echo with collectible crystals while limiting time spent there with an energy meter.

## Implementation plan and status

### 1. Create the playable shell — Implemented

- Deliver the game as one standalone HTML file with inline CSS and JavaScript.
- Provide a responsive game panel, canvas playfield, status display, title/game-over/pause dialogs, keyboard instructions, and touch-friendly buttons.
- Draw the game with the Canvas 2D API; do not require external assets or libraries.

### 2. Implement the run lifecycle and HUD — Implemented

- Support title, playing, paused, and game-over states.
- Start, resume, restart, and return to the title screen.
- Display score, collected crystals, Echo energy, current phase, and the saved best score.
- Store the best score in browser local storage when available.

### 3. Add core runner mechanics — Implemented

- Animate the dinosaur running and jumping in either of two lanes.
- Spawn cacti that can be cleared by jumping and rifts that require changing lanes, alternating hazards between far and near lanes.
- Spawn flying pterosaurs from the start of the run, alternating lanes; colliding while jumping ends the run.
- End the run on a collision with an obstacle in the player’s lane and active phase.
- Increase run speed and obstacle pressure as score increases.

### 4. Add the dimension mechanic and collectibles — Implemented

- Toggle between Present and Echo, with a cooldown and a draining Echo energy meter.
- Regenerate energy while in Present; force a return to Present when Echo energy runs out.
- Spawn Echo crystals that can be collected only in Echo, in the same lane.
- Award bonus score and restore some energy for each crystal.
- Allow obstacles to belong to one phase or both phases.
- Show both-phase hazards with both phase colors.

### 5. Finish presentation and input support — Implemented

- Render distinct phase palettes, two perspective lanes, scenery, obstacles, crystals, and the dinosaur directly on canvas.
- Support keyboard controls and on-screen buttons.
- Resize the canvas with its container and account for high-density displays.
- Include semantic labels, an accessible energy meter, visible focus styles, and reduced-motion CSS handling.

## Acceptance criteria reflected in the current HTML

- The game can be opened as a local HTML file without installing packages or building assets.
- A run can be started, paused, resumed, restarted, and ended.
- Jumping avoids cacti; switching lanes avoids same-lane rifts.
- Ordinary obstacles alternate between far and near lanes.
- Pterosaurs alternate between lanes at a jump-reachable height; jumping into one ends the run.
- Phase-matched hazards collide; hazards from the other phase are non-colliding.
- Echo drains energy, Present restores it, and Echo crystals grant score and energy.
- The displayed best score survives a page reload when local storage is enabled.
- The game remains playable at narrow viewport sizes and when local storage is unavailable.

## Possible follow-up work (not implemented requirements)

- Add automated gameplay tests and browser compatibility checks.
- Add sound, settings, or additional content only if desired; the current HTML does not define these features.
