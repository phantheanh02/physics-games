# Physics Playground

**Explore the laws of physics through interactive simulations.**

Thirty browser physics mini-games. Each one is a single HTML file with its own HTML, CSS and JavaScript, so it runs on its own. A dashboard (`index.html`) links to all of them.

## How to run

1. Unzip the folder anywhere.
2. Open `index.html` in **Chrome or Edge** (double-click it, or drag it into the browser).
3. Click **Play** on any card. You can also open any file in `games/` directly.

You don't need a server, build step, backend or install.

**Internet:** five games (01, 02, 05, 06, 09) load **Matter.js 0.19.0** from the cdnjs CDN, so they need a connection the first time. If the CDN can't be reached, the page shows a "Physics engine unavailable" message with a Reload button instead of failing silently. The other 25 games and the dashboard work fully offline.

## Technology stack

| Layer | Used for |
|---|---|
| HTML5 + CSS3 | Layout, dark theme, responsive panels (desktop and tablet) |
| Vanilla JavaScript (ES2020) | Game logic, UI, input handling |
| HTML5 Canvas 2D | All rendering (HiDPI aware) |
| [Matter.js 0.19.0](https://brm.io/matter-js/) (CDN) | Rigid bodies, collisions, friction, restitution, constraints and joints |
| Custom numerical solvers | N-body leapfrog gravity, sequential-impulse cradle, particle-life forces, SPH-style fluid (double density relaxation), RK4 pendulums and springs, Verlet cloth and ropes, pressure soft bodies, FDTD wave equations (1D and 2D), Boris particle pusher, 2D ray tracer, hard-disk molecular dynamics, FTCS heat equation, Stam stable fluids, Jacobi eigen-solver for normal modes |

Three.js isn't used, because none of the games needs 3D.

### Shared runtime (inlined into every game)

Every game page has the same small runtime (`PG`) built into it:

- **Fixed timestep loop:** 60 Hz physics with an accumulator and a cap on catch-up steps, so a slow frame never causes a "spiral of death"
- **Start / Pause / Reset** buttons with correct enabled states, plus <kbd>Space</kbd> (pause/resume) and <kbd>R</kbd> (reset)
- **HiDPI canvas** that resizes with a `ResizeObserver`
- Pointer handling with pointer capture (mouse, pen and touch)
- Slider, segmented control, switch and readout builders, with live values refreshed about 8 times per second
- **Cleanup:** the animation frame, event listeners and observers are released on `pagehide`

The Matter.js games also include a small helper (`MK`) for fixed-step engine updates, thick boundary walls that stop fast bodies tunnelling out, and spring-based mouse dragging (which is what makes throwing work).

## The games

| # | Game | Engine | What's simulated |
|---|---|---|---|
| 01 | Bouncing Balls | Matter.js | Gravity, restitution, friction, air drag, ball-to-ball collisions, dragging and throwing |
| 02 | Ball Collision | Matter.js | Momentum and energy transfer, elastic and inelastic modes, mass, oblique impacts |
| 03 | Gravity Simulator | Custom N-body | Inverse-square gravity (softened), symplectic leapfrog integration, merging collisions, orbits |
| 04 | Newton's Cradle | Custom solver | Rigid pendulums with sequential impulses along the line of centres |
| 05 | Domino Effect | Matter.js | Toppling rigid boxes, friction, chain reactions, custom layouts |
| 06 | Ragdoll Simulation | Matter.js | 11 rigid bodies per ragdoll, joint constraints, collision groups, environments |
| 07 | Particle Playground | Custom solver | Species-based attraction/repulsion ("particle life"), spatial hashing, mouse force fields |
| 08 | Fluid Simulation | Custom SPH | Double density relaxation (Clavet et al. 2005), viscosity impulses, density-field surface rendering |
| 09 | Block Stacking | Matter.js | Stacking stability, friction, varied convex shapes, collapse detection |
| 10 | Pendulum Simulation | Custom RK4 | Full non-linear single and double pendulum equations, plus a 15-pendulum wave |
| 11 | Projectile Motion | Custom solver | Gravity, quadratic air drag against the wind, vacuum-path comparison, target crates |
| 12 | Spring Oscillator | Custom RK4 | Hooke's law, viscous damping, base-driven resonance and frequency sweep |
| 13 | Cloth Simulation | Custom Verlet | Verlet points with distance constraints, tearing, turbulent wind |
| 14 | Rope Physics | Custom Verlet | Inextensible ropes, mass-weighted constraints, cutting, rope bridge with ball collisions |
| 15 | Soft Body Blobs | Custom mass-spring | Damped spring rings filled with gas (P = nRT/A), blob-to-blob contact |
| 16 | Ripple Tank | Custom FDTD | 2D wave equation with absorbing borders, interference, single and double slit diffraction |
| 17 | Standing Waves | Custom FDTD | 1D string, v = √(T/μ), driven and plucked harmonics, fixed or free end |
| 18 | Doppler Effect | Custom solver | Moving source wavefronts, measured vs theoretical shifted frequency, Mach cone, optional audio |
| 19 | Electric Field | Custom solver | Coulomb superposition, traced field lines, potential map with equipotentials, test charges |
| 20 | Charged Particles in Fields | Custom Boris | Lorentz force, cyclotron orbits, E×B drift, mass spectrometer |
| 21 | Ray Optics | Custom ray tracer | Thin lenses, mirrors, Snell refraction, total internal reflection, Cauchy dispersion |
| 22 | Inclined Plane | Custom solver | Static and kinetic friction, free-body diagram, applied force, pulley counterweight |
| 23 | Rolling Race | Custom solver | Rolling without slipping, moment of inertia, skidding when friction is too low |
| 24 | Ideal Gas | Custom MD | Hard-disk collisions, wall pressure, Maxwell–Boltzmann speeds, heat bath, piston |
| 25 | Heat Diffusion | Custom FTCS | Heat equation with per-material conductivity and heat capacity |
| 26 | Buoyancy | Custom solver | Archimedes' principle with exact submerged area, drag by viscosity, surface waves |
| 27 | Smoke Simulation | Custom stable fluids | Semi-Lagrangian advection, pressure projection, buoyancy, vorticity confinement |
| 28 | Lunar Lander | Custom solver | Thrust and attitude control, rocket-equation mass loss, landing tolerances |
| 29 | Coupled Oscillators | Custom solver | Normal modes from the stiffness matrix, mode energies, beats |
| 30 | Magnetic Pendulum | Custom solver | Chaotic motion over magnets, progressively computed fractal basin map |

### 01 · Bouncing Balls
Balls fall, bounce and collide inside the canvas walls. Collisions flash the ball and send out a ring.
- **Parameters:** ball count (0–300), ball size (rescales the bodies already on screen), random size variation, gravity, restitution, surface friction, air drag. **Shake**, **Zero-g burst** and **Clear** buttons.
- **Controls:** click empty space to spawn a ball · <kbd>Shift</kbd>+click spawns 8 · drag a ball to grab and throw it · <kbd>S</kbd> shake · <kbd>C</kbd> clear · <kbd>Space</kbd> · <kbd>R</kbd>
- **Readouts:** ball count, mean speed, kinetic energy, collisions per second, gravity, restitution.

### 02 · Ball Collision
A frictionless table with no gravity, set up to study collisions.
- **Scenarios:** Two balls (head-on or offset), Cue + rack (a 10-ball triangle), Gas (22 random masses).
- **Parameters:** collision mode (Elastic e = 1 / Inelastic with adjustable e), mass A, mass B, speed A, speed B, impact offset, time scale (slow motion), velocity vectors on/off. Changes to the initial conditions apply on release and reset the scenario.
- **Controls:** drag back from a ball and release to shoot it · click a ball to inspect it · <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> scenario · <kbd>E</kbd> elastic/inelastic · <kbd>V</kbd> vectors
- **Readouts:** total momentum (magnitude and components), total kinetic energy, collision count, and for the last collision: each ball's speed before → after, |p| before → after, and KE before → after (with % change).

### 03 · Gravity Simulator
Every body attracts every other body. Integration uses kick-drift-kick leapfrog at 20 sub-steps per frame.
- **Presets:** Solar system (star, 5 planets, a moon), Binary star with circumbinary planets, the figure-8 three-body orbit, a rotating Cloud of 55 bodies.
- **Parameters:** gravitational constant G, time speed, mass of new bodies, launch power, the selected body's mass and speed, trail length, trails on/off, merge on collision, follow centre of mass.
- **Controls:** drag to launch a body (a dashed line previews its path) · click empty space to spawn a body on a circular orbit · click a body to select it · right-drag to pan · wheel to zoom · <kbd>1</kbd>–<kbd>4</kbd> presets · <kbd>T</kbd> trails · <kbd>Delete</kbd> remove selected
- **Readouts:** body count, simulation time, kinetic, potential and total energy, energy drift %, |momentum|, selected body's speed.

### 04 · Newton's Cradle
Each ball is a 0.25 m rigid pendulum (period ≈ 1 s). Contacts are solved with sequential impulses along the line of centres, so lifting one ball sends out one ball and lifting two sends out two.
- **Parameters:** number of balls (2–9), balls to lift, swing angle, ball mass, striker mass multiplier (a heavier gold ball), restitution, air damping, gravity. **Lift & release** and **Stop all** buttons.
- **Controls:** drag any ball (its outer neighbours lift with it) and release · <kbd>Enter</kbd> lift & release
- **Readouts:** momentum, kinetic and potential energy, % energy retained, collision count, small-angle period.

### 05 · Domino Effect
- **Layouts:** Line, Growing (each domino 16 % bigger than the last), Stairs (dominoes on descending steps that topple down onto the next level), Empty (build your own).
- **Mouse tools:** Push (click a domino to tip it), Build (click to place a domino on the ground or a step, right-click to remove one), Drag (move dominoes).
- **Parameters:** domino height, spacing, count, friction, gravity, push strength. **Push first domino**, **Replay** and **Clear all** buttons. Reset restores your stored layout, including dominoes you placed yourself.
- **Keys:** <kbd>P</kbd> push the first domino · <kbd>B</kbd> cycle tools
- **Readouts:** fallen / total, chain time, chain speed (dominoes per second).

### 06 · Ragdoll Simulation
Each ragdoll has a head, torso, two upper and two lower arms, and two upper and two lower legs, joined by 9 joint constraints and 2 soft "muscle" springs. Parts of the same ragdoll don't collide with each other.
- **Environments:** Stairs, Pegs (plinko style), Trampoline, Seesaw (a pivoting plank with a box).
- **Parameters:** gravity, joint stiffness (live), body bounciness, size of new ragdolls, slow motion. **Drop ragdoll**, **Fling all** and **Remove all** buttons. The maximum is 6 ragdolls; the oldest is removed when you add another.
- **Controls:** drag any limb, release to throw · <kbd>D</kbd> drop a ragdoll at the cursor · <kbd>F</kbd> fling · <kbd>S</kbd> slow motion · <kbd>1</kbd>–<kbd>4</kbd> environment
- **Readouts:** ragdoll count, rigid bodies, constraints, hardest impact speed, highest head.

### 07 · Particle Playground
Up to 2,500 particles in 2–6 species. Each pair of species has an attraction/repulsion coefficient (shown as an editable matrix), and a universal short-range repulsion keeps particles apart. Neighbour search uses a uniform spatial hash.
- **Rules:** Particle life (random matrix), Attract (everything clusters), Repel (gas).
- **Parameters:** particle count, species, force strength, interaction radius, friction (velocity half-life), mouse radius, mouse force, trail persistence, boundaries (wrap or walls). Click a matrix cell to change its value.
- **Controls:** drag to attract · right-drag or <kbd>Shift</kbd>+drag to repel · wheel to change the cursor radius · <kbd>N</kbd> new rules · <kbd>X</kbd> explosion · <kbd>1</kbd>–<kbd>3</kbd> rules
- **Readouts:** particles, mean speed, kinetic energy, active rules.

### 08 · Fluid Simulation
A real particle-based fluid: gravity, viscosity impulses between approaching neighbours, prediction, double density relaxation (pressure plus near-pressure), wall constraints, then velocities taken from the change in position. It runs 3 sub-steps per frame. The liquid surface is drawn from a splatted density field coloured by speed, with foam on fast-moving areas.
- **Parameters:** mouse tool (Inject / Stir / Attract), viscosity, rest density, pressure stiffness, surface tension (near pressure), gravity, gravity tilt, fluid amount on reset, render mode (liquid surface or raw particles). **Drain half** and **Wave** buttons. The particle cap is 3,200; the page tells you when it's reached.
- **Controls:** drag to use the current tool · right-drag always stirs · <kbd>←</kbd> <kbd>→</kbd> tilt gravity · <kbd>1</kbd>–<kbd>3</kbd> tools
- **Readouts:** particles, mean density vs rest density, max speed, neighbour pairs.

### 09 · Block Stacking
A crane swings back and forth over a platform and speeds up as your tower grows. Shapes: blocks, squares, planks, tall pillars, trapezoids, triangles, hexagons and discs. The camera rises with the tower.
- **Rules:** a block that misses the tower costs a life (you have 3). If a block that was already settled falls off, or the tower loses more than 45 % of its height, the tower has **collapsed** and the game ends. Your best height is saved in the browser.
- **Parameters:** block shapes (mixed or boxes only), auto-swinging crane, crane speed, gravity, block friction, block bounciness. **Drop**, **Rotate ⟲** and **Rotate ⟳** buttons.
- **Controls:** click, <kbd>Enter</kbd> or <kbd>↓</kbd> to drop · <kbd>Q</kbd> <kbd>E</kbd> rotate the waiting block · <kbd>←</kbd> <kbd>→</kbd> move the crane when auto-swing is off · <kbd>R</kbd> restart
- **Readouts:** tower height (m), best height, blocks stacked, lives, score, current block shape.

### 10 · Pendulum Simulation
- **Modes:** Single, Double (chaotic), Wave (15 pendulums whose lengths realign every 30 s).
- **Parameters:** lengths L₁ and L₂ (m), masses m₁ and m₂ (kg), gravity (m/s²), damping, starting angles θ₁ and θ₂, trail length, trail on/off, phase portrait on/off, and a chaos ghost (a second double pendulum started 0.001 rad away).
- **Controls:** drag a bob to set its angle (in wave mode, dragging sets the amplitude for all 15) · <kbd>1</kbd>–<kbd>3</kbd> mode · <kbd>T</kbd> trail
- **Readouts:** θ and ω for each arm, total energy, energy change %, measured period and theoretical period (exact large-angle formula, computed with the AGM).

### 11 · Projectile Motion
A cannonball (r = 11 cm) flies under gravity and quadratic drag F = ½ρC<sub>d</sub>Av², measured relative to the wind. A dashed vacuum path shows the no-drag parabola.
- **Parameters:** launch angle, speed and height, gravity, ball mass, drag coefficient, wind. **Fire**, **Clear shots** and **New targets** buttons. Hit the three crates to score.
- **Controls:** drag to aim (direction = angle, distance = speed) and release to fire · <kbd>F</kbd>/<kbd>Enter</kbd> fire · <kbd>↑</kbd> <kbd>↓</kbd> angle · <kbd>←</kbd> <kbd>→</kbd> speed · <kbd>C</kbd> clear · <kbd>N</kbd> new targets
- **Readouts:** shots, hits, flight time, range, max height, vacuum range, current speed, range lost to drag.

### 12 · Spring Oscillator
A block on a frictionless track tied to a wall by a spring and damper. In driven mode the wall shakes as A·sin(ωt).
- **Parameters:** mode (free / driven), mass, spring constant, damping, starting displacement, wall amplitude, drive frequency. **Frequency sweep** (0.3–2.7 ω₀ over 50 s) and **Match ω₀** buttons.
- **Controls:** drag the block · <kbd>1</kbd> <kbd>2</kbd> mode · <kbd>W</kbd> sweep · <kbd>↑</kbd> <kbd>↓</kbd> drive frequency
- **Readouts:** x, v, ω₀, natural period, damping ratio ζ, energy, measured and theoretical amplitude. Charts: x(t) with the decay envelope, and the resonance curve with sweep points.

### 13 · Cloth Simulation
- **Parameters:** pinning (top row / corners / curtain), resolution, gravity, constraint iterations, tear limit, air damping, wind strength, turbulence, view (fabric / wireframe / stress). **Gust** and **Unpin all** buttons.
- **Controls:** drag to pull · right-drag or <kbd>Shift</kbd>+drag to cut · <kbd>1</kbd>–<kbd>3</kbd> pinning · <kbd>G</kbd> gust · <kbd>U</kbd> unpin
- **Readouts:** points, intact links, torn links, max stretch.

### 14 · Rope Physics
- **Scenes:** Candy (cut ropes to drop the candy into the cup and collect up to 3 stars; levels are seeded), Chandelier, Bridge (click to drop balls on a rope bridge).
- **Parameters:** mouse tool (cut / grab), gravity, solver iterations, rope stiffness, breaking stretch.
- **Controls:** swipe to cut · right-drag or <kbd>Shift</kbd>-drag always cuts · <kbd>1</kbd>–<kbd>3</kbd> scene · <kbd>T</kbd> tool · <kbd>N</kbd> new level
- **Readouts:** level, stars, cuts, intact links, points, max stretch.

### 15 · Soft Body Blobs
Each blob is a ring of 24 point masses with damped springs and gas pressure P = nRT/A.
- **Parameters:** arena (pegs / ramps / empty), gas pressure, skin stiffness and damping, mass, gravity, friction, new blob size, faces on/off. **Add blob**, **Squash** and **Clear** buttons. Up to 10 blobs.
- **Controls:** click empty space to spawn · drag to grab and fling · <kbd>1</kbd>–<kbd>3</kbd> arena · <kbd>B</kbd> blob at cursor · <kbd>X</kbd> squash
- **Readouts:** blobs, point masses, max pressure, most-squashed area.

### 16 · Ripple Tank
- **Scenes:** two point sources, double slit, single slit, free. Edges absorb waves.
- **Parameters:** mouse tool (drop / wall / erase), frequency, wave speed, amplitude, damping, separation, slit width, source phase difference, view (wave height / time-averaged intensity), simulation speed.
- **Controls:** click to splash · drag to draw or erase walls · right-drag erases · <kbd>1</kbd>–<kbd>4</kbd> scene · <kbd>I</kbd> intensity view · <kbd>C</kbd> calm
- **Readouts:** grid size, wavelength, wave speed, peak amplitude, time, estimated fringe spacing.

### 17 · Standing Waves
A 1 m string in slow motion. Resonances at fₙ = n·v/2L (fixed end) or (2n−1)·v/4L (free end).
- **Parameters:** mode (driven / pluck / pure harmonic), right end (fixed / free), tension, linear density, damping, drive frequency and amplitude, harmonic n, slow motion (×1 to ×1/200), envelope on/off. **Tune to harmonic n** button.
- **Controls:** drag the string to pluck it · <kbd>1</kbd>–<kbd>3</kbd> mode · <kbd>↑</kbd> <kbd>↓</kbd> next / previous harmonic · <kbd>E</kbd> envelope
- **Readouts:** wave speed, f₁, drive f, f/f₁, wavelength, max amplitude, time, nearest harmonic. Theoretical nodes are marked when you're on a resonance.

### 18 · Doppler Effect
- **Parameters:** source motion (line / circle / manual), Mach number (0–2), wavefronts per second, source pitch f₀, sound for listener A (Web Audio).
- **Controls:** drag listeners A and B or the source · <kbd>1</kbd>–<kbd>3</kbd> motion · <kbd>↑</kbd> <kbd>↓</kbd> Mach · <kbd>S</kbd> sound
- **Readouts:** Mach, source speed, frequency heard by A and B (counted from arriving wavefronts) and the theoretical f₀/(1 − M cos θ), Mach-cone half-angle, wavefront count.

### 19 · Electric Field
100 px = 1 m, charges in nC.
- **Presets:** dipole, like charges, quadrupole, parallel-plate capacitor.
- **Parameters:** test charge sign, field lines on/off and density, potential map with equipotentials, vector grid. **Release 12 test charges**, **Clear tests**, **Clear charges** buttons. Up to 24 charges.
- **Controls:** click adds +, <kbd>Shift</kbd>/right-click adds − · drag a charge · wheel changes its charge · double-click deletes · <kbd>T</kbd> test charge at cursor · <kbd>1</kbd>–<kbd>4</kbd> preset
- **Readouts:** charges, net charge, |E| and V at the cursor, E direction, live test charges.

### 20 · Charged Particles in Fields
- **Setups:** uniform B, crossed E and B, mass spectrometer (ions of 1, 2, 3, 4 and 6 u with equal energy land at different spots).
- **Parameters:** B (sign = direction), E, new particle charge and mass, trail length, time scale. **Flip B** and **Clear** buttons.
- **Controls:** drag to launch (a dashed circle previews the orbit) · click in spectrometer mode to fire a batch · <kbd>1</kbd>–<kbd>3</kbd> setup · <kbd>F</kbd> flip B · <kbd>C</kbd> clear
- **Readouts:** particles, measured and theoretical radius, period, E/B drift speed, speed drift (shows the Boris pusher conserves speed).

### 21 · Ray Optics
- **Presets:** lens imaging, prism dispersion, optical fibre (total internal reflection), mirrors.
- **Elements:** convex and concave thin lenses, flat mirrors, prisms, glass blocks, screens. Select one to edit its focal length, refractive index or size.
- **Parameters:** light source (laser / beam / point), white light with dispersion strength, point-source spread.
- **Controls:** drag the source or elements · wheel or <kbd>Q</kbd> <kbd>E</kbd> rotate · <kbd>Delete</kbd> remove selected · <kbd>W</kbd> white light · <kbd>1</kbd>–<kbd>4</kbd> preset
- **Readouts:** rays, ray segments, selected element, critical angle, thin-lens equation (dₒ, f → dᵢ).

### 22 · Inclined Plane
- **Parameters:** ramp angle, block mass, μₛ, μₖ (kept ≤ μₛ), gravity, applied force, pulley counterweight on/off and mass, free-body diagram on/off. **Kick up slope** and **Critical angle** buttons.
- **Controls:** drag the block · drag the ramp top to change the angle · <kbd>K</kbd> kick · <kbd>P</kbd> pulley · <kbd>↑</kbd> <kbd>↓</kbd> angle
- **Readouts:** state (static / sliding), measured and theoretical acceleration, velocity, normal force, friction, slip angle, position. A v(t) chart sits in the corner.

### 23 · Rolling Race
Hoop, hollow sphere, solid disc, solid sphere and a frictionless ice cube race down identical ramps.
- **Parameters:** your pick, ramp angle, ramp length, friction (objects skid when it's too low), gravity. **Race!** and **Back to start** buttons.
- **Controls:** <kbd>Enter</kbd>/<kbd>G</kbd> race · <kbd>1</kbd>–<kbd>5</kbd> pick · <kbd>↑</kbd> <kbd>↓</kbd> angle
- **Readouts:** race clock, predictions right, leader, who is skidding, and for each object its acceleration, theoretical time and measured time. Bars show translational vs rotational kinetic energy.

### 24 · Ideal Gas
- **Parameters:** molecule count (20–900), share of heavy molecules (4× mass), start / bath temperature, heat bath on/off, piston (locked and draggable, or free against an outside pressure), piston mass. **Heat +10 %** and **Cool −10 %** buttons.
- **Controls:** drag the piston · <kbd>H</kbd> heat bath · <kbd>↑</kbd> <kbd>↓</kbd> heat / cool · <kbd>F</kbd> lock / free piston
- **Readouts:** temperature, measured pressure, NkT/A, PV/NkT, hard-disk prediction 1/(1−η)², area, rms speed, temperature of each species. A histogram compares speeds with the 2D Maxwell–Boltzmann curve.

### 25 · Heat Diffusion
1 mm cells, real material properties, real seconds.
- **Presets:** bars of copper, steel, glass, water and foam on a hot block; an insulated house in the cold; a copper plate with a heat source and sink; blank.
- **Tools:** heat, cool, 200 °C source, 0 °C sink, material brush (air, copper, steel, glass, water, insulating foam).
- **Parameters:** brush radius, simulation speed, plate edges (insulated / held at −5 °C), isotherms. **Clear sources** and **All to 20 °C** buttons.
- **Controls:** drag to paint · right-drag erases · wheel brush size · <kbd>1</kbd>–<kbd>4</kbd> preset · <kbd>I</kbd> isotherms
- **Readouts:** temperature and material at the cursor, mean, min / max, simulated time, heat content.

### 26 · Buoyancy
100 px = 1 m.
- **Liquids:** fresh water, sea water, olive oil, honey, mercury. **Materials:** cork, pine, ice, plastic, rubber, brick, aluminium, steel, gold.
- **Parameters:** new object radius, liquid depth, force arrows. **Wave** and **Clear** buttons.
- **Controls:** click to drop · drag to pick up, push under or throw · <kbd>1</kbd>–<kbd>5</kbd> liquid · <kbd>W</kbd> wave · <kbd>C</kbd> clear
- **Readouts:** selected object, ρ / ρ_fluid, submerged %, the floating theory ρ/ρ_fluid, buoyancy ÷ weight, level rise.

### 27 · Smoke Simulation
- **Scenes:** candle (rising hot smoke around an obstacle), wind tunnel (Kármán vortex street), empty box.
- **Parameters:** view (smoke / velocity / pressure), vorticity confinement, buoyancy, smoke persistence, wind tunnel speed, pressure iterations, grid resolution. **Clear smoke** and **Remove obstacle** buttons.
- **Controls:** drag to push and inject smoke · right-drag pushes only · <kbd>Shift</kbd>+drag moves the obstacle · <kbd>1</kbd>–<kbd>3</kbd> scene · <kbd>V</kbd> view
- **Readouts:** grid, max divergence, max speed, smoke amount.

### 28 · Lunar Lander
Land on a pad at under 2 m/s vertical, 1.5 m/s horizontal and 10° tilt. Pads score ×1, ×2 or ×3 by width. Each level has new terrain and a little less fuel. Best score is saved in the browser.
- **Parameters:** world (Moon 1.62, Mars 3.71, Ceres 0.28 m/s²), engine thrust (× starting weight), starting fuel, landing assist. **Restart level** and **New game** buttons.
- **Controls:** <kbd>↑</kbd>/<kbd>W</kbd> thrust · <kbd>←</kbd> <kbd>→</kbd>/<kbd>A</kbd> <kbd>D</kbd> rotate · hold the mouse to thrust towards the pointer · <kbd>Enter</kbd> next level / retry
- **Readouts:** altitude, vertical and horizontal speed, tilt, fuel, mass, thrust-to-weight, score (best).

### 29 · Coupled Oscillators
- **Parameters:** number of masses (1–12), wall springs k, coupling springs k_c, mass, damping, mode n, view (transverse / longitudinal). **Excite mode n**, **Pluck first**, **Beats demo** and **Random** buttons.
- **Controls:** drag a mass · <kbd>1</kbd>–<kbd>9</kbd> excite mode · <kbd>B</kbd> beats · <kbd>P</kbd> pluck · <kbd>L</kbd> view
- **Readouts:** lowest and highest ω, total energy, dominant mode, beat period (N = 2), time. Bars show the energy in each normal mode, with its shape and frequency. A chart traces the first and last masses.

### 30 · Magnetic Pendulum
- **Parameters:** magnets (2–6), magnet strength, height above magnets, friction, pull to centre, basin map on/off, map detail (fast / normal / fine). **Release 5 random bobs** and **Clear bobs** buttons.
- **Controls:** click to release a bob (up to 5) · drag a magnet (the map recomputes) · <kbd>2</kbd>–<kbd>6</kbd> magnets · <kbd>M</kbd> map · <kbd>C</kbd> clear
- **Readouts:** map progress, bobs, speed and nearest magnet of the last bob. The map is computed coarse-to-fine in the background so the page stays responsive.

## Project structure

```
physics-games/
├── index.html          dashboard: search, category filters, animated thumbnails
├── README.md
├── TEST_REPORT.md
└── games/
    ├── 01-bouncing-balls.html … 30-magnetic-pendulum.html
```

Each game exposes `window.__game` (loop control) and `window.__sim` (simulation state) for debugging and automated tests. Nothing in the UI depends on them.
