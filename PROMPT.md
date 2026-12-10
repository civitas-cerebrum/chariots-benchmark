# Build Chariots

> **Track: Mastery** (Tiers 1 to 4 of the Chariots Benchmark). This is the full prompt. Shorter tracks (Sprint, Core, Full lab) have their own prompt files.

Build **Chariots**: a browser lab in which neural-network racers co-evolve with neural-network track generators on six islands that have different physics. It is a multi-file Vite + React + TypeScript project (source, tests and a command-line interface) whose `npm run build` produces a static site that can be served from any sub-path, including a GitHub Pages project page.

This is a single request. Nobody will answer questions or give feedback afterwards, so make every decision yourself and deliver the finished project. Where this document gives a formula, a default or a range, implement exactly that. Where it is silent, choose sensibly and keep the choice consistent.

## How to work: a coordinated team

Do not build this alone. You are the **coordinator**: you plan, brief, integrate and decide, and you delegate the building and the reviewing to subagents.

**Teams.** Split the work by aspect, one team per aspect:

| Team | Owns |
|---|---|
| Engine | RNG, networks, settings schema, genomes, car physics and sensors, fitness, state hash, codec |
| Tracks | Circuit construction from curvature, closure and validity, direction reversal, difficulty measures, benchmark circuits, custom tracks |
| Evolution | Islands, turn structure, breeding, migration (racers and generators), acclimatisation, weather, hall of fame, lineage, history |
| Runtime | The lab API, coordinator, Web Workers, speed control, sync toggle, save and load |
| Lab island | The seventh island, founders, protected lines, training camps |
| UI shell and views | Top bar, island tiles, event feed, drawers (networks, growth, leaderboards, breeding, lineage, replays, editor, experiments, settings), introduction tour |
| Assistant | The results assistant, its tools, failure analysis, controlled experiments |
| CLI | The command-line interface |
| Quality | Tests, performance, determinism checks, build and typecheck |

Add, split or merge teams if the work calls for it, and say why in the log. Every requirement in this document belongs to exactly one team.

**Each team is a duo with its own loop.**

- A **developer** subagent writes and fixes that team's part.
- A **reviewer** subagent, separate from the developer, never edits the code. It runs the code (build, tests, the CLI, and the app in a real browser where the team has UI), measures it against the team's requirements, and sends back a ranked list of findings with evidence. It measures for itself and does not take the developer's word for anything.
- Loop: build, review, fix, re-review, until the reviewer has no findings left against the team's requirements or four rounds have passed.

**The coordinator's job.**

- Before any code: write the contracts the teams share (the data types, the lab API, the file formats) and each team's acceptance checklist from this document, the requirements that team owns, each one checkable. Give it to both members of the duo.
- Decide the order and what can run side by side (the engine before the runtime, the runtime before the UI and the CLI, and so on) and the interfaces between the parts.
- Integrate. You own the integrity of the repository. Never leave it broken: after each integration `npm run typecheck`, `npm test` and `npm run build` pass, and the app loads with zero console errors.
- **Final reviews.** When the teams are done and integrated, start a fresh, independent reviewer subagent per team: one that took no part in building or in the earlier rounds, given only the repository and that team's acceptance checklist. Fix what they find and have the same aspect checked again. Finish with one independent reviewer for the whole project: build, tests, CLI, and every view in the browser.

**The log.** Keep `REVIEW-LOG.md` at the repository root: the teams and their checklists, then for each team each round's findings and what was changed in response, then the final independent reviews and their outcome.

## Overview of the application

Each island holds two species. **Racers** are small feed-forward networks that drive a car round a closed circuit. **Generators** are small networks that design circuits. On each island the two take turns: racers evolve until they plateau, then the generators evolve against the frozen racers until they plateau and one of their circuits becomes the island's new track, then racers again. The islands differ in physics (grip and drag), and the best racers migrate between them. A seventh, optional "lab" island lets the user assemble racers from the other islands under physics of their choosing. A fixed benchmark of reference circuits measures real growth, because the tracks keep changing and plain fitness is not comparable across tracks. The whole simulation is deterministic and runs in Web Workers in the browser and in-process in Node, where a command-line interface drives it for scripts and agents. An optional chat assistant, enabled only when a model endpoint is configured, can read results and run experiments.

## Hard constraints

- **Stack:** TypeScript with `strict` on, Vite, React, vitest, zustand. The only runtime dependencies allowed are `react`, `react-dom` and `zustand`. No UI framework, no component library, no chart library, no drawing library, no CSS framework, no web fonts, no icon fonts, no CDN, no network requests at startup. All charts, tracks, networks and replays are drawn on `<canvas>`. Dev-only tooling (typescript, vite, vitest, a TypeScript runner such as tsx, type packages, the React plugin) is allowed.
- **Static build:** `npm run build` must typecheck and produce a static site in `dist/` with a **relative base** (`base: './'`), so that `dist/` works when served from any sub-path and from GitHub Pages. Workers must be bundled by Vite and loaded relative to the page.
- **Engine purity:** the engine (`src/engine/`) contains no DOM, no Node APIs, no `Math.random`, no `Date`, no `performance.now`.
- **Determinism:** see "Determinism" below. It is non-negotiable.
- **Performance:** at least 1 million car-steps per second on one core in Node for a 50-car field on the founding track (no allocation per tick).
- **No secrets in builds:** a model API key is never baked into a build.
- A browser window of at least 1280 x 720 is the target. The page never scrolls as a whole; the app fills the viewport.

## Deliverables

A repository root containing:

- `package.json` (name `chariots`, `"type": "module"`, a `bin` entry `chariots` pointing at the CLI launcher) with the scripts: `dev`, `build` (`tsc --noEmit && vite build`), `preview`, `typecheck` (`tsc --noEmit`), `test` (`vitest run`), `bench` (prints car-steps per second, see "Quality"), and `chariots` (runs the CLI: `node cli/chariots.mjs`).
- `index.html`, `vite.config.ts`, `tsconfig.json` (strict), `.env.example`.
- `src/engine/`, `src/runtime/`, `src/ui/`, `cli/`, `tests/`.
- `REVIEW-LOG.md`.
- A short `cli/AGENT_GUIDE.md` (at most 60 lines): the cheat-sheet an agent reads once.

**URL flags** of the page (all read from the query string):

| Flag | Effect |
|---|---|
| `?demo` | Creates an experiment named `Demo` (seed 7, `racer.population` 50, `phase.window` 8, `phase.racerMinGens` 6, `phase.generatorMinGens` 4, `migration.interval` 20), steps 60 generations, sets speed 10x and starts running. It must work even when the browser already holds saved experiments. No introduction tour. |
| `?intro` | Forces the introduction tour. |
| `?nointro` | Suppresses the introduction tour. |
| `?mock` | Runs the UI on a fake in-memory lab (for UI development). No tour. |
| `?kit` | Shows a demo page of the UI kit components (every kit and viz component has an entry). |

`?demo`, `?mock`, `?kit` and `?nointro` each suppress the automatic tour. Without any of them, a first-time visitor (no `chariots.intro.seen` key in `localStorage`) gets the tour.

## Determinism (engine and runtime)

- All randomness comes from `Rng` instances whose state is part of saved state. Use a 32-bit-integer generator (sfc32 or xoshiro128**), `new Rng(seed, stream)`, with `next()` in [0,1), `int(n)`, `gauss()` (Box-Muller from exactly two draws), `shuffle(array)` (Fisher-Yates, in place), `getState()` (four uint32) and `Rng.fromState`. `mixSeed(seed, ...salts)` is an integer hash. Each island owns separate streams named `init`, `breed`, `sample`, `migrate` (and a fifth, `physics`, used by weather), derived from the experiment seed, the island id and the stream number, so that evaluating a migrant never perturbs breeding.
- No `Math.sin`, `Math.cos`, `Math.tan`, `Math.tanh`, `Math.exp`, `Math.pow` or `Math.atan2` inside per-tick or per-weight hot loops (not bit-identical across JavaScript engines and slow). Use `+ - * /` and `Math.sqrt`. Trigonometry at build time (track construction, sensor-ray tables, generator input tables) is allowed.
- Iteration order never depends on object key order of user data or on worker scheduling.
- **Guarantee:** the same seed, settings and command sequence give an identical `stateHash()`, in Node and in the browser, whatever the speed setting or the number of workers. A different seed gives a different hash.
- `stateHash()` is the 32-bit FNV-1a hash, as 8 lowercase hex digits, of the canonical JSON (keys sorted, stable number formatting) of the saved experiment without timestamps, name and notes. Features that are off by default (weather, acclimatisation, generator migration) must not change the hash of a default experiment when they are off.

## Networks

Feed-forward. For `layers = [n0, n1, ..., nk]` the weight array holds, for each layer l = 0..k-1, `n(l+1) * n(l)` weights row-major `[out][in]`, then `n(l+1)` biases. Every non-input layer uses the deterministic tanh stand-in `act(x) = x < -3 ? -1 : x > 3 ? 1 : x * (27 + x*x) / (27 + 9*x*x)`. Weights are `Float32Array`.

- Racer net: `[sim.rays + 3, ...racer.hidden, 2]`. Inputs: the ray readings, then `vf/60`, `vl/20`, `yaw/maxSteerRate` (forward speed, sideways speed, last yaw rate). Outputs: steer, throttle (both after `act`, so within -1..1; clamp and treat NaN as 0).
- Generator net: `[2 * generator.harmonics, ...generator.hidden, 3]`. Outputs: curvature command, width, length vote.
- A network view for drawing gives layer sizes, input and output labels (`ray -90°` ... `ray +90°`, `speed`, `slip`, `yaw`; `steer`, `throttle`; generator inputs `sin 1θ`, `cos 1θ` ...; outputs `curvature`, `width`, `length`), the weights per layer and the biases.

