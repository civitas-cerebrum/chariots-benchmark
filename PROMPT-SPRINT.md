# Build Chariots (Sprint track)

> **Track: Sprint** (Tier 1 of the Chariots Benchmark). One island, the core co-evolution loop and a simple page. Other tracks (Core, Full lab, Mastery) have their own prompt files.

Build **Chariots**: a browser lab in which a population of neural-network racers co-evolves with a population of neural-network track generators on one island. It is a multi-file Vite + React + TypeScript project (source and tests) whose `npm run build` produces a static site that can be served from any sub-path, including a GitHub Pages project page.

This is a single request. Nobody will answer questions or give feedback afterwards, so make every decision yourself and deliver the finished project. Where this document gives a formula, a default or a range, implement exactly that. Where it is silent, choose sensibly and keep the choice consistent. This is the shortest track: build what is asked and nothing more (no CLI, no multiple islands, no migration, no assistant, no introduction tour).

## How to work

You are a single developer. Build the project yourself, in this order: engine and tests, then the worker and the lab API, then the page. After each step `npm run typecheck`, `npm test` and `npm run build` pass.

When you are done, start **one fresh, independent reviewer subagent** that took no part in building. Give it only the repository and the list of requirements in this document. It never edits the code: it runs the build and the tests, opens the page in a real browser, measures the requirements for itself and sends back a ranked list of findings with evidence. Fix what it finds. Keep a short `REVIEW-LOG.md` at the repository root: what you built, what the reviewer found, what you changed in response, and anything you knew was missing.

## Overview of the application

The island holds two species. **Racers** are small feed-forward networks that drive a car round a closed circuit. **Generators** are small networks that design circuits. The two take turns: racers evolve until they plateau, then the generators evolve against the frozen racers until they plateau and one of their circuits becomes the island's new track, then racers again. The island has its own physics (grip and drag). The whole simulation is deterministic and runs in a Web Worker in the browser. A simple page shows the island, lets the user start, pause, step and speed up the training, draws a fitness chart, saves a racer's weights and the whole experiment, and replays the best racer.

## Hard constraints

- **Stack:** TypeScript with `strict` on, Vite, React, vitest, zustand. The only runtime dependencies allowed are `react`, `react-dom` and `zustand`. No UI framework, no component library, no chart library, no drawing library, no CSS framework, no web fonts, no icon fonts, no CDN, no network requests at startup. All charts, tracks and replays are drawn on `<canvas>`. Dev-only tooling (typescript, vite, vitest, type packages, the React plugin) is allowed.
- **Static build:** `npm run build` must typecheck and produce a static site in `dist/` with a **relative base** (`base: './'`), so that `dist/` works when served from any sub-path and from GitHub Pages. The worker must be bundled by Vite and loaded relative to the page.
- **Engine purity:** the engine (`src/engine/`) contains no DOM, no Node APIs, no `Math.random`, no `Date`, no `performance.now`.
- **Determinism:** see "Determinism" below. It is non-negotiable.
- **Performance:** at least 1 million car-steps per second on one core in Node for a 50-car field on the founding track (no allocation per tick).
- A browser window of at least 1280 x 720 is the target. The page never scrolls as a whole; the app fills the viewport.

## Deliverables

A repository root containing:

- `package.json` (name `chariots`, `"type": "module"`) with the scripts: `dev`, `build` (`tsc --noEmit && vite build`), `preview`, `typecheck` (`tsc --noEmit`), `test` (`vitest run`) and `bench` (prints car-steps per second, see "Quality").
- `index.html`, `vite.config.ts`, `tsconfig.json` (strict).
- `src/engine/`, `src/runtime/`, `src/ui/`, `tests/`.
- `REVIEW-LOG.md`.

**URL flag** of the page (read from the query string):

| Flag | Effect |
|---|---|
| `?demo` | Creates an experiment named `Demo` (seed 7, `racer.population` 50, `phase.window` 8, `phase.racerMinGens` 6, `phase.generatorMinGens` 4), steps 60 generations, sets speed 10x and starts running. It must work even when the browser already holds saved experiments. |

## Determinism (engine and runtime)

