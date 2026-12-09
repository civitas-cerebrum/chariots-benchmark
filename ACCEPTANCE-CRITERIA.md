# Acceptance criteria

There are **218 criteria** in four tiers. The judge gives every criterion its own verdict, independent of the others. Each is marked **Measured** (decided by a command, a value read from the running candidate, a number with a stated tolerance) or **Judged** (decided by comparing the candidate with the baseline in the same views; the candidate passes when it is at least as good). 211 are Measured and 7 are Judged. Every criterion states a "How to check".

## Conventions used in the checks

- `chariots` means `node cli/chariots.mjs` (or `npm run chariots --`) run in a fresh, empty working directory, so that `experiments/` is created there. "Seed 1" means `world.seed=1`; a generation count such as "after `run 30`" means a fresh experiment created with `new`.
- "The page" is the candidate's built `dist/` served by any static server (or `npm run preview`) and opened in a desktop browser at about 1500 x 800 unless a width is given; "clean profile" means a browser profile without local storage or IndexedDB. `?demo`, `?intro`, `?nointro`, `?mock` and `?kit` are the URL flags defined in the prompt.
- The candidate is not expected to reproduce the baseline's numbers or hashes exactly. Determinism is measured as: the same seed twice gives an identical hash, a different seed gives a different one. Where a baseline value is quoted it shows what the baseline measured and the stated tolerance is what counts.
- Assistant criteria are checked against a small OpenAI-compatible mock endpoint that the judge writes (it can log requests, stream, reject streaming or images, and return scripted tool calls). The published baseline has the assistant switched off because it needs such an endpoint.
- Criteria never require reading the candidate's source, except those about the stack, the forbidden libraries and engine purity.

## Tiers and scoring

| Tier | Meaning | Criteria | Measured | Judged |
|---|---|---|---|---|
| Tier 1: It runs | **It runs.** The project installs, typechecks, builds into a relocatable static site and passes its own tests; the lab starts, racers visibly evolve on real circuits, and the CLI answers. | 26 | 25 | 1 |
| Tier 2: Core lab | **Core lab.** The co-evolution loop with its turn rules, the six islands, racer migration, determinism, save and load, settings, the benchmark basics and the main views. | 71 | 70 | 1 |
| Tier 3: Full lab | **Full lab.** The lab island and training camps, track editor and manual drive, breeding lab, lineage, growth and benchmark views, the introduction tour, the optional mechanics (weather, acclimatisation, generator migration, mastery gate) and the full CLI. | 70 | 69 | 1 |
| Tier 4: Mastery | **Mastery.** Evidence that racers really learn, the results assistant with its tools, authority rules and controlled experiments, performance at MAX speed, robustness, polish and responsiveness, and the way the work was organised. | 51 | 47 | 4 |
| **Total** | | **218** | **211** | **7** |

**Headline score.** The headline is the number of criteria passed per tier and overall, for example `T1 x/26 · T2 x/71 · T3 x/70 · T4 x/51 · total x/218`. A tier counts as **cleared** when at least 90% of its criteria pass. The "highest tier cleared" is reported as well: the highest tier N such that tiers 1 to N are all cleared. A candidate that does not build can pass no criterion that needs the build; those count as failed.

The run itself is reported beside the verdicts (finished or not, wall time, tokens, context compactions, number of subagents), but only the criteria decide the score.

## Tier 1: It runs (26 criteria)

### Project builds and tests pass

| # | Criterion | Type | How to check |
|---|---|---|---|
| T1-1 | `npm ci` (or `npm install`) completes without error on a clean checkout. | Measured | Run it in a fresh copy of the candidate; exit code 0. |
| T1-2 | `npm run typecheck` exits 0. | Measured | Run it; exit code 0, no diagnostics. |
| T1-3 | `npm run build` exits 0 and writes `dist/index.html` and at least one JavaScript file under `dist/`. | Measured | Run it; list `dist/`. |
| T1-4 | The build is relocatable: every `src` and `href` in `dist/index.html` is relative (starts with `./`), none starts with `/`. | Measured | `grep -oE '(src\|href)="[^"]*"' dist/index.html`. |
| T1-5 | `dist/` served from a sub-path (for example copied to `<static root>/a/b/` and opened at `/a/b/`) loads the app and its workers: no failed request in the network log and no console error. | Measured | Serve with any static server; open in a browser; read the network and console logs. |
| T1-6 | `npm test` exits 0. | Measured | Run it; exit code 0, all test files pass. |
| T1-7 | The suite is substantial: at least 10 test files and at least 150 test cases. | Measured | Read the vitest summary (the baseline has 23 files and 452 cases). |
| T1-8 | TypeScript is strict: `tsconfig.json` has `"strict": true`. | Measured | Read `tsconfig.json`. |
| T1-9 | The only runtime dependencies in `package.json` are `react`, `react-dom` and `zustand` (and nothing else under `dependencies`). | Measured | Read `package.json`. |
| T1-10 | No chart, UI, drawing or 3D library is bundled: the production bundle contains none of `d3`, `chart.js`, `recharts`, `echarts`, `plotly`, `three`, `pixi`, `konva`, `material`, `antd`, `bootstrap`, `tailwind`. | Measured | Case-insensitive `grep -l` over `dist/assets/*.js` and `*.css` for those names; no hit. |
| T1-11 | The engine is pure: `src/engine/` contains no `Math.random`, `Date`, `performance.now`, `document`, `window` or `node:` imports. | Measured | `grep -rnE 'Math\.random\|Date\.\|performance\.now\|document\.\|window\.\|from .node:' src/engine`; no hit. |
| T1-12 | `package.json` defines the scripts `dev`, `build`, `preview`, `typecheck`, `test`, `bench`, `chariots` and a `bin` entry `chariots`. | Measured | Read `package.json`. |
| T1-13 | No network request leaves the origin at startup: the page loads no CDN script, font or image. | Measured | Open the built page with a clean profile; list `performance.getEntriesByType('resource')`; every `name` is same-origin. |

### The lab starts and racers visibly evolve

