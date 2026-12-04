# Test Report: Physics Playground

**Date:** 4 December 2026
**Environment:** Google Chrome (headless, driven by Playwright 1.63) on Linux, viewports 1440×900, 1280×760, 900×1000 (tablet portrait) and 760×1000. Pages were opened straight from disk over `file://`, the same way a user double-clicks them.

## Important limitation of this test run

The build machine has **no internet access**, so Matter.js could not be loaded from the CDN. As a result:

- Games **03, 04, 07, 08, 10** and the **dashboard** were tested fully. They don't depend on anything external.
- Games **01, 02, 05, 06, 09** (Matter.js) were tested with a **test-only stand-in** for the Matter.js API (`matter-stub`). It moves bodies under gravity and fires synthetic collision events, but it does **not** resolve collisions. This exercised all the UI, input, rendering and event-handling code paths and caught runtime errors. It does **not** verify the real Matter.js physics (collision response, stacking stability, joint behaviour, how the dominoes fall).
- **Still to do:** open games 01, 02, 05, 06 and 09 in Chrome or Edge with internet access and check the physics by eye. Treat those five as *untested against the real engine* until then.

## 1. Smoke test, all 10 games

For each page: load → wait 2.5 s → click Pause, Start, Reset → press <kbd>Space</kbd> ×2 and <kbd>R</kbd> → move every enabled slider to max, min, and back → click every segmented-control option → click and drag on the canvas → press every game shortcut key → resize the window to 900×1000 and then 1280×760 → read the FPS counter, canvas size and console.

| Game | Loads | FPS (start / after tests) | Sliders exercised | Option buttons | Pause state | Console errors / warnings |
|---|---|---|---|---|---|---|
| 01 Bouncing Balls ¹ | ✅ | 60 / 60 | 6 | – | ✅ | none |
| 02 Ball Collision ¹ | ✅ | 60 / 60 | 6 | 5 | ✅ | none |
| 03 Gravity Simulator | ✅ | 60 / 60 | 5 (+2 that are disabled until a body is selected) | 4 | ✅ | none |
| 04 Newton's Cradle | ✅ | 60 / 60 | 8 | – | ✅ | none |
| 05 Domino Effect ¹ | ✅ | 60 / 60 | 6 | 7 | ✅ | none |
| 06 Ragdoll Simulation ¹ | ✅ | 60 / 58 | 4 | 4 | ✅ | none |
| 07 Particle Playground | ✅ | 60 / 60 | 8 | 5 | ✅ | none |
| 08 Fluid Simulation | ✅ | 58 / 60 | 7 | 5 | ✅ | none |
| 09 Block Stacking ¹ | ✅ | 60 / 60 | 4 | 2 | ✅ | none |
| 10 Pendulum Simulation | ✅ | 60 / 60 | 9 | 3 | ✅ | none |

¹ Tested with the Matter.js stand-in (see the limitation above).

After resizing, every canvas matched its container exactly (950×700 CSS px at 1280×760). The tablet layout moves the panel below the canvas; screenshots showed no overlapping UI.

## 2. Physics verification (custom solvers, real numbers)

| Check | Result | Verdict |
|---|---|---|
| **Cradle**, 5 balls, e = 1, no damping, lift 1 | After impact: ω = [0, 0, 0, 0, 3.63] rad/s, so only the last ball moves | ✅ |
| **Cradle**, lift 2 | ω = [0, 0, 0, 3.63, 3.63], so the last two balls move | ✅ |
| **Cradle**, energy through the impact | 100.17 % (+0.17 % from positional correction) | ✅ |
| **Gravity**, Solar preset, 10 s | All 7 bodies kept; energy drift < 0.0001 % | ✅ (after fix, see §5) |
| **Gravity**, figure-8 three-body, 10 s | Energy drift < 0.0001 %, all 3 bodies kept | ✅ |
| **Pendulum**, single, L = 1 m, θ₀ = 10° | Measured 2.0083 s vs exact theory 2.0099 s (−0.08 %; limited by the 1/480 s crossing detection) | ✅ |
| **Pendulum**, double, 30 s, no damping | Energy change −1.2 × 10⁻⁷ % (RK4) | ✅ |
| **Particles**, 700 particles, 300 frames | 0 non-finite values; max speed 564 px/s; 0.47 ms per frame | ✅ |
| **Fluid**, 2,400 particles, 8 s dam break | 0 non-finite values; mean density 2.28 (rest 2.6; surface particles have fewer neighbours); settled max speed 0.78 px/step; 5.4 ms per frame (headless, software rendering) | ✅ (after fix, see §5) |