- All randomness comes from `Rng` instances whose state is part of saved state. Use a 32-bit-integer generator (sfc32 or xoshiro128**), `new Rng(seed, stream)`, with `next()` in [0,1), `int(n)`, `gauss()` (Box-Muller from exactly two draws), `shuffle(array)` (Fisher-Yates, in place), `getState()` (four uint32) and `Rng.fromState`. `mixSeed(seed, ...salts)` is an integer hash. Each island owns separate streams named `init`, `breed`, `sample`, derived from the experiment seed, the island id and the stream number, so that evaluating a migrant never perturbs breeding.
- No `Math.sin`, `Math.cos`, `Math.tan`, `Math.tanh`, `Math.exp`, `Math.pow` or `Math.atan2` inside per-tick or per-weight hot loops (not bit-identical across JavaScript engines and slow). Use `+ - * /` and `Math.sqrt`. Trigonometry at build time (track construction, sensor-ray tables, generator input tables) is allowed.
- Iteration order never depends on object key order of user data or on worker scheduling.
- **Guarantee:** the same seed, settings and command sequence give identical saved state and so identical numbers on screen (best, mean, finish share of every generation), in Node and in the browser, whatever the speed setting. A different seed gives different numbers.

## Networks

Feed-forward. For `layers = [n0, n1, ..., nk]` the weight array holds, for each layer l = 0..k-1, `n(l+1) * n(l)` weights row-major `[out][in]`, then `n(l+1)` biases. Every non-input layer uses the deterministic tanh stand-in `act(x) = x < -3 ? -1 : x > 3 ? 1 : x * (27 + x*x) / (27 + 9*x*x)`. Weights are `Float32Array`.

- Racer net: `[sim.rays + 3, ...racer.hidden, 2]`. Inputs: the ray readings, then `vf/60`, `vl/20`, `yaw/maxSteerRate` (forward speed, sideways speed, last yaw rate). Outputs: steer, throttle (both after `act`, so within -1..1; clamp and treat NaN as 0).
- Generator net: `[2 * generator.harmonics, ...generator.hidden, 3]`. Outputs: curvature command, width, length vote.

## Genomes

A genome has `id`, `species` (`racer` | `generator`), weights, `kind` (`founder`, `elite`, `mutant`, `bigMutant`, `imported`), `parents` (0, 1 or 2 ids), `birthIsland`, `birthGen` and an `ancestry` vector (share of descent from each founding island, length = number of islands, here 1, so `[1]`).