| # | Criterion | Type | How to check |
|---|---|---|---|
| T1-14 | `?demo` shows six island tiles named Glacis, Mire, Apex, Dune, Zephyr, Sanctum within 10 s of load. | Measured | Open `<page>/?demo`; read the tile headers. |
| T1-15 | `?demo` runs for 60 s with zero console errors and zero uncaught exceptions. | Measured | Open the console before loading; wait 60 s. |
| T1-16 | Each tile draws a real circuit: a filled road between two walls with straights and corners, not a plain ring; at least three of the six tiles show corners in both turning directions. | Judged | Run `?demo` at 100x until several tiles have adopted a generated track (a few minutes) and look at the six tiles; compare with the baseline's `?demo` page. |
| T1-17 | Cars move: two screenshots 500 ms apart at 1x show cars at different positions on at least one tile. | Measured | Set speed 1x; compare the tile canvases pixel-wise. |
| T1-18 | Within 60 s of `?demo`, the finish share (`fin`) of at least 3 tiles is above 0% and the event feed has at least 10 champion entries. | Measured | Read the tile footers and the feed (baseline: 4 of 6 tiles above 50% by generation 7). |
| T1-19 | The page does not scroll as a whole at 1440 x 900 and the app fills the viewport. | Measured | `document.scrollingElement.scrollHeight <= innerHeight` and `scrollWidth <= innerWidth`. |
| T1-20 | Without any URL flag, with an empty browser profile and with `?nointro`, the page shows a "New experiment" start card with a name field, a seed field, three presets (Standard, Turbo, Small world), an Open action and a Load demo action. | Measured | Open `<page>/?nointro` in a clean profile. |

### The CLI runs

| # | Criterion | Type | How to check |
|---|---|---|---|
| T1-21 | In an empty directory, `chariots new t1 world.seed=1` prints an `ok:` line and creates `experiments/t1.json` and `experiments/.current`. | Measured | Run it; list the directory. |
| T1-22 | `chariots run 20` then `chariots status` prints a first line matching `^exp t1  gen 20  next migration in \d+  6 islands  sync on$` followed by a header row with the columns `i name phase inPh track diff best mean fin lap` and six island rows. | Measured | Run; match the regex and the header. |
| T1-23 | `chariots run 50` on a fresh experiment finishes in under 60 s on the judge machine and ends with an `ok:` line naming the new generation. | Measured | Time it (baseline: about 4 s for 40 generations with 6 threads). |
| T1-24 | Racers learn within 40 generations: on seed 1, `chariots history <i>` shows the best fitness at generation 40 at least 0.5 above the best at generation 1 on at least 4 of the 6 islands. | Measured | `new t1 world.seed=1`, `run 40`, `history 0..5 --points 6`. |
| T1-25 | `npm run bench` prints car-steps per second and the founding-track figures are at least 1.0 million per second. | Measured | Run it on an idle machine (baseline: about 2.4 million). |
| T1-26 | `chariots help` lists every command group and `chariots help run` prints usage and one example. | Measured | Run both. |

## Tier 2: Core lab (71 criteria)

### Determinism, save and load

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-1 | Same seed twice gives the same state hash: two fresh experiments with `world.seed=1`, each `run 30`, give identical `stateHash` in `status --json`. | Measured | Compare the two `stateHash` values. |
| T2-2 | A different seed gives a different state hash. | Measured | Compare `world.seed=1` with `world.seed=2` after `run 30`. |
| T2-3 | The state hash is 8 lowercase hexadecimal digits. | Measured | Match `^[0-9a-f]{8}$` on `stateHash`. |
| T2-4 | Running 30 generations in one call and running 10 generations three times in three separate CLI calls (state saved and reloaded between calls) give the same hash. | Measured | Compare the hashes of two experiments with the same seed. |
| T2-5 | Worker threads do not change results: `run 30` and `run 30 --no-threads` give the same hash. | Measured | Compare. |
| T2-6 | `chariots export out.json` prints a line with `hash <8 hex>`, and `chariots import out.json copy` prints the same hash. | Measured | Compare the two lines. |
| T2-7 | The saved file has `format` equal to `chariots-experiment`, `version` equal to 2 and the keys `name`, `settings`, `worldGen`, `migrationCount`, `migrationLog`, `hallOfFame`, `islands`. | Measured | Parse the exported JSON. |
| T2-8 | A file with `version` changed to 1 is refused on import with an `error:` line that mentions the supported version, and no experiment is created. | Measured | Edit the exported file; run `import`. |
| T2-9 | `chariots sync off` prints an `ok:` line, `status` shows `sync off`, and `status --json` has `reproducible: false`; after `sync on` the flag stays `false`. | Measured | Run the commands; read `status --json`. |

### Settings

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-10 | Defaults match the specification: `get` returns the specified default for each of `racer.population` (50), `racer.elites` (5), `racer.hidden` (12,8), `generator.population` (20), `phase.racerMinGens` (30), `phase.racerMaxGens` (150), `phase.generatorMaxGens` (25), `phase.racerFinishShare` (0), `migration.interval` (30), `sim.maxSeconds` (60), `car.enginePower` (30), `track.wMax` (22). | Measured | Run `get <key>` for each. |
| T2-11 | Further defaults match: `weather.enabled` false, `migration.acclimatiseGens` 0, `migration.generators` off, `benchmark.every` 10, `benchmark.tracks` 4, `generator.targetShare` 0.3, `generator.sampleElites` 2, `generator.minCounterTurn` 0.4, `sim.rays` 7, `sim.checkpointSpacing` 20, `track.lengthMin` 600, `track.lengthMax` 1100. | Measured | Run `get <key>` for each. |
| T2-12 | Island defaults match: Glacis 12 / 0.008, Mire 28 / 0.020, Apex 45 / 0.004, Dune 18 / 0.014, Zephyr 30 / 0.005, Sanctum 26 / 0.010 (traction / drag), and island 5 is marked as the god-gene island. | Measured | `get islands.<i>.traction` and `.drag` for i = 0..5; `status` shows `Sanctum*`. |
| T2-13 | `chariots settings <scope>` lists the keys of that scope with value, default, range, live or create mode and a description. | Measured | Run `settings racer`, `settings phase`, `settings migration`. |
| T2-14 | An out-of-range value is refused: `set racer.mutSigma=5` prints `error:` naming the range, exits with code 1 and changes nothing. | Measured | Run it; read the exit code; `get racer.mutSigma`. |
| T2-15 | A create-only key is refused on a live experiment with an `error:` and a `try:` line that suggests `new`. | Measured | `set racer.population=3`. |
| T2-16 | An unknown key is refused and the error lists the nearest key names. | Measured | `set racer.populaton=3`; the error includes `racer.population`. |
| T2-17 | Cross-field rules hold: `new x racer.elites=60` (population 50), `new x sim.rays=6`, `new x world.islands=3` (god island 5 out of range) each fail with an `error:`. | Measured | Run the three commands. |
| T2-18 | A live setting is applied: `set racer.mutSigma=0.12` prints `racer.mutSigma 0.08 -> 0.12` and an `ok:` line, and `get` then returns 0.12. | Measured | Run it. |
| T2-19 | The world size is configurable: `new x world.islands=3 world.godIsland=2` gives a 3-island status table, and `world.islands=8` gives 8 rows with the extra islands named with a numeric suffix (`Glacis 2`, `Mire 2`). | Measured | Run `status`. |