## 3. Functional checks

| Feature | Result |
|---|---|
| Pause freezes the simulation (body positions identical after 700 ms) | ✅ |
| Start resumes it; Start is disabled while running and Pause while paused | ✅ |
| Reset returns the cradle to rest (all θ = 0, ω = 0) | ✅ |
| Fluid particle cap: holding inject for 6 s stops at 3,200, with a "Particle limit reached" message | ✅ |
| Matter.js unreachable: a "Physics engine unavailable" overlay with Reload appears, transport buttons are disabled, no uncaught exceptions | ✅ |
| Back-to-dashboard link on every game points to `../index.html`; following it from a game returns to the dashboard | ✅ |

## 4. Dashboard

| Check | Result |
|---|---|
| Loads with 10 cards, animated SVG thumbnails, no console errors | ✅ |
| Search "pendulum" → 1 card; nonsense text → 0 cards with an empty state; "Clear filters" → 10 | ✅ |
| Category chips: All 10, Collisions 2, Gravitation 1, Oscillation 2, Rigid Bodies 3, Particles & Fluids 2 | ✅ |
| All 10 game links point to files that exist | ✅ |
| Play opens the game (title "Newton's Cradle · Physics Playground") and Back returns | ✅ |
| Layout at 1440 px (5 columns) and 760 px (tablet) | ✅ |

## 5. Defects found and fixed during testing

1. **Startup crash in 4 games** ("Cannot access … before initialization"). The canvas resize callback ran before game state existed. Fixed in the shared runtime: the first resize no longer fires the game callback.
2. **Fluid blew up (NaN) and collapsed into a thin layer.** Two causes: viscosity impulses could reverse relative velocity and overflow, and the relaxation step used stale pair distances. Fixed both (impulse is now clamped; distances are recomputed) and retuned the defaults (rest density 2.6, stiffness 0.8, near-pressure 1.5) from numerical runs.
3. **Solar-system preset was unstable** (planets merged within 10 s). Planet masses were reduced to realistic ratios, and circular speeds now account for gravitational softening.
4. **Fluid splashed violently on window resize** because particles were clamped into the new bounds. The tank contents are now rescaled instead.
5. **Dashboard filters didn't hide cards** (CSS `display:flex` overrode `hidden`). Fixed.
6. The cradle thumbnail on the dashboard swung into its neighbours. The rotation direction was corrected.

## 6. Known limitations

- **The Matter.js physics in games 01, 02, 05, 06 and 09 has not been run against the real library** (see the top of this report).
- The Matter.js games need internet access on first load (CDN). The other games and the dashboard work offline.
- Matter.js's collision solver isn't perfectly energy-conserving, so in game 02 elastic collisions may show small energy changes in the "KE before → after" readout.
- In game 05, resizing the window regenerates the layout, which discards dominoes you placed by hand.
- The fluid is a 2D particle approximation (double density relaxation), not a grid Navier–Stokes solver. It runs around 40–60 fps in headless software rendering with 2,400 particles; on a normal GPU-accelerated browser it should be smoother.
- Performance was measured in headless Chrome only, not on low-end hardware.
- Touch input uses pointer events and should work, but wasn't tested on a physical tablet.

## 7. Outstanding bugs

None are known in the code paths tested. Real-engine behaviour in the five Matter.js games remains unverified, as described above.

## 8. Games 11–30 (added 4 December 2026)

**Environment:** the Chromium browser pane in the Claude desktop app, with the pages served from a local static server. The pane was hidden during testing, so `requestAnimationFrame` didn't tick. Each simulation was therefore driven directly through `window.__sim.update(1/60)` and `__sim.render()`. **Frame rates were not measured** for these 20 games, and the live-values panel (refreshed by the animation loop) wasn't checked.