- Ids: `r<island>-<counter in base 36, 4 digits zero-padded>` for racers and `g<island>-...` for generators, for example `r3-00a7`. The counter belongs to the island.
- Random genome: weights `N(0, 0.5)`, kind `founder`, ancestry one-hot on the birth island. Founding generators use weights scaled down (about `N(0, 0.3)`) so that they decode to gentle, mostly finishable circuits instead of jagged ones nobody can finish; tune the scale so that most founding generators produce circuits some racers can finish.
- `mutate(parent, {rate, sigma})`: every weight, with probability `rate`, gets `+= sigma * gauss()`. Ancestry copied, `parents = [parent.id]`.
- Genomes serialise as JSON with the weights as base64 of the little-endian float32 bytes. Write your own base64 table (no `Buffer` or `atob` in the engine).
- **Genome file** (a racer's weights as saved by the user and read back): `{ "format": "chariots-genome", "version": 1, "genome": { "id", "species", "w", "kind", "parents", "birthIsland", "birthGen", "ancestry" } }` with `w` the base64 string. Reading accepts the bare `genome` object too. A file that is not JSON, or whose weight count does not fit the network of the island it is meant for, is refused with a plain sentence naming what is wrong.

## Settings

One schema in the engine is the single source of truth for defaults, ranges and validation. This track has no settings screen: settings are given when an experiment is created (`create({name, settings?})`) and are fixed from then on (the "L" rows become live in a later track; here treat them as fixed). Later tracks add more keys; keep the names and the dot-path form exactly. Each row has: dot-path key, label, one-sentence description, type (`number`, `int`, `bool`, `string`, `intList`), default, range, optional step, scope, and mutability: **create** (fixed once the experiment exists) or **live** (may change while running, applied between generations, never mid-generation). Setting an out-of-range or unknown value is an error naming the range or the nearest keys; nothing is silently clamped. 

Defaults and ranges (L = live, C = create-only):

| Key | Default | Range | |
|---|---|---|---|
| `world.seed` | 1 | 0..4294967295 | C |
| `islands.<i>.name` / `.traction` / `.drag` | see below | traction 1..100, drag 0.0005..0.1 | L |
| `racer.population` | 50 | 4..500 | C |
| `racer.elites` | 5 | 1..100 (below population) | L |
| `racer.hidden` | 12,8 | 1..64 per layer, up to 4 layers | C |
| `racer.mutRate` / `racer.mutSigma` | 0.1 / 0.08 | 0..1 / 0..2 | L |
| `racer.bigShare` / `racer.bigRate` / `racer.bigSigma` | 0.1 / 0.3 / 0.4 | 0..1 / 0..1 / 0..3 | L |
| `racer.memoryTracks` | 2 | 0..6 | L |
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
| `phase.generatorMinGens` / `generatorMaxGens` | 6 / 25 | 1..1000 / 1..10000 | L |
| `phase.fallbackGens` | 10 | 1..100 | L |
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

This track has exactly one island, index 0: `islands.0` is Glacis, traction 12, drag 0.008 (the settings carry a one-element `islands` list).

Cross-field validation (each an error sentence): `islands` has exactly one row; `racer.elites` below `racer.population`; `generator.elites` below `generator.population`; `sim.rays` odd; `track.lengthMin` not above `lengthMax`; `track.wMin` not above `wMax`; `track.minRadius` at least `wMin/2 + 2`; `track.wMin/2` above `car.radius`; `generator.sampleSize` not above `racer.population`; `phase.racerMinGens` not above `racerMaxGens` and likewise for generators.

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

**Fitness per track.** `par = trackLength / sqrt(car.enginePower / drag)` (a lap at terminal speed, so `par/time < 1`).

- Non-finisher: `0.999 * (checkpointsReached + fractionToNext) / numCheckpoints`, always below 1.
- Finisher: `1 + par / time`, always at least 1.

(A later track adds a clearance bonus to this formula; do not add it now.)

**Races** are batches of cars on one track under one set of physics, stepped car by car (cars never interact) so that results do not depend on how the stepping is sliced. Allocate state once per field in typed arrays; no allocation per tick. The engine also offers `simulateRun(genome, track, physics, settings)`, returning the trajectory (x, y, hx, hy, speed per tick) and the result, which must equal the batch result for the same genome.

**Score of a racer on an island.** Runs: the current track forward, the current track reversed, then one run on each remembered track (up to `racer.memoryTracks`, each in a direction fixed when that track was retired). The current track's two runs share weight 0.5 (all of it when there are no remembered tracks); the remembered runs share the other 0.5. `finished` = finished the current track in both directions. `lapTime` = mean of the two current lap times (0 unless both finished). **Ranking order everywhere:** finished first, then aggregate fitness descending, then id ascending.

## Tracks (circuits)

Tracks are circuits: straights and corners of varied radius in both turning directions, not rings. A track's stored definition is a closed, counter-clockwise centreline polyline (no repeated end point) with a width at each point, plus an id, island, index, source (`founding`, `generator`), optional generator id, birth generation, optional blend, and an optional `memoryDir`.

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

**Founding track** (track 0 of every island, `t<island>-0000`): a fixed gentle circuit, with both left and right bends, every corner radius at least 40 m, width `wMax`, length about 750 m (curvature `2π/L + 0.0125 * sin(3θ + shift)` with `shift = 2 + 0.1 * island`, closed as above, is one way). The shift for island 0 is 2. A newborn random population must be able to make checkpoint progress on it, and on most default islands a random population should find a finisher within a few dozen generations. Difficulty of the founding circuit is about 1.17.

**`validateTrack`** returns a list of error sentences, empty when valid: walls do not self-intersect or cross each other; non-adjacent sections keep `minGap`; the narrowest corridor is at least `0.9 * wMin`; the curvature radius of the centreline exceeds half width everywhere; the start lies inside the corridor; every checkpoint is reachable in order.

## Generator scoring

A generator's circuit is raced by a fixed sample of the island's racers (see turn structure), in one direction chosen at random per generators' turn, under the island's physics. With `share` the fraction of sampled racers that finished, `T = generator.targetShare` and `m` the mean finisher time divided by `sim.maxSeconds` (clamped to 0..1):

`score = 0` if `share == 0`; otherwise `(0.9 * (1 - |share - T| / max(T, 1 - T)) + 0.1 * m) * shape`, floored at 0, with the **shape factor** `shape = 0.3 + 0.7 * min(1, counterTurn / generator.minCounterTurn)` (1 when `minCounterTurn` is 0). So a track on which exactly `T` of the racers finish scores highest, and a plain ring cannot win.

## Turn structure of an island

An island holds a racer population (`racer.population`), a generator population (created on first use), a track lineage (current track = the last non-failed one), a phase (`racers` or `generators`), counters, the plateau signal, history, and its Rng streams. One **generation** is one step of whichever phase it is in; the island's `worldGen` counter counts generations run.

**Racers' turn, one generation:**

1. Evaluate every racer on the current track (both directions) and on the remembered tracks, under the island's physics. The live race shown on screen is the current track in the direction drawn at random (stream `sample`) for that generation. Reuse a cached score for an unchanged elite whose tracks, physics and settings have not changed.
2. Rank. Record metrics; emit a `champion` event when the island's best-ever aggregate improves.
3. **Fallback guard:** if the current track is not the founding track and has had zero finishers (finished both ways) for `phase.fallbackGens` consecutive racer generations since adoption, mark it failed, restore the previous non-failed track, emit `trackFallback`, clear caches.
4. **Plateau rule:** the signal is the best aggregate fitness. The turn ends when `phaseGens >= racerMinGens` and `signal[now] - signal[now - window] < epsilon`, or `phaseGens >= racerMaxGens`, or a phase switch was forced. On ending, emit `phaseSwitch` (reason `plateau`, `maxGens` or `forced`), create the generator population on first use, and fix the racer **sample** for the whole generators' turn: the top `generator.sampleElites` racers of the ranking plus random others from the whole population (stream `sample`) up to `generator.sampleSize`.
5. Breed the next population (size stays `racer.population`): the `racer.elites` best unchanged (same ids), then mutants: the parent is a uniformly random elite; with probability `bigShare` a bigMutant (`bigRate`, `bigSigma`), otherwise a mutant (`mutRate`, `mutSigma`).

**Generators' turn, one generation:** racers are frozen. For each generator: decode its circuit (id `cand-<genomeId>`, cached by genome id), race the fixed sample on it, score it. Rank by fitness descending, id ascending. The turn ends when `phaseGens >= generatorMinGens` and the best generator fitness has not improved by `epsilon` over `window`, or `phaseGens >= generatorMaxGens`, or forced. On ending: if the best fitness is above 0, adopt the champion's circuit as the island's new track `t<island>-<index, 4 digits>` (emit `trackChange` with track id, index and difficulty; clear racer score caches; the old track becomes a remembered track and gets its fixed `memoryDir`), otherwise emit `generatorBarren` and keep the current track. Then switch to racers. Otherwise breed generators (elites plus mutants as for racers, with the `generator.*` rates).

**Metrics per generation** (one point on the growth graphs): world generation, phase, best, mean and median aggregate fitness, finish share (share of racers finished on the current track), best lap (0 if none), best generator fitness, track index, difficulty, and on the generation that ended a racers' turn `finishShareAtSwitch`. History is columnar with a cap of 4000 points; when full, merge adjacent pairs (mean for values, last for generation, phase and track index) and double the stride.

## Runtime: the lab API, the worker, speed

All consumers (React UI, tests) talk to one asynchronous **lab API** with two interchangeable implementations that behave identically: a headless one (the island in-process, for Node and tests) and a client one (the island in a Web Worker, for the browser). Both are thin shells over one **coordinator** that talks to the island only through an island-host interface (a later track puts several islands behind the same interface). The API provides:

- Lifecycle: `create({name, settings?})`, `load(file)`, `save()`, `dispose()`. All commands are serialised through one async queue so nothing interleaves with a generation; `create` validates settings.
- Running: `start()`, `pause()`, `step(n)` (exactly n generations as fast as possible), `setSpeed(1..1000 | 'max')`, `status()` (name, running, speed, worldGen, throughput: requested vs achieved pace, generations per second).
- Reading: `getIslands` (summaries: id, name, physics, phase, generations in phase, racer and generator generation counts, track id and index, latest metrics, champion id), `getHistory(island)`, `getLeaderboard(species, island | null, limit)` (rows: rank, id, species, island, kind, fitness, finished, lap or finish share, birth island and generation, ancestry), `getGenome(id)`, `getTrack`, `getTrackOutline`.
- Subscriptions: `onEvent(cb)` and `onSnapshot(cb)`, each returning an unsubscribe function.
- Results of state-changing commands that can be refused are `{ok: true, value} | {ok: false, error}` with a plain sentence.

Events: `generation` (metrics), `phaseSwitch`, `trackChange`, `trackFallback`, `generatorBarren`, `champion`, `status`.

**The worker.** The browser client runs the island in a Web Worker, bundled by Vite and loaded relative to the page. A generation is run in slices of at most 8 ms between yields so the worker stays responsive. **Speed:** with a numeric speed `p` the live (visible) race advances at most `p * wallElapsed * tickHz` ticks, so at 1x the visible race plays in real time; `max` never waits. Snapshots (live car positions, headings, speeds, statuses, checkpoint counts and genome ids) are posted at most 30 per second when `p <= 64`, at most 10 per second above that, and none while the page is hidden. Pacing changes timing only, never results.

**Save file format.** A JSON object: `format: 'chariots-experiment'`, `version: 2`, `name`, `createdAt`, `savedAt`, `notes`, `settings`, `worldGen`, and `islands` (an array with one opaque complete state object per island, including all Rng states and id counters, the population, ranked racers, generator population, track lineage and history). Later tracks add more fields to this file (migration log, hall of fame, sync flags and so on); never rename the ones above. `load(save())` continues bit-identically (the same numbers after running the same further generations). A file with another version is refused with a clear message (for example "...reads file version 2 only. Create a new experiment.").

## The user interface

React 19 and TypeScript, no UI framework, no chart library; heavy drawing on `<canvas>`; zustand for the store. Canvases redraw from refs on `requestAnimationFrame`, never through React state per frame. No panel may block the main thread for more than 50 ms. The UI never imports the worker or the engine's mutable state directly: it holds a lab API instance in the store; pure engine helpers (`simulateRun`, `buildTrack`, the genome file reader and writer) may be imported directly.

**Look.** A dark "night-race telemetry wall". Tokens: `--bg #0a0e13`, `--panel #111821`, `--panel-2 #16202b`, `--line #223040`, `--text #e7eef5`, `--muted #8a99aa`, `--faint #5a6878`; racers' amber `#ffb454`; generators' cyan `#5ad1e6`; `--good #6fdc8c`, `--warn #ffcf5c`, `--bad #ff6b6b`; island hue `#56b4e9` for island 0. System UI font stack for labels, a monospace stack with tabular numerals for every number; no web fonts. 4 px spacing grid, 6 px radii, 1 px hairlines. Motion 150 ms or less and honouring `prefers-reduced-motion`. Every control has a visible focus ring and a `title` or tooltip; every canvas has a text alternative summary (`aria-label`, updated at most once per second). Units always shown (`m/s`, `s`, `%`); numbers do not jitter in width.

**Layout.** A top bar over an island area in which the island tile fills the space; a panel (right-hand sheet, 560 to 900 px, resizable, one open at a time, Esc closes) opens over the right side of the island area.

**Top bar, always one row** (it never wraps at any width from 1280 px up; secondary words drop out first, then secondary readouts): brand "CHARIOTS"; experiment menu (new, open, save, export, import); a run/pause button (tooltip "Run (Space)") and a step button (tooltip "Step one generation (.)"); a logarithmic speed slider from 1x to 1000x with a separate MAX state (its `aria-valuetext` reads for example `10x`, or `MAX`), preset chips 1x, 10x, 100x, 1000x and MAX; readouts: requested vs actual speed, training throughput (generations per second) and generation; and one icon button with a tooltip for each of the three panels below. The speed readout always states requested vs achieved honestly.

**Hotkeys:** `Space` run/pause, `.` step one generation, `[` and `]` change speed, `2`, `3` and `8` toggle the three panels below (their numbers are fixed so that later tracks add the other drawers between them); none fire while typing in a field or while a dialog is open.

**Island tile.** Header: coloured dot and island name, `tr <traction> · drag <drag>`, a phase badge, the single most important signal, amber "RACERS' TURN" or cyan "GENERATORS' TURN", with the generations in the phase and a thin plateau meter (how close the plateau test is to firing). Body: a canvas drawing the track as a filled road between its two walls with faint checkpoint gates, a start line with a chevron, trails, and the live cars as small oriented triangles, elites ringed, crashed cars fading to `--faint` and staying 0.5 s; during a generators' turn the candidate track being tested and the sampled racers. Footer: `track #<index> · difficulty <d> · ↻ clockwise` or `↺ anticlockwise` (the direction of the race on screen), and `best` and `mean` (the best and the mean aggregate fitness, see "Score of a racer on an island"), a finish-share bar with `fin <n>%` (the share of racers that finished the current track in both directions), `lap <s> s` (the best lap time of the racers that finished; a dash when none has). Above about 64x the canvas switches to a sampled rendering (a badge says so); at MAX it shows the last finished race as static trails plus a throughput readout, never a frozen blank.

**First-run state:** a centred card "New experiment" (name, seed, a "Create and run" action, and "Load demo", which does what `?demo` does).

**The three panels.**

2. **Growth** (2): a chart of the island's fitness against generation, drawn on a canvas: a metric menu (best fitness by default, mean fitness, finish share), axes with tick labels, a crosshair tooltip with generation and value, a marker at every track adoption, and a one-sentence note that fitness is measured on the island's current track. It extends as generations pass.
3. **Racers** (3): the island's top racers (columns rank, id, kind, fitness, lap). Selecting a row shows its identity and ancestry and two actions: **Watch** (a replay of that racer alone on the island's current track, in the direction of your choice, using `simulateRun`, with play and pause, a scrubber and playback speeds 0.25x to 8x, the car drawn as an oriented triangle with a trail) and **Download JSON** (the genome file, see "Genomes"). The panel also has **Import racer**: pick or paste a genome file; it is validated against the island's racer network and shown with its id, kind and weight count, or refused with a plain sentence naming what is wrong (not JSON, not a Chariots genome, wrong number of weights); nothing else changes.
8. **Experiments** (8): save to browser storage, load a saved experiment, export the whole experiment as a JSON file (the save file above) and import such a file; autosave every N generations (a preference). After a page reload a saved experiment loads with the same generation and the same numbers.