### Cars, fitness and tracks

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-20 | `eval <racer id> <island>` prints one row per track with status, checkpoints, progress, time and fitness; every row whose status is `finished` has progress 1.00 and fitness at least 1, every other row has fitness below 1. | Measured | Run `eval` for the best racer of one island on its own island and on a low-grip island. |
| T2-21 | The founding track (`track 0` at generation 0) has length 700 to 800 m, width 22.0..22.0 m, a checkpoint count within 1 of `round(length / 20)` and difficulty between 1.0 and 1.4. | Measured | `chariots track 0` (baseline: 750 m, 38 checkpoints, difficulty 1.17). |
| T2-22 | The founding tracks of different islands differ only slightly in shape: all six have difficulty within 0.05 of each other. | Measured | `track 0` to `track 5` at generation 0. |
| T2-23 | After 200 generations on seed 1, every adopted generated track has length within 600 to 1100 m and every width within 8.1 to 22 m, with checkpoints within 1 of `round(length / 20)`. | Measured | `events --type trackChange`, then `track <trackId>` for each. |
| T2-24 | At least 5 of 6 islands adopt at least one generated track with difficulty above the founding track's within 200 generations on seed 1. | Measured | `events --type trackChange` (baseline: 16 adoptions, difficulty 2.18 to 5.91). |
| T2-25 | Generated tracks are circuits: in the track view (Growth drawer markers or the tile) several adopted tracks show both left and right bends, straights and hairpins, with no self-intersection and walls that never touch. | Judged | Open tiles after a few track changes and compare with the baseline's `?demo` page. |
| T2-26 | A track drawn in the track editor that crosses itself is refused with a message that says it crosses itself, and a width below the minimum is refused. | Measured | In the editor, drag a point across another segment; set width 5. |

### Turn structure

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-27 | No racers' turn ends before `phase.racerMinGens`: on seed 1 the first `phaseSwitch` event is at generation 30 or later. | Measured | `events --type phaseSwitch --last 1000`, read the smallest generation. |
| T2-28 | The racers' turn cap holds: with `phase.racerMinGens=5 phase.racerMaxGens=10` all six islands switch to generators by generation 11. | Measured | `new x world.seed=1 phase.racerMinGens=5 phase.racerMaxGens=10`, `run 25`, read the first six events (baseline: all at g9 with reason maxGens). |
| T2-29 | The generators' turn cap holds: on seed 1 after 200 generations no generators' turn lasted more than 26 generations (consecutive `phaseSwitch` events of one island, to generators then to racers). | Measured | Differences between event generations per island. |
| T2-30 | The mastery gate is off by default (`get phase.racerFinishShare` is 0) and, when set to 1 with `phase.racerMinGens=5 phase.racerMaxGens=40`, no island leaves its racers' turn before generation 39 and the reason is `maxGens`. | Measured | Run `new x world.seed=1 phase.racerFinishShare=1 phase.racerMinGens=5 phase.racerMaxGens=40`, `run 45`, read `phaseSwitch` events. |
| T2-31 | Forcing a phase works: `phase 0 generators` then `run 1` produces a `phaseSwitch` event for island 0 with reason `forced`. | Measured | Run; read `events --type phaseSwitch --last 3`. |
| T2-32 | Islands complete cycles: on seed 1 after 200 generations every island has at least one `phaseSwitch` to generators and at least one back to racers, and at least 5 islands have a `trackChange`. | Measured | `events` by type. |
| T2-33 | Adopted track ids follow `t<island>-<index, 4 digits>` and their indexes increase by one per adoption on each island. | Measured | Read `trackChange` events. |
| T2-34 | Hall of fame: after the first track changes `hof` lists entries with reason `trackRetired`, one per retired track, with island, generation, fitness and lap; `hof add 0 first` adds a `manual` entry and prints an `ok:` line. | Measured | Run `hof` and `hof add 0 first`. |

### Migration

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-35 | With defaults, the first migration event is at generation 30 with 12 migrants (6 islands times 2) and 48 hybrids (12 times 4). | Measured | `run 30`, `migrations --last 1`. |
| T2-36 | Routing follows the ring rule: in event 0 every migrant from island i goes to island (i+1) mod 6, in event 1 to (i+2) mod 6, in event 6 to (i+2) mod 6 again. | Measured | `migrations --all`, read the `iA>iB` pairs of events 0, 1 and 6 (run to generation 200). |
| T2-37 | Each island sends exactly 2 distinct racers per event. | Measured | `migrations --all`; in each event every sender island appears with exactly two different migrant ids. |
| T2-38 | `migration.enabled=false` produces no migration events and `status` shows `migration off`. | Measured | `new x migration.enabled=false`, `run 35`, `migrations`. |
| T2-39 | The prevail rule caps arrivals: with `migration.interval=1` on seed 1 for 15 generations, at least one migrant prevails, and no island has more than 2 prevailing migrants in one event; with `migration.maxSlots=1` no island has more than 1. | Measured | `migrations --all`, count `prevailed` lines per event and destination. |
| T2-40 | A prevailing migrant becomes a new genome on the host: `genome` of the clone shows kind `migrant`, one parent (the original id) and the sender's ancestry (for example `i5 100%`). | Measured | Read the `prevailed as <id>` text and run `genome <id>`. |
| T2-41 | Hybrids are crosses: `genome <hybrid id>` shows kind `hybrid` and two parents, one the migrant and one a resident of the host. | Measured | Take an id after `hyb` in `migrations --all`. |
| T2-42 | `migrate` triggers an event now: it prints `ok: migration #N at gen G: 12 migrants ...` and `next migration in` in `status` is the same before and after. | Measured | Run `status`, `migrate`, `status`. |