### Interaction stress test (all 20 games)
For each page: run 60 steps → set every enabled slider to min, max and back (firing `input` and `change`) → click every segmented option, button and switch → press 31 shortcut keys → left-drag, right-drag, Shift-drag and mouse-wheel at four canvas positions → run 240 more steps. Uncaught errors were collected through `window.onerror`. A deliberately planted error was caught, which confirms that errors do get collected.

**Result:** 0 uncaught errors in all 20 games.

### Physics verification

| Check | Result | Verdict |
|---|---|---|
| **Coupled oscillators**, N = 5, k = k_c = 20 N/m, m = 1 kg: normal-mode ω vs 2√(k/m)·sin(nπ/12) | 2.3149, 4.4721, 6.3246, 7.7460, 8.6395 rad/s, identical to 4 decimals | ✅ |
| **Coupled oscillators**, mode 3 excited, 10 s | Energy stays 100 % in mode 3 (5.4000 J → 5.4000 J) | ✅ |
| **Rolling race**, θ = 20°, L = 3 m: finish time vs √(2L/a) | ice 1.336 / 1.337 s, sphere 1.581 / 1.582, disc 1.637 / 1.638, shell 1.725 / 1.726, hoop 1.890 / 1.891 | ✅ |
| **Inclined plane**, θ = 30°, μₛ 0.5, μₖ 0.35 | a = −1.9315 m/s², same as g(sin θ − μₖ cos θ) | ✅ |
| **Charged particles**, uniform B, 600 frames | Speed 100 → 99.99999999999962 (Boris pusher keeps it) | ✅ |
| **Buoyancy**, 15 s settle in water | Floating fraction: cork 26.1 % (theory 24.0), pine 48.9 % (50.0), ice 90.3 % (91.7), plastic 90.9 % (95.0) while still bobbing. Brick and steel sink | ✅ |
| **Ideal gas**, 300 disks, 10 s | PV/NkT = 1.32–1.39, matching the hard-disk prediction 1/(1−η)² ≈ 1.34 at packing η ≈ 14 % (now shown in the panel) | ✅ |
| **Heat diffusion**, bars preset, 60 frames | No non-finite values; dt = 1.94 ms (stability limit for copper); ≈ 4 ms per frame at 30 steps | ✅ |
| **Ripple tank / standing waves / smoke**, 120–600 steps | No non-finite values; smoke ≈ 12.6 ms per frame on a 128 × 240 grid (narrow pane) | ✅ |

### Bugs found and fixed during testing
1. **Soft Body Blobs blew up** even with gravity off: the explicit skin-damping term was above the stability limit for the stiffest ring mode. Damping was scaled down 10×; blobs now settle (kinetic energy 770,000 → 1,067 over 10 s).
2. **Ideal Gas failed to load** (syntax error): an inline `//` comment had swallowed the rest of a one-line function. Fixed. The build now syntax-checks every game.
3. **Ripple tank wavelength changed with the speed slider.** The time per grid step is now fixed, and the slider only changes how many steps run per frame.
4. **Standing waves allocated a new array every sub-step** (up to ~370 per frame). The buffers are now reused.

### Known limitations (games 11–30)
- No FPS measurements. Smoke (27), Heat Diffusion (25) at high speed settings, and the Magnetic Pendulum (30) "Fine" map are the heaviest. The pendulum map is time-sliced to about 9 ms per frame.
- The Doppler audio option (18) uses Web Audio and wasn't listened to.
- The Lunar Lander (28) and Rope Physics candy levels (14) were tested by code paths, not by playing through many levels by hand.
- Touch input wasn't tested on a physical device.

### Follow-up: real animation loop (games 11–30)
Each game was loaded in a 1280×760 frame with a timer-based `requestAnimationFrame` stand-in, so the real game loop, rendering and live-values panel all ran. The run clicked every option and button, then dragged across the canvas.
- 0 uncaught errors, and no NaN, Infinity or undefined values in any live-values panel.
- Games ran at 50–60 fps. A few runs read 32–36 fps, but simple games did too in the same batch, so that was the hidden test browser throttling timers, not the games.
- **Fixed:** the Ideal Gas pressure readouts were rounded to "0.02", which hid the measured vs ideal difference. They now show one decimal (e.g. 20.5 vs 17.9).