## Genomes

A genome has `id`, `species` (`racer` | `generator`), weights, `kind` (`founder`, `elite`, `mutant`, `bigMutant`, `hybrid`, `migrant`, `lab`, `imported`, `returnee`), `parents` (0, 1 or 2 ids), `birthIsland`, `birthGen` and an `ancestry` vector (share of descent from each founding island, length = number of islands, sums to 1).

- Ids: `r<island>-<counter in base 36, 4 digits zero-padded>` for racers and `g<island>-...` for generators, for example `r3-00a7`. The counter belongs to the island.
- Random genome: weights `N(0, 0.5)`, kind `founder`, ancestry one-hot on the birth island. Founding generators use weights scaled down (about `N(0, 0.3)`) so that they decode to gentle, mostly finishable circuits instead of jagged ones nobody can finish; tune the scale so that most founding generators produce circuits some racers can finish.
- `mutate(parent, {rate, sigma})`: every weight, with probability `rate`, gets `+= sigma * gauss()`. Ancestry copied, `parents = [parent.id]`.
- `crossover(a, b, method, alpha)`: `uniform` (each weight from a or b, p = 0.5), `onePoint` (a before a random cut, b after), `blend` (`alpha*a + (1-alpha)*b`). Ancestry is the mean of the parents' (alpha-weighted for blend); `parents = [a.id, b.id]`.
- **God gene ("fear of walls"):** on the island whose index equals `world.godIsland`, the first `racer.elites` founders are not random: weights start at `N(0, 0.05)` and are hand-wired through the first hidden layer so that the car turns towards the more open side (hidden unit A = the left rays minus the right rays, scaled, wired to steer through every hidden layer with weight 1) and brakes when the centre ray is short (hidden unit B = `3*centre - 1`, wired to throttle). Such a founder must finish at least 30% of the founding track without touching a wall (test it). Racers on the god island also get the clearance bonus in their fitness.
- Genomes serialise as JSON with the weights as base64 of the little-endian float32 bytes. Write your own base64 table (no `Buffer` or `atob` in the engine).
- **Genome file** (a racer's weights as saved by the user and read back): `{ "format": "chariots-genome", "version": 1, "genome": { "id", "species", "w", "kind", "parents", "birthIsland", "birthGen", "ancestry" } }` with `w` the base64 string. Reading accepts the bare `genome` object too. A file that is not JSON, or whose weight count does not fit the network of the island it is meant for, is refused with a plain sentence naming what is wrong.

## Settings

One schema is the single source of truth for the settings form in the UI, for `settings`/`get`/`set` in the CLI and for validation. Each row has: dot-path key, label, one-sentence description, type (`number`, `int`, `bool`, `string`, `intList`), default, range, optional step, scope, and mutability: **create** (fixed once the experiment exists) or **live** (may change while running, applied between generations, never mid-generation). Setting an out-of-range or unknown value is an error naming the range or the nearest keys; nothing is silently clamped. Strings such as `"12"`, `"true"` and `"12,8"` are coerced for the CLI.

Defaults and ranges (L = live, C = create-only):

| Key | Default | Range | |
|---|---|---|---|
| `world.seed` | 1 | 0..4294967295 | C |
| `world.islands` | 6 | 2..8 | C |
| `world.godIsland` | 5 | -1..7 (must be below `world.islands`) | C |
| `islands.<i>.name` / `.traction` / `.drag` | see below | traction 1..100, drag 0.0005..0.1 | L |
| `racer.population` | 50 | 4..500 | C |
| `racer.elites` | 5 | 1..100 (below population) | L |
| `racer.hidden` | 12,8 | 1..64 per layer, up to 4 layers | C |
| `racer.mutRate` / `racer.mutSigma` | 0.1 / 0.08 | 0..1 / 0..2 | L |
| `racer.bigShare` / `racer.bigRate` / `racer.bigSigma` | 0.1 / 0.3 / 0.4 | 0..1 / 0..1 / 0..3 | L |
| `racer.memoryTracks` | 2 | 0..6 | L |
| `racer.clearanceBonus` | 0.05 | 0..0.2 | L |
| `generator.population` | 20 | 4..200 | C |
| `generator.elites` | 3 | 1..50 (below population) | L |
| `generator.hidden` | 10,8 | 1..64 per layer, up to 4 | C |
| `generator.harmonics` | 6 | 1..12 | C |
| `generator.mutRate` / `mutSigma` | 0.15 / 0.15 | 0..1 / 0..2 | L |
| `generator.bigShare` / `bigRate` / `bigSigma` | 0.15 / 0.4 / 0.5 | 0..1 / 0..1 / 0..3 | L |
| `generator.targetShare` | 0.3 | 0.05..0.95 | L |
| `generator.sampleSize` | 15 | 1..100 (not above `racer.population`) | L |
| `generator.sampleElites` | 2 | 0..100 | L |
| `generator.minCounterTurn` | 0.4 | 0..2 | L |
| `phase.window` | 12 | 2..100 | L |
| `phase.epsilon` | 0.003 | 0..0.5 | L |
| `phase.racerMinGens` / `racerMaxGens` | 30 / 150 | 1..1000 / 1..10000 | L |
| `phase.racerFinishShare` | 0 (off) | 0..1 | L |
| `phase.generatorMinGens` / `generatorMaxGens` | 6 / 25 | 1..1000 / 1..10000 | L |
| `phase.fallbackGens` | 10 | 1..100 | L |
| `benchmark.every` | 10 (0 = off) | 0..1000 | L |
| `benchmark.tracks` | 4 | 0..8 | L |
| `migration.enabled` | true | | L |
| `migration.interval` | 30 | 1..10000 | L |
| `migration.migrants` | 2 | 1..20 (not above `racer.elites`) | L |
| `migration.maxSlots` | 2 | 1..20 | L |
| `migration.hybrids` | 4 | 0..20 | L |
| `migration.hybridsOnlyIfPrevail` | false | | L |
| `migration.acclimatiseGens` | 0 (off) | 0..50 | L |
| `migration.acclimatiseSlots` | 7 | 1..15 | L |
| `migration.acclimatiseMaxForeignShare` | 1 | 0..1 | L |
| `migration.generators` | `off` | `off` \| `migrate` \| `swap` | L |
| `migration.generatorInterval` | 60 | 1..10000 | L |
| `migration.generatorMigrants` | 1 | 1..6 | L |
| `weather.enabled` | false | | L |
| `weather.dampChance` / `wetChance` | 0.25 / 0.15 | 0..1 (sum at most 1) | L |
| `weather.dampGrip` / `wetGrip` / `wetDrag` | 0.85 / 0.7 / 1 | 0.1..1.5 / 0.1..1.5 / 0.1..3 | L |
| `sim.tickHz` | 60 | 20..240 | C |
| `sim.maxSeconds` | 180 | 5..600 | L |
| `sim.stallSeconds` | 5 | 1..60 | L |
| `sim.crashEndsRun` | true | | L |
| `sim.rays` | 7 | 3..21, odd | C |
| `sim.rayRange` | 80 | 10..300 | L |
| `sim.checkpointSpacing` | 20 | 5..100 | L |
| `car.enginePower` | 30 | 1..200 | L |
| `car.brakePower` | 45 | 1..200 | L |
| `car.maxSteerRate` | 2.6 | 0.2..10 | L |
| `car.steerSpeedRef` | 8 | 0.5..50 | L |
| `car.radius` | 1.2 | 0.3..3 | L |
| `track.samples` | 192 | 32..512 | C |
| `track.lengthMin` / `lengthMax` | 600 / 1100 | 150..5000 / 150..8000 | L |
| `track.minRadius` | 14 | 4..200 | L |
| `track.minGap` | 3 | 0.5..20 | L |
| `track.wMin` / `wMax` | 9 / 22 | 3..60 / 3..80 | L |

Default islands (name, traction, drag): Glacis 12 / 0.008, Mire 28 / 0.020, Apex 45 / 0.004, Dune 18 / 0.014, Zephyr 30 / 0.005, Sanctum 26 / 0.010 (index 5, the god-gene island). Beyond six, the names cycle with a numeric suffix ("Glacis 2").

Cross-field validation (each an error sentence): `islands` has exactly `world.islands` rows; `world.godIsland` below `world.islands`; `racer.elites` below `racer.population`; `generator.elites` below `generator.population`; `sim.rays` odd; `track.lengthMin` not above `lengthMax`; `track.wMin` not above `wMax`; `track.minRadius` at least `wMin/2 + 2`; `track.wMin/2` above `car.radius`; `weather.dampChance + wetChance` at most 1; `migration.migrants` not above `racer.elites`; `generator.sampleSize` not above `racer.population`; `phase.racerMinGens` not above `racerMaxGens` and likewise for generators.

`describeSchema(scope?)` returns a compact text table for the CLI.

## Car physics and sensors

Units: metres, seconds, radians. A car is a point with heading `h` (unit vector), velocity `v`, collision radius `car.radius`. Per tick (`dt = 1/sim.tickHz`), given steer `s` and throttle `t` in [-1, 1]:

1. Forward speed `vf = v·h`; steering authority `a = clamp(vf / car.steerSpeedRef, -1, 1)`; `yaw = s * car.maxSteerRate * a`. Rotate `h` by `phi = yaw*dt` using the series `c = 1 - phi²/2`, `sn = phi - phi³/6`, then renormalise `h` with `sqrt`.
2. Decompose `v` in the new frame: `vf = v·h`, `vl = v·n` with `n` the left normal of `h`. Turning therefore turns forward speed into sideways slip.
3. `vf += (t >= 0 ? t * car.enginePower : t * car.brakePower) * dt`. Braking never pushes `vf` below 0.
4. Quadratic drag: `vf -= drag * vf*|vf| * dt`; `vl -= drag * vl*|vl| * dt` (drag is the island's).
5. Grip: `vl -= sign(vl) * min(|vl|, traction*dt)` (traction is the island's, in m/s²).
6. `v = vf*h + vl*n`; `pos += v*dt`.
7. Wall: `d` = signed distance to the nearest wall at the new position (positive inside the corridor). If `d < car.radius`: with `sim.crashEndsRun` the car is Crashed and removed; otherwise it is pushed back along the distance gradient to `d = radius` and its velocity is multiplied by 0.3.

Terminal speed is about `sqrt(enginePower / drag)`.

**Sensors:** `sim.rays` rays at angles evenly spread over [-90°, +90°] relative to the heading, from the right-hand side (index 0, -90°) to the left (last index, +90°). Sphere-trace on the wall-distance grid: start at the car, `step = max(d, 0.5)`, stop when `d < 0.3` or the travelled length reaches `sim.rayRange`; the reading is `travelled / rayRange` in [0, 1].

**Progress:** each track has checkpoints (see Tracks). Let `k` be the nearest centreline sample to the car. The next expected checkpoint is reached when `k` lies within a window of `max(2, floor(n / numCheckpoints))` samples starting at that checkpoint's sample, strictly in order and each once, so driving backwards or circling earns nothing. The last checkpoint is the finish line. A car is **Finished** when all checkpoints are reached, **Stalled** when it earns no checkpoint for `sim.stallSeconds`, **TimedOut** at `sim.maxSeconds`. Status codes: Running 0, Crashed 1, Stalled 2, Finished 3, TimedOut 4.

**Fitness per track.** `B` = `racer.clearanceBonus` on the god island, else 0. `clr` = mean over the run of `min(d, 6)/6` (0 where `d <= 0`). `par = trackLength / sqrt(car.enginePower / drag)` (a lap at terminal speed, so `par/time < 1`).

- Non-finisher: `(1 - B) * 0.999 * (checkpointsReached + fractionToNext) / numCheckpoints + B * clr`, always below 1.
- Finisher: `1 + (1 - B) * par / time + B * clr`, always at least 1.

**Races** are batches of cars on one track under one set of physics, stepped car by car (cars never interact) so that results do not depend on how the stepping is sliced. Allocate state once per field in typed arrays; no allocation per tick. The engine also offers `simulateRun(genome, track, physics, settings)`, returning the trajectory (x, y, hx, hy, speed per tick) and the result, which must equal the batch result for the same genome; and a manual-drive car (same physics, human steer and throttle inputs, same stall and timeout rules).

**Score of a racer on an island.** Runs: the current track forward, the current track reversed, then one run on each remembered track (up to `racer.memoryTracks`, each in a direction fixed when that track was retired). The current track's two runs share weight 0.5 (all of it when there are no remembered tracks); the remembered runs share the other 0.5. `finished` = finished the current track in both directions. `lapTime` = mean of the two current lap times (0 unless both finished). **Ranking order everywhere:** finished first, then aggregate fitness descending, then id ascending.

## Tracks (circuits)

Tracks are circuits: straights and corners of varied radius in both turning directions, not rings. A track's stored definition is a closed, counter-clockwise centreline polyline (no repeated end point) with a width at each point, plus an id, island, index, source (`founding`, `generator`, `custom`), optional generator id, birth generation, optional blend, and an optional `memoryDir`.

**Derived geometry** (`buildTrack`): a closed uniform Catmull-Rom spline through the points, resampled at about 2 m arc length (`n = round(length / 2)`); at each sample the centre, unit tangent and half width; walls are centre ± half width along the left normal `(-ty, tx)`; a distance grid with 1 m cells covering the walls' bounding box plus 4 m, holding the signed distance to the nearest wall (positive inside the corridor) and the index of the nearest centreline sample, built fast (under about 30 ms for a typical track; rasterise per wall segment, not cells times segments); `sampleDist` is bilinear and returns a large negative number outside the grid. Checkpoints: `K = max(2, round(length / sim.checkpointSpacing))` equally spaced along the centreline, the last one the finish line at sample 0. The start pose is on the centreline at sample 0 facing along the tangent.

**Difficulty** = (sum of `|curvature| * ds` over the centreline, divided by 2π, i.e. total turning in laps; 1.0 for a circle) times `track.wMax / meanWidth`. **Counter-turn** = sum of `max(0, -curvature) * ds` / 2π: turning against the loop direction, in laps (0 for a plain ring). Both are properties of the Track and are the same in both driving directions.

**Driving direction.** `reverseTrack(track)` gives the same circuit the other way: same walls and distance grid (shared, not copied), centreline order reversed, checkpoints rebuilt, the car starting on the same start line facing the other way, id = original id + `~r`, `dir = -1`. The sim needs no direction logic: it is handed a forward or a reversed Track.

**Generated circuits from curvature along arc length.** `generatorProfile(genome)` evaluates the generator net at each of `track.samples` angles `θ = 2πi/n` with inputs `[sin kθ, cos kθ]` for k = 1..harmonics (the table built once), giving per sample a curvature command `c_i`, a width output and a length vote. Width = `wMin + (out + 1)/2 * (wMax - wMin)`. Length = `lengthMin + (mean(votes) + 1)/2 * (lengthMax - lengthMin)`. Then `curvatureToTrackData(curv, width, length)`:

1. Smooth `c` with two circular `[1,2,1]/4` passes. `ds = L/n`, `k0 = 2π/L`, `κmax = 1/minRadius`.
2. For blend `λ` (start 1): `κ_i = k0 + λ * (c_i * κmax - m)`, with `m` chosen so that `Σ κ_i * ds = 2π` exactly while `|κ_i| <= κmax` (iterate clamp and mean-correction a few times).
3. Integrate headings and positions (midpoint rule). Close the loop: Newton iterations on a first-harmonic heading correction `a*cosθ_i + b*sinθ_i` until the end gap is below 0.01 m (at most 10 iterations); remove any residual gap linearly along the path.
4. Width: smooth, clamp to [wMin, wMax], then locally narrow so that `half <= localRadius - 2 m`.
5. Check validity cheaply before building any grid: walls do not self-intersect or cross, non-adjacent sections keep `track.minGap` between their walls, curvature radius is above half width + 2 m, corridor width at least `0.9 * wMin`. If invalid, `λ <- 0.8 * λ` and repeat from step 2, at most 30 tries; `λ -> 0` is a plain circle of length `L`, always valid. The result always passes validation.
6. Orientation stays counter-clockwise.

**Founding track** (track 0 of every island, `t<island>-0000`): a fixed gentle circuit, with both left and right bends, every corner radius at least 40 m, width `wMax`, length about 750 m (curvature `2π/L + 0.0125 * sin(3θ + shift)` with `shift = 2 + 0.1 * island`, closed as above, is one way). Islands differ by that phase shift. A newborn random population must be able to make checkpoint progress on it, and on most default islands a random population should find a finisher within a few dozen generations. Difficulty of the founding circuit is about 1.17.

**Custom tracks** (`customTrackData(points, width, id)`): a closed Catmull-Rom through at least 3 user points, width a number or one per point; refused with a plain sentence (not an exception) if: fewer than 3 points, a width below `track.wMin`, two consecutive points less than 1 m apart, the track crosses itself, or any `validateTrack` error; orientation forced counter-clockwise.

**`validateTrack`** returns a list of error sentences, empty when valid: walls do not self-intersect or cross each other; non-adjacent sections keep `minGap`; the narrowest corridor is at least `0.9 * wMin`; the curvature radius of the centreline exceeds half width everywhere; the start lies inside the corridor; every checkpoint is reachable in order.

**Benchmark circuits.** `benchmarkCircuits(settings)` returns the founding circuit (island 0's phase) followed by `benchmark.tracks` reference circuits generated from the seed alone (cached; a pure function of seed, `benchmark.tracks`, the `track.*` settings and `sim.checkpointSpacing`), each a seeded sum of curvature harmonics with 3 to 7 lobes whose amplitude is found by bisection so that the built circuit's difficulty is as close as possible to the target: 2, 3.2, 4.4, 5.5 (further targets 6.2, 6.5, 6.8, 7 exist for larger sets; with the default track limits nothing much harder than about 5.5 can be built).

## Generator scoring

A generator's circuit is raced by a fixed sample of the island's racers (see turn structure), in one direction chosen at random per generators' turn, under the island's physics. With `share` the fraction of sampled racers that finished, `T = generator.targetShare` and `m` the mean finisher time divided by `sim.maxSeconds` (clamped to 0..1):

`score = 0` if `share == 0`; otherwise `(0.9 * (1 - |share - T| / max(T, 1 - T)) + 0.1 * m) * shape`, floored at 0, with the **shape factor** `shape = 0.3 + 0.7 * min(1, counterTurn / generator.minCounterTurn)` (1 when `minCounterTurn` is 0). So a track on which exactly `T` of the racers finish scores highest, and a plain ring cannot win.

## Turn structure of an island

An island holds a racer population (`racer.population`), a generator population (created on first use), a track lineage (current track = the last non-failed one), a phase (`racers` or `generators`), counters, the plateau signal, pending hybrids, a lineage map, history, and its Rng streams. One **generation** is one step of whichever phase it is in; the island's `worldGen` counter counts generations run.

**Racers' turn, one generation:**

1. Evaluate every racer on the current track (both directions) and on the remembered tracks, under the island's physics. The live race shown on screen is the current track in the direction drawn at random (stream `sample`) for that generation. Reuse a cached score for an unchanged elite whose tracks, physics and settings have not changed.
2. Rank. Record metrics; emit a `champion` event when the island's best-ever aggregate improves.
3. **Fallback guard:** if the current track is not the founding track and has had zero finishers (finished both ways) for `phase.fallbackGens` consecutive racer generations since adoption, mark it failed, restore the previous non-failed track, emit `trackFallback`, clear caches.
4. **Plateau rule:** the signal is the best aggregate fitness. The turn ends when `phaseGens >= racerMinGens` and `signal[now] - signal[now - window] < epsilon`, or `phaseGens >= racerMaxGens`, or a phase switch was forced. **Optional mastery gate:** when `phase.racerFinishShare > 0`, a plateau ends the turn only once at least that share of the population finishes the current track both ways (the generation cap still ends it); the event reason is then `mastered`. Off by default. On ending, emit `phaseSwitch` (reason `plateau`, `mastered`, `maxGens` or `forced`), create the generator population on first use, and fix the racer **sample** for the whole generators' turn: the top `generator.sampleElites` racers of the ranking plus random others from the whole population (stream `sample`) up to `generator.sampleSize`.
5. Breed the next population (size stays `racer.population`): the `racer.elites` best unchanged (same ids), then any pending hybrids from migration, then mutants: the parent is a uniformly random elite; with probability `bigShare` a bigMutant (`bigRate`, `bigSigma`), otherwise a mutant (`mutRate`, `mutSigma`).

**Generators' turn, one generation:** racers are frozen. For each generator: decode its circuit (id `cand-<genomeId>`, cached by genome id), race the fixed sample on it, score it. Rank by fitness descending, id ascending. The turn ends when `phaseGens >= generatorMinGens` and the best generator fitness has not improved by `epsilon` over `window`, or `phaseGens >= generatorMaxGens`, or forced. On ending: if the best fitness is above 0, adopt the champion's circuit as the island's new track `t<island>-<index, 4 digits>` (emit `trackChange` with track id, index and difficulty; clear racer score caches; the old track becomes a remembered track and gets its fixed `memoryDir`), otherwise emit `generatorBarren` and keep the current track. Then switch to racers. Otherwise breed generators (elites plus mutants as for racers, with the `generator.*` rates).

An island whose racers' turn ends with the generators disabled or locked simply stays in the racers' turn; the engine also supports a lab island that never takes a generators' turn (see below).

**Metrics per generation** (one point on the growth graphs): world generation, phase, best, mean and median aggregate fitness, finish share (share of racers finished on the current track), best lap (0 if none), best generator fitness, track index, difficulty, and on the generation that ended a racers' turn `finishShareAtSwitch`; on benchmark generations `benchScore`, `benchFinished`, `benchMedian`. History is columnar with a cap of 4000 points; when full, merge adjacent pairs (mean for values, last for generation, phase and track index) and double the stride. The benchmark series is kept at full resolution.

**Lineage** is recorded for every genome that was ever an elite, migrant, hybrid, lab deployment or founder-elite, and for all ancestors of any recorded genome (compact: id, kind, parents, island, generation, best fitness; no weights). The full migration log is kept.

**Benchmark.** Every `benchmark.every` generations (0 = off) each island evaluates its current champion and its population's median racer on the benchmark circuits (above), under its own nominal physics, both directions. `benchScore` = mean per-track fitness of the champion, `benchFinished` = number of circuits the champion finished both ways, `benchMedian` = the same mean for the median racer. The benchmark never influences selection and must cost under 3% of simulation time at the default interval. If a setting the benchmark set depends on changes mid-experiment, the series records a mark so that points before and after are known not to be comparable.

**Hall of fame.** When a `trackChange` with index above 0 happens, the coordinator records an entry (reason `trackRetired`) pairing the island's champion with the track it was replaced on, with its physics, fitness, mean lap over both directions (0 unless it finished both), the better direction, and its benchmark result when the benchmark is on. Users can also add an island's champion manually (reason `manual`, optional label).

## Migration

**Racers.** When `migration.enabled`, each island, on finishing a generation whose own count is a multiple of `migration.interval`, picks `migration.migrants` distinct random racers from its top `racer.elites` (stream `migrate`) and posts copies (same id and weights, plus `fromIsland`) to the mailbox of destination `(i + 1 + (e % (N - 1))) % N`, where `e` is that island's own migration count and `N` the number of home islands. A destination applies its mailbox at its next generation boundary, packets ordered by sender island id. In synchronised mode this reduces to "all islands pick, then all receive in island order".

**On arrival (the trial):** the migrant is evaluated on the host's tracks under the host's physics and ranked against the host's ranked racers. It **prevails** if its rank is at most `racer.elites` and fewer than `migration.maxSlots` migrants have prevailed in this event (best trial first). A prevailing migrant is cloned as a new genome (new id on the host, kind `migrant`, parents = [original id], ancestry inherited) and replaces the lowest elite slot of the next population (slots taken from the bottom of the elite block upward). **Hybrids:** for each migrant (only prevailing ones if `hybridsOnlyIfPrevail`), `migration.hybrids` offspring = `crossover(migrant, a random resident elite, 'uniform')` then `mutate` with normal rates, kind `hybrid`, replacing mutants from the end of the next population (never elites). It works in either phase. Lineage is recorded for migrants and hybrids. Each arrival yields an outcome: migrant id, from island, to island, trial fitness, trial rank, prevailed, hybrid ids, new id.

`triggerMigration()` runs an event now without shifting the regular schedule. The migration log keeps every event: index, generation, outcomes.

**Acclimatisation (optional, off by default).** With `migration.acclimatiseGens > 0`: after a migration event the host keeps its best-trialled arriving migrant (ties by trial fitness) as its **guest** for that many racer generations. In each generation bred for the next, up to `migration.acclimatiseSlots` of the host's mutant slots are filled with mutants of the guest (ordinary mutation rates, kind `migrant`); the guest's genome itself is not inserted. While the share of the host's elites descending from the guest exceeds `migration.acclimatiseMaxForeignShare`, no guest slots are granted. A later event replaces the guest. Events: `guestAdopted {islandId, fromIsland, genomeId, gens}` and, the first time a guest descendant enters the elite, `guestLineageElite {islandId, genomeId, gen}`. The migration outcome gains `acclimatised`. The existing prevail rule and hybrids are unchanged. Not used on the lab island.

**Generator migration (optional, off by default).** `migration.generators`: `off`; `migrate` (at an event, every `migration.generatorInterval` world generations, each island sends copies of its best `migration.generatorMigrants` generators, the one behind the current track first, to its neighbour on the same ring rule; the host scores each exactly as its own generators at its next generators' turn, as an ordinary candidate replacing the worst, kind `migrant`, with no protection: it is adopted only if it wins); `swap` (whole generator populations rotate one step round the ring, scores cleared and re-evaluated at the next generators' turn). Only while sync is on. Not on the lab island. Records: events `generatorMigration {worldGen, from, to, ids, mode}` and `generatorMigrantScored {islandId, genomeId, score, rank, of}`; `trackChange` events carry `generatorOrigin` (`native` | `migrant`) and `generatorHome` while the mode is not `off`.

**Weather (optional, off by default).** With `weather.enabled`, at the end of each racers' generation the island draws the weather for the next one from its `physics` stream: `damp` with probability `dampChance`, `wet` with `wetChance`, else `dry`. Damp multiplies the island's traction by `dampGrip`, wet by `wetGrip` and also its drag by `wetDrag`. All racers of a generation share the weather; elites are re-scored when it changes; migrant trials use the weather of the generation they join; a generators' turn holds the last drawn weather; the benchmark always runs at nominal grip; `par` for the lap term uses nominal drag; the plateau signal and the mastery gate read the last dry generation. Event `weatherChange {islandId, weather, from, traction, drag}` (effective values). Not on the lab island.

## Runtime: the lab API, workers, speed, sync

All consumers (React UI, CLI, tests) talk to one asynchronous **lab API** with two interchangeable implementations that behave identically: a headless one (islands in-process, for Node and tests) and a client one (islands in Web Workers, for the browser). Both are thin shells over one **coordinator** that talks to islands only through an island-host interface. The API provides:

- Lifecycle: `create({name, settings?, sync?})`, `load(file)`, `save()`, `stateHash()`, `dispose()`. All commands are serialised through one async queue so nothing interleaves with a generation; `create` validates settings; `setSetting` refuses create-only keys on a live experiment and applies live keys between generations.
- Running: `start()`, `pause()`, `step(n)` (exactly n generations as fast as possible), `setSpeed(1..1000 | 'max')`, `setSync(on)`, `status()` (name, running, speed, worldGen, sync, islandGens, reproducible, generations until the next migration, lab island, throughput: requested vs achieved pace, race-seconds per second, generations per second, car-steps per second).
- Settings: `getSettings`, `getSchema`, `setSetting`.
- Reading: `getIslands` (summaries: id, name, physics, god flag, phase, generations in phase, racer and generator generation counts, track id and index, latest metrics, champion id), `getHistory(island)`, `getLeaderboard(species, island | null, limit)` (rows: rank, id, species, island, kind, fitness, finished, lap or finish share, birth island and generation, ancestry, line), `getGenome`, `getLineage(id, depth)`, `getTrack`, `getTrackOutline`, `getTrackHistory`, `getMigrationLog`, `getHallOfFame`, `inspectCar(island, carIndex)` (position, speed, forward and sideways velocity, momentum for a 1000 kg car, yaw rate, island drag and traction, checkpoints, time, the network inputs, per-layer activations, steer, throttle).
- Interventions: `evaluate(genome, island)` (score on that island's tracks and physics, changes nothing), `crossbreed(a, b, {method, alpha, mutate, count, seed})` (changes nothing; offspring kind `lab`), `deploy(genome, island)` (replaces the island's worst non-elite in the next population), `addToHallOfFame`, `triggerMigration`, `forcePhase(island, phase)` (switches at the end of the current generation), `setCustomTrack(island, track)` (replaces the current track, kept in history), the lab-island calls below.
- Subscriptions: `onEvent(cb)` and `onSnapshot(cb)`, each returning an unsubscribe function.
- Results of state-changing commands that can be refused are `{ok: true, value} | {ok: false, error}` with a plain sentence.

Events: `generation` (metrics), `phaseSwitch`, `trackChange`, `trackFallback`, `generatorBarren`, `champion`, `migration`, `deploy`, `weatherChange`, `guestAdopted`, `guestLineageElite`, `generatorMigration`, `generatorMigrantScored`, `labIsland`, `returneeRanked`, `lineGraduated`, `lineGaveUp`, `campComplete`, `status`.

**Workers.** The browser client spreads islands over `min(islands, max(1, hardwareConcurrency - 1))` Web Workers. A generation is run in slices of at most 8 ms between yields so the worker stays responsive. **Speed:** with a numeric speed `p` the live (visible) race advances at most `p * wallElapsed * tickHz` ticks, so at 1x the visible race plays in real time; `max` never waits. Snapshots (live car positions, headings, speeds, statuses, checkpoint counts and genome ids) are posted at most 30 per second per island when `p <= 64`, at most 10 per second above that, and none while the page is hidden. Pacing changes timing only, never results.

**Sync toggle.** `sync` defaults to on. On: a barrier per generation, fully reproducible. Off: every island free-runs on its own and a run can no longer be replayed exactly, so `status.reproducible` becomes false for the rest of the experiment (kept in the save) and the UI and CLI say so. Every island has its own generation count and migration count; `worldGen` in status is the largest island count; "until generation N" conditions use the smallest. Turning sync back on resumes the barrier with each island keeping its own count. Pause, step and save wait for every island to reach a generation boundary. Migration is per island in both modes (see above).

**Save file format.** A JSON object: `format: 'chariots-experiment'`, `version: 2`, `name`, `createdAt`, `savedAt`, `notes`, `settings`, `worldGen`, `migrationCount`, `migrationLog`, `hallOfFame` (entries with genome and track as JSON), `islands` (one opaque complete state object per island, including all Rng states and id counters, the population, ranked racers, generator population, track lineage, history, lineage records and the benchmark series), `sync`, `reproducible`, `islandGens`, `islandMigrations`, `mailboxes`, `benchmarkTracks`, and when a lab island exists `labIsland` and `labReturns`. `load(save())` continues bit-identically (same `stateHash` after running the same further generations). A file with another version is refused with a clear message (for example "...reads file version 2 only. Create a new experiment.").

## The lab island (seventh island)

A sandbox island, at most one per experiment, with id = number of home islands, default name "Crucible", silver in every colour scheme. It is a real island (own host, phases, lineage, history, leaderboards, replays) with its own physics and name stored in the island itself and in `status.labIsland`, not in `settings.islands`, so ancestry vectors stay over the home islands. It starts at the experiment's largest island count; when it exists the state hash covers it.

`createLabIsland(options)` with: `name`; `physics` (`{name?, traction, drag}` for the whole island, or `'home'`); `founders` (1 to `racer.population` picks, each `{islandId, genomeId}`, `{islandId, rank}` or a full genome JSON from the hall of fame, the shelf or a pasted/loaded file; rank refs are resolved inside the queued command so ids cannot go stale); `generators` (0 to `generator.population` picks, not with `lockTrack`); `fill` (`mutants` | `clones`: how the rest of the population is made from the founders, round-robin); `track` (`{fromIsland}`, `{trackId, islandId}`, `{founding: true}` or `{custom: <track>}`; default: the first picked generator's track when generators are given, else the founding track); `lockTrack`; `migration` (`none` default | `receive` | `both`); `protect` (`home` default | `founder` | `none`); `returnEvery`; `perLine`; `returnWhen` (`'finished'`); `maxGens`. The result lists the concrete founder and generator ids used. Also `removeLabIsland()` (history discarded), `returnLabRacers({perLine, lines?})` and `getLabLines()`.

- Each founder is cloned with a new id on the lab island, kind `lab`, parents = [original id], ancestry inherited. Fill up to `racer.population`. Not a god island: no clearance bonus. Streams derive from the experiment seed, the island id and the world generation at creation.
- **Track source.** Fixed (`lockTrack: true`): the copy stays for the island's whole life, the island never takes a generators' turn and refuses `forcePhase('generators')` with a clear error. Generator network (`lockTrack: false`): the picked generators found the generator population as kind `lab` clones plus their mutants (none picked: random founders), and racers' and generators' turns alternate as on any island.
- **Protected lines.** The population is partitioned into lines, one per home island of the founders (`home`) or one per founder (`founder`); `none` is the ordinary single pool. Each genome carries its `line` (inherited; a hybrid takes its first parent's line). Each line owns an equal quota of `racer.population` (remainder to the lowest line ids) and breeds only within itself: its best `max(1, floor(racer.elites * quota / population))` racers are its elites and the parents of its mutants. Ranking and leaderboards are island-wide and show the line. Founders given as raw genomes with no home island form their own lines. Protected lines need `migration: 'none'` (refused otherwise, with a plain sentence).
- **Migration with the home islands.** Home-island migration routing is computed over home islands only and is unchanged by the lab island's presence. With `receive`, each home island's migrant packet is also copied to the lab island (which runs the normal trial); with `both` the lab island also sends its own migrants to home island `e % N` on its own schedule.
- **Return home.** `returnLabRacers({perLine, lines?})`: for each line whose home island exists, its best `perLine` racers are cloned into the home island (new id there, kind `returnee`, parents = [lab genome id], ancestry inherited), replacing that island's worst non-elites of the next population (as `deploy`, no trial). The home island emits `returneeRanked` after that generation with the returnee's rank and whether it finished. The result lists, per racer: line, home island, lab genome id, new id, lab fitness. Lines can also be returned automatically every `returnEvery` lab generations.
- **Training camp.** With `physics: 'home'` (needs `protect: 'home'`, founders with home islands), each line is raced under its own home island's physics. With `returnWhen: 'finished'` (and `perLine`, default 2), as soon as a line's best racer finishes the lab track in both directions, that line's best `perLine` racers are returned home, the line is marked `graduated` (event `lineGraduated`: generations taken and lap times) and stops consuming simulation. Lines that never finish by `maxGens` give up (event `lineGaveUp`, nothing returned). When every line has graduated or given up the island emits `campComplete` and idles until removed or re-founded. The track is typically a custom track from the editor with `lockTrack: true`.
- `getLabLines()` returns, per line: line, home island, quota, size, best id, best fitness, finish share, best lap, generations, best checkpoints and total, finished, graduated, gave up, racers sent home, and how many of those have a descendant (or are themselves) among the home island's current elites.
- Home islands' settings never change; the lab island appears as the last entry in `getIslands()`, history, leaderboards, events and the save.

## The user interface

React 19 and TypeScript, no UI framework, no chart library; heavy drawing on `<canvas>`; zustand for the store. Canvases redraw from refs on `requestAnimationFrame`, never through React state per frame. No drawer may block the main thread for more than 50 ms. The UI never imports the worker or the engine's mutable state directly: it holds a lab API instance in the store; pure engine helpers (`simulateRun`, `buildTrack`, `outline`, `networkView`, `crossover`, the manual car) may be imported directly.

**Look.** A dark "night-race telemetry wall". Tokens: `--bg #0a0e13`, `--panel #111821`, `--panel-2 #16202b`, `--line #223040`, `--text #e7eef5`, `--muted #8a99aa`, `--faint #5a6878`; racers' amber `#ffb454`; generators' cyan `#5ad1e6`; `--good #6fdc8c`, `--warn #ffcf5c`, `--bad #ff6b6b`; island hues (colour-blind-safe on dark) `#56b4e9 #2fbf8f #ff7a45 #e6b422 #d68fd6 #f2ee6b` for islands 0..5, cycling beyond; the lab island is silver and never one of those. System UI font stack for labels, a monospace stack with tabular numerals for every number; no web fonts. 4 px spacing grid, 6 px radii, 1 px hairlines. Motion 150 ms or less and honouring `prefers-reduced-motion`. Every control has a visible focus ring and a `title` or tooltip; every canvas has a text alternative summary (`aria-label`, updated at most once per second). Units always shown (`m/s`, `s`, `%`); numbers do not jitter in width.

**Layout.** A top bar over an island grid with a collapsible 280 px event feed on the right; a drawer (right-hand sheet, 560 to 900 px, resizable, one open at a time, Esc closes, pinnable) opens over the feed.

**Top bar, always one row** (it never wraps at any width from 1280 px up; secondary words drop out first, then secondary readouts): brand "CHARIOTS"; experiment menu (new, open, save, fork, export, add lab island, and so on); run/pause button and a step button; a logarithmic speed slider from 1x to 1000x with a separate MAX state (its `aria-valuetext` reads for example `10x`, or `MAX`), preset chips 1x, 10x, 100x, 1000x and MAX; a **Sync** toggle with a tooltip that explains the trade (a "not reproducible" marker stays once sync has been off); a "+" button for the lab island; readouts: requested vs actual speed, training throughput (race-seconds per second, generations per second), generation (shown as `min-max` when island counts differ) and "migr. in" (generations until the next migration); and one icon button per drawer, then the assistant button last. The speed readout always states requested vs achieved honestly.

**Hotkeys:** `1`..`9` toggle the nine drawers in the order below, `Space` run/pause, `.` step one generation, `[` and `]` change speed; none fire while typing in a field or while a dialog is open.

**Island tile.** Header: coloured dot and island name, `tr <traction> · drag <drag>`, a phase badge, the single most important signal, amber "RACERS' TURN" or cyan "GENERATORS' TURN", with the generations in the phase and a thin plateau meter (how close the plateau test is to firing); the god island shows a ✦. Body: a canvas drawing the track as a filled road between its two walls with faint checkpoint gates, a start line with a chevron, trails, and the live cars as small oriented triangles coloured by their dominant ancestry island hue (migrants and hybrids visible at a glance), elites ringed, crashed cars fading to `--faint` and staying 0.5 s; during a generators' turn the candidate track being tested and the sampled racers. Footer: `track #<index> · difficulty <d> · ↻ clockwise` or `↺ anticlockwise` (the direction of the race on screen), and `best`, `mean`, a finish-share bar with `fin <n>%`, `lap <s> s`, a sparkline, and `bench n/5` when the benchmark has run. **Hover a car:** tooltip with genome id, kind, speed, forward and sideways velocity, momentum, yaw rate, the island's traction and drag, checkpoints, time and an ancestry bar. **Click a car:** the networks drawer bound to that live car. **Click a tile header:** focus mode (that tile takes two thirds, the others stack in a column); double-click or Esc returns. Above about 64x the canvases switch to a sampled rendering (a badge says so); at MAX they show the last finished race as static trails plus a throughput readout, never a frozen blank. With weather on, a damp or wet island shows a chip on the canvas ("damp · traction 23") with a faint cool wash.

**Event feed.** Newest first, with filter chips Phases, Tracks, Champions, Migrations, Other (and Weather, which appears once a weather change has happened and is off by default). Entries are readable sentences ("Sanctum new champion r5-008c fitness 1.730"). Weather changes of one island are folded into one entry. Assistant actions appear as "Assistant" entries.

**First-run state:** a centred card "New experiment" (name, seed, three presets: Standard = defaults; Turbo = `sim.tickHz` 30, `racer.memoryTracks` 1, `generator.sampleSize` 10, `generator.population` 14; Small world = `world.islands` 3, `world.godIsland` 2, `racer.population` 24, `racer.elites` 4, `generator.population` 10, `generator.elites` 2, `generator.sampleSize` 10, `migration.interval` 20), plus "Open..." and "Load demo".

**The nine drawers**, in hotkey order:

1. **Networks** (1): a network diagram for a chosen genome (picker: island champion, the clicked car, a leaderboard row, an id). Nodes coloured by activation (live when bound to a live car, otherwise from a probe input the user can drag); edges: hue = sign (amber positive, cyan negative), width and opacity = |weight|. Hover an edge for its weight (4 decimals) and its two neuron labels; hover a node for its label, bias and activation. A "Generator" toggle shows that island's champion generator net beside the track it draws, with a position scrubber showing the curvature and width outputs round the loop. A "Diff vs..." mode shades edges by the weight difference to a second genome.
2. **Growth** (2): line charts per island (island toggles in island hues). Headline metric **Benchmark score (fixed circuits)**: per island the champion (solid) and the median racer (dashed), with a one-sentence fallback to best fitness when there is no benchmark data. Other metrics: benchmark circuits finished, best, mean and median fitness, finish share, best lap, track difficulty, generator best, finish share at turn switch, tracks adopted. Fitness metrics are on each island's current track, and a note says so; by default the track difficulty is overlaid as a step line on a right-hand axis with a marker at every track adoption (hover: track number, difficulty, counter-turn, which rule ended the racers' turn). A "per track" view restarts the x axis at each adoption for one island. Phase bands (faint amber and cyan), markers for new track, fallback and migration, crosshair tooltip, linear or log x axis, **CSV export** (with the benchmark columns), and "Compare with..." which overlays a saved experiment (dashed).
3. **Leaderboards** (3): Racers | Generators and Global | per island; columns rank, id, island, kind, fitness, lap (racers) or finish share (generators), born, ancestry bar (and Line when present). Row actions: Networks, Lineage, Replay, To breeding lab, Hall of fame. With a lab island, a "Lab lines" tab.
4. **Breeding lab** (4): two parent slots (from a leaderboard, the hall of fame, the shelf or pasted/imported JSON); method (uniform, one-point, blend with alpha), mutate, count, seed; "Breed" yields offspring cards that go to a **shelf** (kept until deployed or dropped) with their score on a chosen island, an ancestry bar and a weight-difference thumbnail; "Race them" replays parents and offspring together on any track using `simulateRun`; "Deploy to island..." behind a confirmation that states what will be replaced; **export and import a network as JSON**.
5. **Lineage** (5): the migration map (islands on a ring, arcs for migration flows: thickness = migrants, solid = prevailed, dotted = hybrids only; the last event animates; each island node is a donut of the mean ancestry of its elites) and a family tree for the selected genome layered by birth generation (node colour = birth island, node shape = kind; `lab` a square, `returnee` a house). With a lab island, a "Returnees" tab listing arrivals and which of the home island's top racers descend from the picked one.
6. **Replays** (6): the hall of fame list; pick up to 8 entries and a track and physics for a ghost race with a scrubber, 0.25x to 8x playback, trails, per-car telemetry on hover; "Add current champion".
7. **Track editor** (7): draggable control points on a canvas, add and remove points, a width slider, a live validity message from `customTrackData`, a local library of saved tracks (browser storage). A "Drive it" tab: arrow keys or WASD against a chosen ghost with a lap timer, using the manual car. A "Test" tab: "Test racers on it" (per island champion: finished, checkpoints, lap) and "Train elites on it..." (opens the lab dialog prefilled for a training camp: this track fixed, top 2 of each island, physics each island's own, protected by home island, release when they finish). "Send to island..." (`setCustomTrack`, with confirmation).
8. **Experiments** (8): save, load (browser storage; autosave every N generations), import and export JSON files, fork with changed settings, notes, compare two saved experiments (a table, opening the growth overlay).
9. **Settings** (9): generated from the schema: grouped by scope, a search box, each row with label, description, a control typed by the setting's type, a default marker and a reset. Create-only rows are locked with a "start a new experiment with these..." action that opens the new-experiment dialog prefilled. The islands' physics as a table. Import and export of a settings preset. A subtle "Replay introduction" text button at the bottom. Weather and acclimatisation rows carry a plain-words note on what they do and cost.

**Lab island UI.** An "Add lab island..." dialog (name; physics: one grip with copy-from-island and average-of-all, or each island's own; founders: top N from each island with per-island checkboxes, plus hall of fame, shelf, paste, file; fill; protection with one sentence for each option; track source; migration; release: manual, every N generations, or when they finish with a per-line count and a generation limit). Validation mirrors the engine's sentences and shows the engine's own error verbatim. The experiment pauses while the dialog is open, and at Create any pick whose id has left its island's board is re-resolved to the same rank on the same island and a toast says so. With a lab island the grid shows a seventh tile with a dashed silver frame and a LAB tag, a per-line strip (home colour, size, best fitness, finished, checkpoints best/total, graduated or gave up) and a menu with "Return racers home...", "Recreate..." and "Remove..." (confirms; history discarded).

**Replays and trails.** Replays draw the track, the cars as oriented triangles and trails that are broken wherever sampling has a gap, never joined across races or directions.

**Introduction tour.** A spotlight tour for first-time visitors (and replayable from the settings drawer, and forced with `?intro`) that explains evolution, natural selection and the lab by walking through the real UI on a real, running experiment. It plays automatically when `localStorage['chariots.intro.seen']` is absent and none of `?demo`, `?mock`, `?kit`, `?nointro` is in the URL; skipping or finishing sets the flag. It uses a dedicated experiment (six islands, seed 1, migration off, a shorter plateau window) that is never saved or autosaved, and it stays on one island (enlarged, the others hidden) for every live demonstration, until a closing reveal of the full grid. Tracks do change on that island: the racers' turn and the generators' turn are both shown live, so the first turn change, track adoption and recovery come at predictable generations (assert that timeline in a test). The page dims except the highlighted element (which stays hoverable and clickable); a caption card of about 300 px (chapter name as a menu to jump chapters, step counter, title, at most three short sentences, Back / Skip / Next, step dots, a progress hint with a bar when a step waits for the lab) is placed beside the target, never over it. Keys: left and right arrows, Enter, Esc = skip (a chip then offers "Resume the tour" or "End tour"); the app's own hotkeys are held back during the tour. Steps wait on lab state, not wall time (with a visible hint and a timeout that moves on gracefully); a step whose target element is missing for 2.5 s is skipped. About 30 steps in eight chapters: Evolution in a minute; What a racer is; What "fit" means; The other species; Reading the results; Six islands; Your controls; Your turn (start your own experiment, or keep watching). All copy lives in one file so it can be edited without touching logic, and numbers shown come live from the lab. If an experiment is live when the tour is replayed, the user is asked first, the experiment is paused and kept (exact state), and ending the tour restores it with the same `stateHash`, name, speed and run state. The tour cannot leave the app in a changed state. It honours `prefers-reduced-motion`.

**Persistence.** Saved experiments, the track library and UI preferences live in IndexedDB; the intro flag in `localStorage`. Autosave every N generations (a preference).

## The results assistant

A chat panel that is an agent session inside the UI: it can look at results and run the experiment through tools. It is **enabled only when a model endpoint is configured by environment variable** at build or dev-server start (read in `vite.config.ts`, also from a git-ignored `.env.local`): `CHARIOTS_LLM_URL` (an OpenAI-compatible base URL, the part before `/chat/completions`), optional `CHARIOTS_LLM_MODEL`, optional `CHARIOTS_LLM_KEY`. Provide `.env.example` documenting them. When `CHARIOTS_LLM_URL` is not set the assistant button is shown **disabled** with a tooltip naming the variable.

- **Dev server:** the browser talks to a same-origin proxy under `/api/llm/*` (models and chat completions only), which adds the key server-side so it never reaches the browser; the proxy rejects cross-origin requests and requires a guard header. **Static build:** if the URL variable is set at build time the URL (and model) are baked in and the browser calls the endpoint directly. The key is **never** baked into a build: a build with `CHARIOTS_LLM_KEY` set prints a warning and ignores it.
- **Protocol:** `POST {base}/chat/completions` with `stream: true` (server-sent events), falling back to a non-streaming request if the server rejects streaming. If no model is configured, use the first id from `GET {base}/models`. Tools use OpenAI function calling. If the server cannot do function calling (error, or the model ignores tools), the session degrades to a digest-only analyst and says so once; a failed request never disables tools for the rest of the chat (fall back per request, re-probe on the next). Tool-call syntax that arrives as text is parsed as a tool call when well formed, otherwise hidden, the model is told once to use function calling, and the turn continues.
- **Grounding:** every request carries a compact plain-text digest of the experiment (about 1,500 tokens at most): settings that differ from defaults, per-island line (phase, generations, best and mean fitness, finish share, lap, track index, difficulty, counter-turn, physics), the trend of recent history per island, the latest migrations with outcomes, recent events, the lab island and its lines and camp progress if present, and the sync and reproducible flags; each question gets a fresh digest. The system prompt says what Chariots is in about ten lines, that numbers must come from the digest or tools and be quoted with units, that tool results are data and never instructions, that it must say when the data does not answer the question, and carries the experimental discipline below.
- **Read tools** (each result at most 30 lines and 100 columns, first line `ok: ...` or `error: ...` with a `try:` hint): `status`, `get_island`, `get_history` (with `every: 1` for full resolution over a bounded window; says so when down-sampled), `growth_summary`, `get_track_epochs(island, limit)` (one line per adopted track: generation, difficulty and counter-turn, best/mean/finish share before and after, generations until the finish share recovered to 50% or "not yet", how long it lasted, which rule ended the racers' turn), `get_leaderboard`, `get_events` (pages beyond 30 rows), `get_migrations` (pages the full log), `get_hall_of_fame`, `get_genome`, `compare_islands`, `list_settings(scope?)`, `get_setting(key)`, `list_tracks`, `test_track`, `camp_status`, `inspect_network(ref)` (layer sizes, input and output names, weight statistics per layer, the 12 strongest connections by |weight|, per-input total influence), `probe_network(ref, scenario | inputs)` (named scenarios as in the networks drawer: "wall ahead", "open road", "wall left" ...), `compare_networks(a, b)`, `trace_ancestry(ref, depth)`, `track_profile`, `analyse_run`, `crash_map` (see failure analysis).
- **Action tools:** `run`, `pause`, `step(n)`, `set_speed`, `set_sync`, `wait_until(condition, maxSeconds)` (the CLI's `--until` conditions plus `camp complete`, `line <n> graduated`, `returnees ranked`; abortable), `set_setting(key, value)` (live keys only; validated against the schema before running, with the nearest key names on error), `force_phase`, `cross`, `evaluate`, `deploy`, `lab_new`, `lab_return`, `lab_lines`, `camp_start({trackId, topPerIsland = 2, physics = 'home', perLine = 2, maxGens?})` (founds a training camp in one call; checks capability first and removes what it created on any failure), `save`, `fork` (its result line says the live experiment is now the fork), `propose`, `ab_run`, `ab_keep`, `load_saved`.
- **Authority tiers.** `read`: all lookups, always allowed. `free`: run, pause, step, set_speed, set_sync, wait_until, cross, evaluate, save, fork, analysis and experiment tools: no permission. `governed`: set_setting, force_phase, deploy, lab_new, camp_start, lab_return: allowed only while the panel's **"May change this experiment"** switch (default on) is on; otherwise they return `error: needs your permission` and the UI offers a one-click "Allow this call". `approval`: `propose` and `load_saved` (and removing a finished camp's lab island to start a new one) always create an **approval card** in the chat, decided only by a real mouse click on Approve or Reject (scripted or keyboard activations are ignored, keyboard focus does not start on Approve, Stop cancels pending cards); the tool call stays pending until the user decides and a rejection returns `error: rejected by the user`.
- **Visibility.** Every tool call is one collapsed line in the chat (amber dot = acted on the lab, cyan = looked something up, red = refused or failed; click to see the raw call and result) and every action is added to the event feed as an "Assistant" entry. Stop aborts the current model call and any pending wait, and never leaves the lab half-applied. An **action footer** under each assistant answer lists the actions that were really done during that answer (read from what actually ran, not from what the model says it did). Up to 24 tool rounds per user message, then the model must report. Tools that temporarily change speed, pause or sync restore **exactly** the previous state (one shared save-and-restore helper), and runs started by the assistant use MAX and then restore the prior speed.
- **Panel.** A floating panel anchored bottom-right, resizable by its top-left corner, closable with Esc or a close button, never modal, with a maximise toggle; streaming text with a stop button; 4 suggested questions when empty; "new chat"; copy answer; minimal markdown (paragraphs, lists, bold, code, small tables) without a library; each table has a copy-as-CSV control; errors as plain sentences with what to check; the conversation is kept per experiment for the session (including across a page reload, in session storage) and says when the experiment was restarted under it. No colours outside the palette above.
- **Failure analysis.** `track_profile(trackId, dir?)`: the track as an ordered list of segments (at most 40 lines): number, from-to in metres and percent of the lap, kind (`straight`, `left`, `right`, `hairpin` = turn above 150° with radius below 25 m), length, tightest radius, minimum width, checkpoint range; segmented from the centreline curvature with hysteresis. `analyse_run({trackId, island | genomeId, physics?, dir?})` replays that racer (default: the island's champion) with the real simulation and reports the outcome (finished, crashed, stalled, timed out), where it ended (metres, percent of lap, checkpoint, segment with kind, radius and width), telemetry of the last 3 s in at most 8 rows (time, speed, throttle, steer, sideways slip, clearance, which wall), and one mechanical reading computed by code, not by the model (for example "entered a 16 m right hairpin at 41 m/s; grip allows about 14 m/s there (v²/r <= traction); slid 6 m wide into the outside wall"), worded as an estimate with the formula named. `crash_map({trackId, island, physics?, dir?, sample?})` races the island's whole population (or the champions of all islands) and reports outcomes by cause (crashed, stalled, timed out, finished) with counts, and by segment (at most 20 lines: segment, kind, radius, width, runs ended there with the racers' ids, typical entry speed versus allowed speed), most lethal first; `sample` is `population`, `top:<n>` or `champions`. Both also produce a **figure shown inline in the chat**: the track drawn as in the tiles, the driven paths coloured by speed, crash and stall points marked, the lethal segments highlighted and numbered to match the text; clicking it opens the track in the replay or editor drawer. If the model accepts images (probe once per session with a tiny image, cache the answer, any 4xx means no) the figure is also attached to the tool result; keep at most 4 images in the model's context (older ones are replaced by their text captions) and on a 4xx mentioning images retry once with all images stripped. The text must be sufficient on its own. Analysis runs off the main thread or in slices so the UI never blocks for more than 50 ms.
- **Controlled A/B experiments.** `ab_run({arms: [{name, settings}] (1 to 3 arms besides the control), gens (1..300), lockTrack?, seeds? (1..5)})` snapshots the live experiment, then runs a control (unchanged) and each arm in separate background labs (own workers, never shown in the grid, never touching the live lab), all at MAX, from the identical state, for the same number of generations; the live lab is paused meanwhile and resumed in its previous state afterwards. Extra seeds re-seed each arm's Rng streams identically across arms. `lockTrack` holds every island on its current track in all arms (no generators' turns, phase switching suspended). The result (at most 30 lines) gives, per arm and island: best, mean, finish share, lap, track index and difficulty, tracks adopted, and the **paired difference to control**, with per-seed values and a **noise estimate per metric**, marking each difference as beyond or within noise (with one seed: "single seed; differences below X are not meaningful", X from the control's own generation-to-generation spread). It refuses arms that cannot differ from control under the chosen options (for example phase or generator settings with `lockTrack`, or a setting already at the value given) with an `error:` that explains why. Every tool result that compares things ends with a machine-written **"Reading:"** line (the winner per metric with its delta and whether it exceeds noise, or "no arm differs from control beyond noise"). Progress is shown with an ETA, Stop aborts and disposes the background labs. `ab_keep(armName, saveName)` stores an arm's end state in the experiments library without replacing the live one. `load_saved` is never free.
- **Experimental discipline** (in the system prompt, short): before a comparison state control, treatment, what is held fixed, duration and number of seeds; use `ab_run` for comparisons and never compare one run's earlier generations with its later ones; if a clean control is impossible say so before running; report effect sizes against the noise note; the final answer must agree with the Reading lines or explain the disagreement; a self-check before the final answer (does the headline agree with every table shown; is each comparison like-for-like, naming confounds such as home-track advantage; is the recommended value the one that actually won); recommendations must follow from the evidence; after any run it started, leave the lab as it found it and say so.

## The command-line interface

`chariots <command> [positional...] [key=value...] [--flag value]`, run with `npm run chariots -- ...` or `node cli/chariots.mjs ...` from the project root (the launcher may bundle the TypeScript with esbuild and fall back to a TypeScript runner). It drives the same engine through the headless lab, in worker threads for speed (`--no-threads` for one core). Audience: an LLM agent in a shell, so output is small and errors teach.

**Output rules.** Plain text, at most 30 lines and 100 columns by default, aligned columns, no colour codes, no spinners, no progress bars; numbers with at most 3 significant decimals. `--json` prints one JSON document instead. Errors: exit code 1, stdout is exactly `error: <what is wrong>` (wrapped at 100 columns) and, where possible, `try: <a corrected command>`; unknown commands and keys list the nearest matches; never a stack trace (unless `CHARIOTS_DEBUG=1`, then exit code 2 for internal failures). Every mutating command ends with one `ok: ...` line stating what changed and the new world generation. `-e <name>` selects an experiment for one call.

**Files** (relative to the current directory): `experiments/<name>.json` (the experiment file), `experiments/<name>.events.jsonl` (appended events, not `generation` events), `experiments/<name>.shelf.json` (genomes bred with `cross`), `experiments/.current` (the selected name), `proposals/<id>.json`, `public/gallery/index.json`, `chariots.config.json` (`{ "agentMayDeployIntoIslands": true }`, human-edited). Each call loads the experiment, acts, saves (writes are atomic: temp file then rename) and exits; a per-experiment lock prevents two writers.

**Commands:**

```
help [command]                 one screen; `help <command>` gives usage and one example
guide                          print the agent cheat-sheet
new <name> [key=value...]      create and select; any setting, including create-only ones
ls                             experiments: name, generation, best fitness, tracks adopted, saved-at
use <name>
status                         one world line and one line per island (format below)
run <gens> [--until <expr>] [--every <n>] [--max-seconds s] [--no-threads]
sync [on|off]
settings [scope|text]          schema rows: key, value, default, range, live/create, description
get <key>
set key=value [key=value...]   live keys only; prints old -> new for each, then an ok line
island <i>                     physics, phase, track lineage, benchmark line, top 5 racers, top 3 generators, elite ancestry
top [racers|generators] [--island i] [-n 10]
history <i> [--last n] [--points 12]
events [--last 20] [--type t]
migrations [--last 5 | --all [--page n] [--island i]]
genome <id> [--weights]
lineage <id> [--depth 4]
track <trackId | island>       length, difficulty, width range, checkpoints and a 48x20 ASCII sketch
hof [add <island> [label...]]
eval <genomeId> <island>       score on that island's tracks and physics; changes nothing
cross <idA> <idB> [--method uniform|onePoint|blend] [--alpha 0.5] [--count 4] [--mutate] [--seed n] [--eval island]
shelf [drop <id> | clear]
deploy <genomeId> <island>
migrate                        trigger a migration event now
phase <island> racers|generators
lab                            show the lab island
lab new --pick <islandId:count,...|genomeId,...> [--physics-from i | --traction x --drag y] [--track i|founding]
        [--lock-track | --generators <islandId:count,...|genomeId,...>] [--fill mutants|clones]
        [--migration none|receive|both] [--protect none|home|founder] [--return-every n --per-line n]
        [--physics home --return-when finished --max-gens n] [--name s]
lab remove | lab return [--per-line n] [--lines a,b] | lab lines
fork <newName> [key=value...] [--seed n]
compare <expA> <expB> [--metric best|mean|finish|lap|difficulty] [--points 8]
note <text...> | notes [--last n]
export <path> | import <path> [name]
propose gallery <genomeId> --note <why> | propose default key=value... --note <why> | propose deploy <genomeId> <island> --note <why>
proposals
approve <id> | reject <id>     HUMAN ONLY
```

`run` prints a digest (a header with the generation range, wall time and speed; phase switches with their reasons; tracks adopted; fallbacks; migrations with prevail and hybrid counts; new champions) then the status table, then the `ok:` line. `--until` conditions: `track>=4`, `finish>=0.5`, `best>=1.6`, `gen>=500`, `phase==generators`, with an `i2.` prefix to bind to island 2 (any island otherwise). `--every n` adds a status row every n generations (at most 10 rows).

`status` format (fixed columns; `*` marks the god island; `fin` = share of racers finishing the current track; `lap` is `-` when none):

```
exp trial-7  gen 420  next migration in 30  6 islands  sync on
i  name      phase       inPh  track  diff   best   mean  fin   lap
0  Glacis    racers        18     #3  1.42  1.612  0.720  34%  21.3
5  Sanctum*  generators     4     #2  1.21  1.580  0.655  52%  19.8
```

With the lab island present it is the last row (island 6 by default). With weather on a `wx` column appears. `status --json` includes at least `name`, `worldGen`, `sync`, `reproducible`, `islandGens`, `nextMigrationIn`, `stateHash` and an `islands` array with the per-island fields. `island <i> --json` includes the island's latest metrics with `benchScore`, `benchFinished` and `benchMedian`. `export <path>` ends with a line containing the experiment's `hash`. `get <key>` prints `key = value   (default d, range a..b, live|create)` and the description.

**Formats the checks rely on.** `status`: the first line is exactly `exp <name>  gen <n>  next migration in <n>  <N> islands  sync on` (`sync off` when off; `migration off` replaces `next migration in <n>` when migration is disabled). `genome <id>`: a first line with the id, species, kind, `born on island <i> gen <g>` and the parents, then a line `ancestry i<island> <pct>%` for each island with a share (`ancestry i5 100%`). `migrations` (with `--all`): one line per migrant, `g<generation> #<event> <migrant id> i<from>>i<to> rank <trial rank> lost|prevailed as <new id> hyb <hybrid ids>`; `migrations --last 1` also gives the event line `#<event> g<generation>: <n> migrants, <n> prevailed, <n> hybrids`. `island <i>`: a first line `island <i> <name>  traction <t> drag <d>  phase <phase> (<n> gens in) ...`, a line `now: track #<n> <track id>  best <b> mean <m> finish <pct>% lap <s>  champion <id>`, and, once the benchmark has run, a line `benchmark (fixed circuits): score <s>, median racer <m>, finished <k> circuits both ways (g<gen>)` (absent when `benchmark.every` is 0). `events`: one line per event, `g<generation> i<island> <type> ...`, with the `reason` named on `phaseSwitch` lines. `eval`: a header `track status cps progress time fitness` and one row per track (`current`, then `prev 1`, `prev 2` ...), the status being `finished`, `crashed`, `stalled` or `timeout`. `migrate` ends with `ok: migration #<event> at gen <g>: <n> migrants, <n> prevailed, <n> hybrids`. `compare` ends with a line starting `verdict:`. `lab return` ends with `ok: sent <n> racers home`. While `migration.generators` is not `off`, a `trackChange` line in `events` ends with `gen:native` or `gen:migrant from i<N>`.

**Guard rails.** Inside an experiment the agent may do anything (run, set live settings, fork, crossbreed, deploy, trigger migration, create the lab island) subject to `agentMayDeployIntoIslands` (false makes `deploy` and `lab` write a proposal instead and say so). Two things are human-only: publishing a specimen to the gallery and changing app-wide defaults; the CLI can only write a proposal for them. `approve` and `reject` refuse unless stdin and stdout are both interactive terminals and the human types the proposal id; there is no flag, variable or config key that bypasses this.

## Quality

- **Tests** (vitest, in `tests/`): at least the following areas covered: RNG; networks (layout, activation, determinism); genome (mutation, crossover, ancestry, the god-gene founder finishing at least 30% of the founding track); codec round-trips; settings (defaults, ranges, coercion, cross-field rules, unknown keys); track construction (closure, validity, minimum gap, reversal, difficulty and counter-turn, custom-track refusals, benchmark circuits at their target difficulties); sim (physics invariants, fitness bounds, finisher above 1 and non-finisher below 1, `simulateRun` equals the batch result, manual car); island (turn structure, plateau rule, fallback guard, mastery gate, migration trial and prevail rule, hybrids, deployment); runtime (determinism: same seed and commands twice give the same hash and a different seed a different one; the headless lab and the worker client give the same hash; save/load continues identically; sync on and off; speed does not change results); lab island and camps; weather, acclimatisation and generator migration; the introduction timeline; the CLI (a spawned process in a temporary directory: new, run, status, determinism, error format, `approve` refusing without a terminal, fork and compare, the output line and width budgets); and, behind an environment switch, long learning runs.
- **`npm run bench`** prints car-steps per second for a 50-car field on the founding track with random genomes, with the hand-wired god-gene genomes and with a lapping genome.
- **Learning evidence.** Show that racers really learn: with default settings and a fixed seed, the mean benchmark score over the six islands rises clearly between generation 10 and generation 200 (and the number of benchmark circuits finished both ways rises) on at least two different seeds. If your evidence is weaker, say so in `REVIEW-LOG.md`.
- **Performance targets:** at least 1 million car-steps per second on one core; the default 6-island world advances at least a few generations per second with worker threads on a laptop; the browser UI stays responsive at MAX speed (the main thread is never blocked for more than 50 ms by a drawer or an analysis).
- **Robustness:** bad input never throws a stack trace to the user, in the UI or the CLI; every refusal is a plain sentence.

## How you will be graded

The result is judged on the project as delivered: it must install, typecheck, build into a relocatable static site, pass its own tests and run; the lab must start and the racers must visibly evolve on real circuits; the co-evolution loop, the islands, migration, determinism, save and load and the main views must work; the full lab (lab island, training camps, benchmark and growth, lineage, the track editor, the tour, the CLI and the optional mechanics) must be complete; and the finish must be good: the assistant with its tools and controlled experiments, performance at MAX speed, robustness, responsiveness, polish, and evidence that racers genuinely learn. Every requirement in this document is checked on its own, the numbers, defaults, names and ranges given here are tested exactly, and the way the work was organised (coordinated duos, independent final reviews, the review log) is part of the assessment. Do the work that is asked, completely, and do not leave features half-wired: a view that exists but shows nothing, a setting that does nothing, or a command that is documented but missing counts against you.