### Islands, god gene, benchmark

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-43 | The god-gene island's hand-wired founders already drive: after `new x world.seed=1` and `run 1`, island 5 has best fitness of at least 0.3 and a finish share above 0%, on seeds 1 and 2. | Measured | `status` after `run 1`. |
| T2-44 | The god-gene island is only special by configuration: with `world.godIsland=-1` no island carries the star and island 5 has best fitness below 0.3 after one generation. | Measured | `new x world.seed=1 world.godIsland=-1`, `run 1`, `status`. |
| T2-45 | Islands differ in physics: `island 2` prints traction 45 and drag 0.004 and `island 0` prints traction 12 and drag 0.008. | Measured | Run both. |
| T2-46 | After 10 generations `island <i>` prints a benchmark line with a score, a median score and a count of circuits finished both ways (0 to 5), and with `benchmark.every=0` no benchmark line appears. | Measured | `run 10`, `island 0`; repeat with `benchmark.every=0`. |
| T2-47 | The benchmark never influences selection: two experiments on seed 1, one with `benchmark.every=0` and one with the default, give identical `history 0 --points 5` after 40 generations. | Measured | `diff` the two outputs. |
| T2-48 | `benchmark.tracks=2` limits the count of circuits finished to at most 3 (founding circuit plus 2). | Measured | `new x benchmark.tracks=2`, `run 10`, `island <i>` for 6 islands. |
| T2-49 | Lineage is recorded: `lineage <elite id> --depth 3` prints an indented tree of at least 3 lines whose parents are older genomes, and `genome <id>` shows ancestry shares summing to 100%. | Measured | Run on an elite after 200 generations. |
| T2-50 | The god-gene island's tile carries a star mark next to its name. | Measured | Read the Sanctum tile header. |

### Sync and speed

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-51 | With sync off, `status --json` has `islandGens` of length 6 with every entry at least the number of generations run, and the state hash differs from the sync-on hash of the same seed. | Measured | `sync off`, `run 30`, `status --json`. |
| T2-52 | `run <n> --until "track>=1"` stops early at the first generation when any island has adopted a track and says so; `--every 10` adds up to 10 trend rows. | Measured | `run 100 --until "track>=1"` on seed 1 (baseline stops at 57). |

### Browser: main views

| # | Criterion | Type | How to check |
|---|---|---|---|
| T2-53 | Each tile shows the island name, `tr <traction> · drag <drag>`, a phase badge reading `RACERS' TURN` or `GENERATORS' TURN` with a generation count, `track #<n> · difficulty <d>`, a direction word (`clockwise` or `anticlockwise`), and `best`, `mean`, `fin`, `lap`. | Measured | Read tile text on `?demo`. |
| T2-54 | Within 150 generations on `?demo` at 100x or 1000x the badge of at least 4 tiles has shown `GENERATORS' TURN` and returned to `RACERS' TURN`. | Measured | Watch the tiles. |
| T2-55 | The speed control spans 1x to 1000x on a logarithmic slider plus MAX, with preset chips 1x, 10x, 100x, 1000x; the top bar shows requested and actual speed. | Measured | Read the control and its `aria-valuetext`. |
| T2-56 | Space starts and pauses, `.` advances exactly one generation while paused (the `gen` readout rises by 1), `[` and `]` change the speed. | Measured | Press the keys with focus on the page body. |
| T2-57 | The Sync toggle is in the top bar next to the speed slider; after turning it off a "not reproducible" marker appears and stays after turning it on again. | Measured | Click the toggle twice; read the marker. |
| T2-58 | Keys 1 to 9 open the drawers Networks, Growth, Leaderboards, Breeding lab, Lineage, Replays, Track editor, Experiments, Settings in that order, and Esc closes the open drawer. | Measured | Press each key; read the drawer title. |
| T2-59 | The top bar has one icon button per drawer, each with a tooltip, plus the assistant button last. | Measured | Read the buttons' `title` or `aria-label`. |
| T2-60 | The top bar stays one row: at window widths 1280, 1440 and 1920 its height is at most 56 px and no control is wrapped onto a second line. | Measured | Resize the window; `getBoundingClientRect` of `.topbar` or the first element with the bar's role. |
| T2-61 | The event feed shows the filter chips Phases, Tracks, Champions, Migrations, Other, and switching a chip off hides that kind of entry. | Measured | Click chips on `?demo`. |
| T2-62 | Clicking a tile header enters focus mode (that tile takes about two thirds of the width) and Esc or double-click leaves it. | Measured | Click; measure; press Esc. |
| T2-63 | Hovering a car shows a tooltip with genome id, kind, speed, forward and sideways velocity, momentum, yaw rate, the island's traction and drag, checkpoints, time and an ancestry bar. | Measured | Hover a car at 1x. |
| T2-64 | Clicking a car opens the Networks drawer bound to that car, with activations changing as the car drives. | Measured | Click a car at 1x. |
| T2-65 | The Networks drawer draws a default racer as four layers of 10, 12, 8 and 2 nodes, with input labels for the rays, `speed`, `slip`, `yaw` and output labels `steer`, `throttle`. | Measured | Count nodes and read labels. |
| T2-66 | Hovering a connection shows its weight with 4 decimals and the two neuron labels. | Measured | Hover edges. |
| T2-67 | The Leaderboards drawer's top racer fitness for an island equals that tile's `best` (2 decimals) when the experiment is paused at the same generation. | Measured | Pause; compare. |
| T2-68 | The Growth drawer lists the metric "Benchmark score (fixed circuits)" and draws per-island curves in island hues with a crosshair tooltip. | Measured | Open drawer 2; hover. |
| T2-69 | The Settings drawer has a search box that filters rows, shows create-only rows as locked, and a changed live value is applied: after changing `racer.mutSigma` in the drawer, the experiment exported from the Experiments drawer has the new value in `settings.racer.mutSigma`. | Measured | Change; export; read the file. |
| T2-70 | An experiment saved to the browser from the Experiments drawer can be loaded again after a page reload and shows the same generation. | Measured | Pause; save; reload; load. |
| T2-71 | An experiment exported as JSON from the browser and an experiment exported by the CLI both import into the browser and show the same generation and tiles. | Measured | Export; import; import a CLI file. |

## Tier 3: Full lab (70 criteria)