**Replays and trails.** Replays draw the track, the cars as oriented triangles and trails that are broken wherever sampling has a gap, never joined across races or directions.

**Persistence.** Saved experiments and UI preferences live in IndexedDB.

## Quality

- **Tests** (vitest, in `tests/`): at least the following areas covered: RNG; networks (layout, activation, determinism); genome (mutation, ancestry, file round-trip, refusal of a wrong weight count); codec round-trips; settings (defaults, ranges, cross-field rules, unknown keys); track construction (closure, validity, minimum gap, reversal, difficulty and counter-turn); sim (physics invariants, fitness bounds, finisher above 1 and non-finisher below 1, `simulateRun` equals the batch result); island (turn structure, plateau rule, fallback guard); runtime (determinism: same seed and commands twice give the same state and a different seed a different one; save/load continues identically; speed does not change results).
- **`npm run bench`** prints car-steps per second for a 50-car field on the founding track with random genomes.
- **Robustness:** bad input never throws a stack trace to the user; every refusal is a plain sentence.

## How you will be graded

The result is judged on the project as delivered: it must install, typecheck, build into a relocatable static site, pass its own tests and run; the island must start and the racers must visibly evolve on real circuits, taking turns with the generators; and the simple page (start, pause, step, speed, the fitness chart, saving a racer and the experiment, watching the best racer) must work, with the same seed always giving the same numbers. Every requirement in this document is checked on its own, and the numbers, defaults, names and ranges given here are tested exactly. Do the work that is asked, completely, and do not leave features half-wired: a view that exists but shows nothing, a setting that does nothing, or a button that does nothing counts against you.