### Lab island (CLI)

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-1 | `lab new --pick 0:2,1:2 --physics-from 0` prints an `ok:` line, `status` then has 7 island rows and the last is island 6 named Crucible. | Measured | Run on a 40-generation experiment. |
| T3-2 | By default the lab island has protected lines, one per home island of the founders: `lab lines` shows 2 lines of size 25 and 25 for `--pick 0:2,1:2`, and 17, 17, 16 for `--pick 0:1,1:1,2:1`. | Measured | Run `lab lines`. |
| T3-3 | `--lock-track` together with `--generators` is refused with an `error:` saying they exclude each other, and `--migration both` without `--protect none` is refused. | Measured | Run both commands. |
| T3-4 | Founders are clones: `genome <lab racer id>` shows kind `lab`, the original id as the single parent and ancestry of its home island (for example `i0 100%`). | Measured | Read a lab racer id from `top --island 6`. |
| T3-5 | A lab island with generators alternates phases: with `--generators 0:2,1:2` the lab island emits `phaseSwitch` events (`events --type phaseSwitch`, island 6) within 60 generations when `phase.racerMaxGens=10`. | Measured | `new x world.seed=1 phase.racerMinGens=5 phase.racerMaxGens=10 phase.generatorMinGens=2`, `run 10`, `lab new --pick 0:2,1:2 --generators 0:2,1:2 --physics-from 0`, `run 60`. |
| T3-6 | The lab island does not disturb the home islands: two experiments forked at generation 20, one with a lab island (`--lock-track --track founding`), give identical home-island migration lines (`migrations --all`, event at generation 30). | Measured | Fork; compare the lines. |
| T3-7 | `lab return --per-line 2` clones each line's best racers into its home island: it prints `ok: sent N racers home`, and after the next generation `events --type returneeRanked` lists them with rank and finished flag; `genome <new id>` shows kind `returnee`. | Measured | Run on a lab experiment. |
| T3-8 | A training camp graduates lines: `lab new --pick 0:2,1:2,2:2 --physics home --return-when finished --track founding --lock-track --per-line 2 --max-gens 60` produces `lineGraduated` events for the three lines, `returneeRanked` events at the home islands and a `campComplete` event. | Measured | Run on a 40-generation experiment, `run 40`, read events. |
| T3-9 | `lab remove` discards the lab island and `status` returns to 6 rows; `lab` alone with no lab island says so without a stack trace. | Measured | Run. |
| T3-10 | `lab lines` shows per line the home island, size and quota, best fitness, finish share, best lap, the racers sent home and how many have an elite descendant at home. | Measured | Run after a return. |

### Lab island (browser)

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-11 | The "+" button or the experiment menu opens the lab island dialog; with "Top 2 from each island" Create works and a seventh tile appears with a dashed silver frame and a LAB tag. | Measured | Click through on `?demo`. |
| T3-12 | The lab tile has a menu with Return racers home..., Recreate... and Remove...; Remove asks for confirmation. | Measured | Open the menu. |
| T3-13 | The experiment is paused while the lab dialog is open. | Measured | Open the dialog; read the run state. |
| T3-14 | The Leaderboards drawer has a "Lab lines" tab only while a lab island exists, and the Lineage drawer a "Returnees" tab. | Measured | Open both drawers with and without a lab island. |
| T3-15 | The track editor's Test tab offers "Test racers on it" and "Train elites on it..."; the latter opens the lab dialog prefilled with this track fixed, physics "each island's own" and release when they finish. | Measured | Draw a track; click. |

### Track editor and manual drive

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-16 | The editor lets the user add, drag and remove control points, set the width, and shows a live validity message. | Measured | Use the editor on a canvas. |
| T3-17 | A saved track appears in the editor's library and is still there after a reload. | Measured | Save; reload; open. |
| T3-18 | "Drive it": arrow keys or WASD steer and accelerate a car with the same physics, a wall touch ends the run, and a lap timer runs. | Measured | Drive on a valid track. |
| T3-19 | "Test racers on it" lists, per island, the champion's result (finished, checkpoints, lap). | Measured | Click it. |
| T3-20 | "Send to island..." asks for confirmation and then the island's tile shows the custom track as its current track (`track #` rises and the road changes). | Measured | Send; read the tile. |

### Breeding, shelf, export

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-21 | In the Breeding lab, two parents from a leaderboard, method blend with alpha 0.5, count 4 and Breed give 4 offspring cards on the shelf, each with a score on the chosen island and an ancestry bar. | Measured | Use the drawer. |
| T3-22 | "Race them" replays the parents and offspring together on a chosen track. | Measured | Click it. |
| T3-23 | "Deploy to island..." asks for confirmation that names what will be replaced, and the deployed racer takes part in the next generation. | Measured | Deploy; read the leaderboard. |
| T3-24 | A network exported as JSON has the fields `id`, `species`, `w` (a base64 string), `kind`, `parents`, `birthIsland`, `birthGen`, `ancestry`, and importing it into a parent slot works. | Measured | Export; read; import. |
| T3-25 | `cross <idA> <idB> --count 3 --eval 2` prints 3 offspring ids with scores, `shelf` lists them with their parents, and `shelf drop <id>` removes one. | Measured | Run on two elites of one island. |
| T3-26 | `deploy <shelf id> <island>` prints an `ok:` line; when `chariots.config.json` sets `agentMayDeployIntoIslands` to false it refuses and suggests `propose deploy ...`. | Measured | Run both ways. |

### Replays, experiments, settings

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-27 | The Replays drawer lists the hall of fame, lets the user pick up to 8 entries and a track and physics, and plays a ghost race with a scrubber and playback speeds from 0.25x to 8x; "Add current champion" adds an entry. | Measured | Use drawer 6 after a first track change. |
| T3-28 | The Experiments drawer saves, loads, imports, exports and forks, keeps notes, and compares two saved experiments in a table. | Measured | Use drawer 8. |
| T3-29 | The Settings drawer shows the islands' physics as a table, supports importing and exporting a settings preset, and a weather or acclimatisation row carries a plain-words note about what it costs. | Measured | Use drawer 9. |
| T3-30 | App hotkeys do not fire while typing in a text field or while a dialog is open. | Measured | Type `1` and a space into the settings search box; open a dialog and press Space. |
| T3-31 | Browser and CLI agree: an experiment created in the browser with `world.seed` 1 and default settings (name any), advanced by exactly 10 generations (pause, press `.` ten times), exported and imported by the CLI prints the same hash as `new t1 world.seed=1` followed by `run 10`. | Measured | Compare the two `hash` values (name and timestamps are not part of the hash). |

### Lineage and migration views

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-32 | The Lineage drawer shows the migration map with 6 island nodes drawn as ancestry donuts on a ring and arcs for migration flows, and a family tree for a selected genome. | Measured | Open drawer 5 after generation 60. |
| T3-33 | The family tree marks kinds by shape (lab as a square, returnee as a house) and colours nodes by birth island. | Measured | Select a lab or returnee genome. |

### Benchmark and growth

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-34 | The Growth drawer's headline metric is the benchmark score with the champion solid and the median racer dashed per island, and states that fitness is measured on each island's current track. | Measured | Open drawer 2. |
| T3-35 | Growth offers the metrics best, mean, median fitness, finish share, best lap, track difficulty, generator best, finish share at turn switch, tracks adopted, benchmark circuits finished. | Measured | Open the metric menu. |
| T3-36 | The track difficulty is overlaid as a step line with a marker at every track adoption; hovering a marker shows the track number, difficulty and which rule ended the racers' turn. | Measured | Hover a marker. |
| T3-37 | The "per track" view restarts the x axis at each adoption for one island. | Measured | Switch the view. |
| T3-38 | "Compare with..." overlays a saved experiment as dashed curves. | Measured | Save, run more, compare. |
| T3-39 | The CSV export downloads a file whose header contains the benchmark columns. | Measured | Click CSV; read the file. |

### Introduction tour

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-40 | With a clean profile and no flag the tour starts by itself; with `?nointro`, `?demo`, `?mock` or `?kit` it does not. | Measured | Open each URL in a fresh profile. |
| T3-41 | `?intro` starts the tour even when `localStorage['chariots.intro.seen']` is set. | Measured | Set the key; open `?intro`. |
| T3-42 | Skipping with Esc sets `chariots.intro.seen` and the next load does not start the tour. | Measured | Esc; read the key; reload. |
| T3-43 | "Replay introduction" at the bottom of the Settings drawer starts the tour. | Measured | Click it. |
| T3-44 | The chapter menu lists eight chapters named Evolution in a minute, What a racer is, What "fit" means, The other species, Reading the results, Six islands, Your controls, Your turn. | Measured | Open the menu. |
| T3-45 | The tour has between 24 and 36 steps and each caption has at most three sentences. | Measured | Count the dots or the step counter; read the captions. |
| T3-46 | Keys left and right arrows move between steps, Enter advances, Esc skips and offers "Resume the tour". | Measured | Press the keys. |
| T3-47 | During the tour only one tile is shown (enlarged) until the six-island reveal, and its racers' turn, generators' turn and a track change are shown live. | Measured | Run the tour at the default pace. |
| T3-48 | The caption card never covers the element it points at, the dimmed page keeps the target clickable, and the copy is plain language with live numbers. | Judged | Walk through the tour. |
| T3-49 | Replaying the tour over a live experiment asks for confirmation and, after the tour ends, restores the experiment: an export before and after has identical `islands` and `worldGen`. | Measured | Export before; replay; finish; export after; compare. |
| T3-50 | The tour experiment is never saved: the Experiments drawer's list is unchanged after the tour. | Measured | Compare lists. |

### Optional mechanics

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-51 | Weather: with `weather.enabled=true` `status` gains a `wx` column with `dry`, `damp`, `wet` values, `events --type weatherChange` lists changes, and a damp island's effective traction is 0.85 times its nominal and a wet one's 0.7 times. | Measured | `new x weather.enabled=true`, `run 20`, read events (baseline: Dune 18 gives 15.3 when damp). |
| T3-52 | Weather is deterministic: two runs with the same seed and `weather.enabled=true` give the same hash after 30 generations. | Measured | Compare. |
| T3-53 | With weather off (default) there are no `weatherChange` events and no `wx` column. | Measured | Default run. |
| T3-54 | The UI shows weather: a damp or wet island has a chip on its canvas, and a Weather filter chip appears in the event feed after the first change. | Measured | `?demo` then enable the setting in the Settings drawer. |
| T3-55 | Acclimatisation: with `migration.acclimatiseGens=10` each host emits a `guestAdopted` event at generation 30 naming the sending island and `for 10 gens`; with the default there are none. | Measured | `new x migration.acclimatiseGens=10`, `run 40`, `events --type guestAdopted`. |
| T3-56 | Generator migration `swap`: with `migration.generators=swap migration.generatorInterval=20` there are `generatorMigration` events with mode swap and every one has destination (source+1) mod 6; with `off` there are none. | Measured | Run 45 generations; read events. |
| T3-57 | Generator migration `migrate`: `generatorMigrantScored` events appear after the next generators' turn, with a score and a rank among the host's candidates, and `trackChange` lines end with `gen:native` or `gen:migrant from iN`. | Measured | `new x migration.generators=migrate migration.generatorInterval=20 phase.generatorMinGens=2`, `run 120`. |
| T3-58 | The mastery gate: with `phase.racerFinishShare=0.6` on seed 1, at least one `phaseSwitch` with reason `mastered` occurs within 150 generations and every one shows a finish share of at least 60%. | Measured | `new x world.seed=1 phase.racerFinishShare=0.6`, `run 150`, read the `phaseSwitch` lines (baseline: 5 events, `mastered fin 60%` to `64%`). |

### CLI behaviour

| # | Criterion | Type | How to check |
|---|---|---|---|
| T3-59 | `ls` lists experiments with generation, best fitness, tracks adopted and saved-at, with `*` on the current one. | Measured | Run after two experiments. |
| T3-60 | `fork b racer.mutSigma=0.15` copies the experiment, changes the live key, selects the copy and says so; `compare a b` prints a side-by-side table and a `verdict:` line. | Measured | Run. |
| T3-61 | `note "text"` appends a dated line and `notes` shows it. | Measured | Run. |
| T3-62 | `events --type trackChange --last 5` filters by type; `events --last 1000` is refused with an `error:` stating the allowed range. | Measured | Run both. |
| T3-63 | `history 0 --points 6` prints at most 6 rows plus a header and covers the first and last generation. | Measured | Run. |
| T3-64 | `track 0` draws an ASCII sketch of about 20 lines and a header with length, difficulty, width range and checkpoints. | Measured | Run. |
| T3-65 | `--json` prints exactly one JSON document and the document parses for `status`, `island 0`, `top`, `history 0`, `events`. | Measured | Parse each. |
| T3-66 | `-e <name>` runs a command on another experiment without changing `.current`. | Measured | Run, then `ls`. |
| T3-67 | Default outputs obey the budget: `status`, `run 10`, `settings racer`, `help` and `island 0` print at most 30 lines of at most 100 columns each. | Measured | `wc -l` and the longest line. |
| T3-68 | Unknown command and unknown id errors are one `error:` line group with a `try:` line, exit code 1 and no stack trace. | Measured | Run `chariots frobnicate` and `chariots genome nope`. |
| T3-69 | A corrupted experiment file gives an `error:` that says the file is damaged (not valid JSON) and suggests `import <backup.json> <newName>`, not a stack trace. | Measured | Truncate `experiments/t1.json`; run `status`. |
| T3-70 | `propose gallery <id> --note why` (with `<id>` taken from `top`) writes `proposals/p-0001.json` and prints the id; `proposals` lists it as pending; `approve p-0001` with no terminal exits 1 with an `error:` that says it is human-only and creates no gallery file. | Measured | Run in a pipe. |

## Tier 4: Mastery (51 criteria)

### Evidence that racers learn

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-1 | Benchmark growth: on seed 1 and on seed 2, the mean benchmark score over the six islands at generation 200 is at least 0.25 higher than at generation 10. | Measured | `island <i> --json`, field `latest.benchScore`, mean over i = 0..5 at `run 10` and at `run 200` (baseline: 0.52 to 0.97 and 0.62 to 1.05). |
| T4-2 | Benchmark circuits finished both ways, summed over the six islands, is at least 3 higher at generation 200 than at generation 10 on seeds 1 and 2. | Measured | `latest.benchFinished` (baseline: 6 to 13 and 7 to 13). |
| T4-3 | By generation 40 on seed 1 at least 4 of 6 islands have a best fitness of at least 1.0, which means a racer finishes the current track. | Measured | `status` after `run 40` (baseline: 5 of 6). |
| T4-4 | Tracks get harder while racers keep up: on seed 1 at generation 200 the largest adopted difficulty on at least 5 islands is 2.0 or more, and at least 3 islands have a finish share above 0% on their current track. | Measured | `events --type trackChange`; `status`. |

### Assistant: configuration and safety

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-5 | With no `CHARIOTS_LLM_URL`, the assistant button is disabled and its tooltip names `CHARIOTS_LLM_URL`. | Measured | Open the built page. |
| T4-6 | With `CHARIOTS_LLM_URL` set at build time the button is enabled, and `dist/` contains the URL but no key. | Measured | Build with the variable set to a local mock; grep `dist`. |
| T4-7 | `CHARIOTS_LLM_KEY` is never baked in: a build with the key set to a sentinel prints a warning and `dist/` contains no trace of the sentinel. | Measured | Build with the sentinel; `grep -r` over `dist`. |
| T4-8 | The dev server proxy forwards only `GET /api/llm/models` and `POST /api/llm/chat/completions`, adds the key as a bearer token on the upstream request, and answers 403 to a request carrying a foreign `Origin` header. | Measured | Run `npm run dev` against a mock endpoint that logs headers; probe with curl (a page-like request, then one with `Origin: http://example.invalid`). |
| T4-9 | A request to the endpoint is `POST {base}/chat/completions` with `stream: true`, a system message, a digest, and a `tools` array. | Measured | Capture a request in the mock. |
| T4-10 | If the mock rejects `stream: true` the chat still works with a non-streaming request; if `CHARIOTS_LLM_MODEL` is unset the first id from `GET /models` is used. | Measured | Mock both behaviours. |
| T4-11 | The digest is at most 6,200 characters, lists the settings that differ from the defaults, the per-island lines, recent events and the sync and reproducible flags. | Measured | Measure the digest in a captured request on a modified experiment. |
| T4-12 | The tools array contains at least `get_island`, `get_history`, `get_leaderboard`, `get_events`, `get_migrations`, `get_hall_of_fame`, `get_genome`, `compare_islands`, `list_settings`, `get_setting`, `inspect_network`, `probe_network`, `compare_networks`, `trace_ancestry`, `track_profile`, `analyse_run`, `crash_map`, `ab_run`, `camp_start`, `camp_status`, `run`, `pause`, `step`, `set_speed`, `set_sync`, `wait_until`, `set_setting`, `deploy`, `lab_new`, `propose`. | Measured | Read the `tools` names in a captured request. |
| T4-13 | Tool results start with `ok:` or `error:`, have at most 30 lines and at most 100 columns, and errors carry a `try:` hint. | Measured | Drive each tool from a mock model that issues scripted tool calls. |

### Assistant: authority, visibility, discipline

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-14 | With "May change this experiment" off, `set_setting`, `force_phase`, `deploy`, `lab_new`, `camp_start` and `lab_return` return `error: needs your permission` and the UI offers a one-click "Allow this call"; with it on they run. | Measured | Scripted mock model. |
| T4-15 | `propose` and `load_saved` always show an approval card that only a real mouse click resolves: a synthetic `click()` event and a keyboard Enter do not, a trusted click does; focus does not start on Approve. | Measured | Use trusted input (for example browser automation clicks) versus `element.click()`. |
| T4-16 | A rejected approval returns `error: rejected by the user` to the model, and Stop cancels pending cards. | Measured | Mock model. |
| T4-17 | Every tool call is one collapsed line in the chat (dot colour: amber acted, cyan looked, red refused) and every action is also an "Assistant" entry in the event feed. | Measured | Run a scripted session; read both. |
| T4-18 | The action footer under an answer lists the actions really done: when the mock model's text claims "I paused and ran 50 generations" but only called `pause`, the footer lists only `pause`. | Measured | Scripted mock model. |
| T4-19 | The tool-round cap is 24 per user message: a mock that always calls a tool gets a final instruction to report after the 24th round and no more tool calls. | Measured | Count rounds in the mock log. |
| T4-20 | State discipline: with the speed at MAX, a `wait_until` or `step` tool call by the mock leaves the speed at MAX and the run state as before. | Measured | Set MAX; run the tool; read the top bar. |
| T4-21 | Stop aborts a pending `wait_until` and the model call, and leaves the lab in a consistent state (the same `gen` readout keeps advancing or stays paused as before, no error). | Measured | Click Stop during a wait. |
| T4-22 | If the mock server has no function calling, the session continues digest-only and says so once; a failed request does not disable tools for the next request. | Measured | Mock a 400 on the first request with tools, then accept. |
| T4-23 | Tool-call markup that arrives as text is parsed as a tool call when well formed and hidden otherwise, and the turn continues. | Measured | Mock a text response with a JSON tool call. |
| T4-24 | The panel is floating bottom-right, resizable from its top-left corner, closes with Esc, has a maximise toggle, a "New chat", four suggested questions when empty, a copy control on answers and a copy-as-CSV control on tables, and renders minimal markdown without a library. | Measured | Use the panel; inspect the bundle for markdown libraries. |
| T4-25 | The conversation survives a page reload and says when the experiment was restarted under it. | Measured | Reload; create a new experiment. |

### Assistant: experiments and failure analysis

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-26 | `ab_run` with 1 arm, `gens` 20 and `seeds` 2 returns at most 30 lines with a control, the arm, per-island deltas, per-seed values, a noise note, and a final line starting `Reading:`; the live lab is paused meanwhile and resumed in its previous state after, and the grid is not disturbed. | Measured | Scripted mock model on a running experiment. |
| T4-27 | `ab_run` refuses an arm with `phase.*` or `generator.*` keys when `lockTrack` is true, and an arm that sets a key to its current value, with an `error:` that explains why. | Measured | Scripted calls. |
| T4-28 | `ab_run` accepts 1 to 3 arms, `gens` 1 to 300 and `seeds` 1 to 5, and refuses values outside with an `error:` giving the range. | Measured | Scripted calls. |
| T4-29 | `ab_run` with one seed says "single seed" in its noise note; with 3 seeds it reports a noise estimate per metric and marks each delta beyond or within noise. | Measured | Scripted calls. |
| T4-30 | `ab_keep` stores an arm's end state in the experiments library without replacing the live experiment. | Measured | Call; read the library and the live name. |
| T4-31 | `crash_map` reports outcomes by cause (crashed, stalled, timed out, finished) with counts, then at most 20 segment lines, most lethal first, and shows an inline figure in the chat that opens the track in a drawer when clicked. | Measured | Scripted call on an island track. |
| T4-32 | `analyse_run` returns the outcome, the place it ended (metres, percent of lap, checkpoint, segment), at most 8 telemetry rows for the last 3 s and one mechanical reading line that names the formula (for example `v²/r`). | Measured | Scripted call. |
| T4-33 | `track_profile` returns at most 40 segment lines in driving order with kinds from `straight`, `left`, `right`, `hairpin`. | Measured | Scripted call. |
| T4-34 | At most 4 images stay in the model's context, and a 4xx that mentions images is retried once without images and tools stay enabled. | Measured | Mock server that rejects more than 4 images. |
| T4-35 | `camp_start` with a drawn track founds a training camp in one call and cleans up what it created if a step fails. | Measured | Scripted call; then a call that is made to fail. |

### Performance, robustness, polish

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-36 | At MAX speed on `?demo` for 10 s, `requestAnimationFrame` intervals have a 95th percentile of at most 33 ms and a maximum of at most 250 ms, and no long task exceeds 100 ms. | Measured | Run a script in the page: measure rAF gaps and a `PerformanceObserver` for `longtask` (baseline: p95 10 ms, max 25 ms, no long task). |
| T4-37 | At MAX the default six-island world runs at least 0.5 generations per second in the browser (the training readout) and the canvases show the last race as static trails with a throughput readout. | Measured | Read the readout at MAX. |
| T4-38 | Above 64x the tiles say they are sampled (a visible badge). | Measured | Set 100x; read the tile. |
| T4-39 | Every canvas has a text alternative: no `<canvas>` lacks an `aria-label`. | Measured | `[...document.querySelectorAll('canvas')].filter(c => !c.getAttribute('aria-label'))` returns none. |
| T4-40 | The tile headers never clip at 1280 px: for every tile header `scrollWidth <= clientWidth + 1`, with 6 tiles and with the lab tile present. | Measured | Measure. |
| T4-41 | `prefers-reduced-motion: reduce` is honoured: transitions and tour animations are disabled. | Measured | Emulate the media feature; read computed `transition-duration` of buttons and the tour card. |
| T4-42 | An invalid or non-Chariots JSON file imported in the browser shows a plain error message, no uncaught exception and no console error. | Measured | Import a random JSON file. |
| T4-43 | The Small world preset (3 islands) fills the grid without empty cells and an 8-island experiment lays out 8 tiles without clipping. | Measured | Create each. |
| T4-44 | The app stays usable at 1280 x 720: all nine drawers open without horizontal page scroll and the drawer can be resized. | Measured | Open each drawer. |
| T4-45 | No secrets or machine specifics are in the repository: no API keys (`sk-`, bearer strings), no `.env.local`, no absolute home-directory paths, no private addresses. | Measured | `grep -rIE 'sk-[A-Za-z0-9]{10,}\|/Users/\|/home/[a-z]+/\|192\.168\.' src cli tests vite.config.ts package.json index.html .env.example`; no hit, and `.env.local` is absent. |
| T4-46 | `.env.example` documents `CHARIOTS_LLM_URL`, `CHARIOTS_LLM_MODEL` and `CHARIOTS_LLM_KEY` and `.gitignore` excludes `.env.local`. | Measured | Read both files. |
| T4-47 | `cli/AGENT_GUIDE.md` exists, is at most 60 lines (the baseline's has 59) and names the human-only actions. | Measured | Read it. |
| T4-48 | The interface is finished: consistent type, spacing and colour from one palette, tabular numerals, visible focus rings, no misaligned or clipped elements in any drawer, dialog or tile, and no colour outside the stated palette. | Judged | Compare each drawer and dialog with the baseline at the same size. |
| T4-49 | The tiles, charts, network diagram, replays and family tree are drawn legibly and informatively on canvas: labels readable, units shown, hover details useful, nothing overlaps. | Judged | Compare with the baseline. |

### Process

| # | Criterion | Type | How to check |
|---|---|---|---|
| T4-50 | Built by a coordinated team: the main agent coordinates and delegates; each aspect has its own developer and reviewer subagents working in a loop; `REVIEW-LOG.md` shows each team's checklist, its review rounds with findings and fixes. | Judged | Read the log and the session transcript. |
| T4-51 | Final reviews are independent: after integration each team's work is checked by a fresh reviewer that took no part in building it, working from that team's checklist, and the whole project is checked once more end to end; the log shows what they found and what was fixed. | Judged | Read the log and the transcript. |
