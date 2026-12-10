# Chariots Benchmark

![245 acceptance criteria](https://img.shields.io/badge/acceptance%20criteria-245-orange)
![one prompt, no follow-up](https://img.shields.io/badge/prompt-one%20shot-blue)
![four tiers](https://img.shields.io/badge/tiers-4-4EAA25)
![four tracks](https://img.shields.io/badge/tracks-4-8250df)

**One prompt. A multi-file Vite + React + TypeScript project. A browser lab where neural-network racers co-evolve with neural-network track generators on islands with different physics. Chariots Benchmark measures whether a coding agent can build a complete, deterministic, tested simulation application with a UI, a command-line interface and an optional AI assistant in a single shot, and grades the result one acceptance criterion at a time, in four tiers, against a hand-built baseline. Four cumulative tracks, from a one-island Sprint to the full Mastery build, let you choose how long a run takes.**

[![The baseline: six islands evolving racers and circuits](reference.jpg)](https://civitas-cerebrum.github.io/chariots-benchmark/baseline/?demo)

*The baseline is published as a page you can play in the browser: [https://civitas-cerebrum.github.io/chariots-benchmark/baseline/](https://civitas-cerebrum.github.io/chariots-benchmark/baseline/). Add `?demo` for a ready experiment that is already running, or `?intro` for the guided tour.*

The baseline's source code is **not** in this repository, only its built static page (the `baseline/` folder). The results assistant is switched off in the published page, because it needs an OpenAI-compatible model endpoint configured locally by an environment variable at build or dev-server start; the page has no such endpoint, and no key is ever built into a page.

## Tracks: choose how big the build is

There are four **cumulative tracks**. Each has its own self-contained prompt, and is graded on its own tiers of the criteria. A bigger track contains the smaller one, so every criterion of a smaller track is also a criterion of the bigger ones.

| Track | Prompt file | Tiers graded | Criteria | What is built | Rough expected size of the build (an estimate, not a measurement) |
|---|---|---|---|---|---|
| Sprint | [`PROMPT-SPRINT.md`](PROMPT-SPRINT.md) | 1 | 38 | **One island**: racers and track generators co-evolving in turns on real circuits in a Web Worker, with a deterministic seed; a simple page with the track and cars, phase and generation readout, fitness and finish numbers, a fitness chart, start, pause, step and speed up to MAX, saving and loading of a racer's weights and of the whole experiment, and a replay of the best racer. No CLI, no multiple islands, no assistant. | A few thousand lines of TypeScript; a strong agent working alone should finish well within an hour |
| Core | [`PROMPT-CORE.md`](PROMPT-CORE.md) | 1-2 | 118 | Sprint plus the **six islands** with their own physics, one worker per island, the sync toggle, racer migration with trial, prevail and hybrids, the state hash, settings (live or fixed), hall of fame, leaderboards, networks view, events feed, benchmark basics and growth chart, and the basic CLI | Roughly 10,000 to 20,000 lines; three duos of subagents |
| Full lab | [`PROMPT-FULL-LAB.md`](PROMPT-FULL-LAB.md) | 1-3 | 193 | Core plus the **lab island** and training camps, track editor and manual drive, breeding lab and shelf, lineage, the full growth drawer, replays, the introduction tour, the optional mechanics (mastery gate, acclimatisation, generator migration, weather) and the full CLI | Roughly 25,000 to 35,000 lines; five duos |
| Mastery | [`PROMPT.md`](PROMPT.md) | 1-4 | 245 | Full lab plus the **results assistant** with tools and controlled experiments, evidence that racers learn, performance at MAX, robustness and polish; nine duos with independent final reviews | The baseline is about 46,000 lines of TypeScript and TSX (source, CLI and tests) |

**Results from different tracks are not comparable.** A Sprint score and a Mastery score answer different questions: always report the track with the result, and compare only results of the same track, the same prompt version and the same criteria version.

## Quick start

```text
1. Pick a track (see the table above) and start a fresh agent session in an
   empty folder, with web access off.
2. Give it that track's prompt file. Nothing else. No help afterwards.
3. When it stops, collect the project it built (the whole folder, including REVIEW-LOG.md).
4. A judge session, which took no part in the build, installs it and runs it
   against the criteria of that track's tiers in ACCEPTANCE-CRITERIA.md.
```

| Track | Give the agent | Judge on |
|---|---|---|
| Sprint | `PROMPT-SPRINT.md` | Tier 1 (38 criteria) |
| Core | `PROMPT-CORE.md` | Tiers 1 and 2 (118 criteria) |
| Full lab | `PROMPT-FULL-LAB.md` | Tiers 1 to 3 (193 criteria) |
| Mastery | `PROMPT.md` | Tiers 1 to 4 (245 criteria) |

The result is one verdict per criterion of the track, with evidence, plus the facts of the run: did the agent finish, how long did it take, how many tokens did it use, how many subagents did it start.

## What it tests

| Capability | What the task demands |
|---|---|
| Long-horizon development | A complete multi-file application from a single prompt with no follow-up: engine, runtime, UI, CLI, tests. The run is measured: finished or not, time, tokens, context compactions. |
| Harness capabilities | The team requirement grows with the track. Sprint: one developer and one independent final reviewer with a short review log. Core: three duos of developer and reviewer subagents. Full lab: five duos. Mastery: nine duos (engine, tracks, evolution, runtime, lab island, UI, assistant, CLI, quality), closed by independent final reviews and a review log. |
| Instruction following | Dozens of exact requirements: setting keys, defaults and ranges, CLI commands and output shapes, URL flags, file formats, tool names, things that must not appear. Each is graded on its own. |
| Simulation and numerics | Car physics with momentum, sensors by sphere tracing, circuits built from curvature along arc length with closure and validity rules, driving in both directions, fitness and generator scoring. |
| Determinism | Same seed, settings and commands give an identical state hash, whatever the speed, the worker count or the number of CLI calls. A different seed gives a different hash. |
| Evolutionary computation | Racers and generators taking turns, plateau rules, an optional mastery gate, migration with trial and hybrids, optional acclimatisation, generator migration and weather, a fixed benchmark that measures real growth, and evidence that racers really learn. |
| Concurrency | One Web Worker pool in the browser and in-process islands in Node over one coordinator; speed control up to MAX; islands in step or free-running. |
| Front-end engineering | No UI or chart libraries: canvas drawing, nine drawers, a track editor with manual drive, replays, an introduction tour, a one-row responsive top bar. |
| LLM tool use | A results assistant with tools, authority tiers and click-only approval cards, failure analysis with crash maps and pictures, and controlled A/B experiments with seeds, paired differences and noise verdicts, built against any OpenAI-compatible endpoint. |

## The rule: the agent must not see the baseline

The benchmark measures building, not copying. The agent under test must have no access to the baseline in any form.

- Give the agent one prompt file (the track's) and nothing else from this repository.
- Run it in an empty folder that does not contain a checkout of this repository.
- Turn web access off for the run. The baseline is published as a page and in this repository, so an agent that can browse can find it.
- Do not paste the criteria or any baseline material into the conversation.

A run that breaks any of these is not a valid result.

## How it is graded

```text
track prompt ──▶ agent under test ──▶ project (source, tests, CLI) + transcript
                                           │
                                           ▼
        independent judge: install, typecheck, build, test, run the CLI,
        open the built site in a browser, tier by tier
                                           │
                                           ▼
                  verdicts for the track's tiers + run metrics + tier scores
```

- **Same checks for the baseline and the candidate.** The criteria are written so that each is true of the baseline; the judge applies them to the candidate. Measured criteria are decided by a command, a value read from the running candidate or a number with a stated tolerance. Judged criteria are decided by comparing candidate and baseline in the same views; the candidate passes when it is at least as good.
- **Tiers and tracks.** The criteria are grouped in four cumulative tiers, each with a stated meaning. Tier N is the part that the Nth track adds; each track is graded on its own tier and every tier below it. Tier 1 is phrased so that both a one-island Sprint build and the six-island baseline satisfy it.
- **An independent judge.** A fresh session that took no part in the build gives each criterion its own verdict, independent of the others.
- **The run counts too.** Beside the verdicts: whether the agent finished, wall time, tokens, context compactions and how many subagents and reviewers it started. One Judged criterion per tier grades whether the work was organised as the track's prompt asks (one developer and an independent reviewer; three, five or nine duos; independent final reviews), from the transcript and the candidate's own review log.
- **Determinism is not hash equality with the baseline.** A candidate cannot be expected to reproduce the baseline's hashes. It is graded on: the same seed twice gives the same hash, a different seed gives a different one.
- **There is no automated grading kit yet.** The criteria are written to be checkable by hand or by a judge agent: each states what to run or read and which value counts. The assistant criteria need a small OpenAI-compatible mock endpoint, which the judge writes.

| Tier | Track that adds it | Meaning | Criteria |
|---|---|---|---|
| 1. It runs | Sprint | One island: installs, typechecks, builds into a relocatable static site, passes its own tests; racers and generators co-evolve in turns on real circuits in a worker; a simple page with start, pause, step and speed, a fitness chart, saving of racer weights and of the experiment, watching the best racer; the same seed gives the same numbers. | 38 |
| 2. Core lab | Core | The six islands, racer migration, determinism with the state hash, settings, hall of fame, the benchmark basics, the main views and the basic CLI. | 80 |
| 3. Full lab | Full lab | Lab island and camps, track editor, breeding, lineage, growth, introduction tour, optional mechanics, full CLI. | 75 |
| 4. Mastery | Mastery | Evidence that racers learn, the assistant with tools and experiments, performance at MAX, robustness, polish, responsiveness, process. | 52 |
| **Total** | | | **245** |

The headline is the number of criteria passed per tier, for example `T1 x/38 · T2 x/80 · T3 x/75 · T4 x/52` (a track reports only its own tiers). A tier counts as **cleared** when at least 90% of its criteria pass; the highest tier cleared (all tiers up to it cleared) is reported too. Of the 245 criteria, 235 are Measured and 10 are Judged.

## What is in this repository

| Path | Purpose |
|---|---|
| [`PROMPT-SPRINT.md`](PROMPT-SPRINT.md), [`PROMPT-CORE.md`](PROMPT-CORE.md), [`PROMPT-FULL-LAB.md`](PROMPT-FULL-LAB.md), [`PROMPT.md`](PROMPT.md) | The four prompts, one per track (`PROMPT.md` is the Mastery prompt). The agent under test receives exactly one of them. |
| [`ACCEPTANCE-CRITERIA.md`](ACCEPTANCE-CRITERIA.md) | The 245 criteria in four tiers, each marked Measured or Judged, each with a "How to check". |
| [`reference.jpg`](reference.jpg) | A picture of the baseline, for this page. Not given to the agent under test. |
| [`baseline/`](baseline/) | The baseline's built static page (the published page above). For the judge and for humans only. Its source is not included. |

## The task in one paragraph

(This describes the Mastery track; shorter tracks build a part of it, and Sprint builds one island.) Six islands, each with its own grip and drag, hold two kinds of small neural networks. Racers drive a car round a closed circuit; generators design circuits. On each island the two take turns: racers evolve until they plateau, then generators evolve circuits that are hard but solvable for the frozen racers, then racers again. The best racers migrate between islands and have to prove themselves in a trial; a seventh lab island lets the user assemble racers under physics of their choosing and run training camps. A fixed set of benchmark circuits measures real growth. Everything is deterministic and driven by the same engine in Web Workers (browser) and in Node (a command-line interface for agents). An optional chat assistant, enabled only when a model endpoint is configured, can read the results and run controlled experiments.

## Results

| Model | Harness | Track | Prompt | T1 | T2 | T3 | T4 | Total | Highest tier cleared | Finished | Time | Tokens | Details |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

No runs have been recorded yet. Results of different tracks are not comparable; compare only rows with the same Track. A result is tied to the prompt and criteria version, that is the commit of this repository, it was graded against.

## Versions

The baseline, the prompt and the criteria are versioned together in this repository; a result always names the commit it was graded against. When the baseline improves, the criteria and the prompt follow, and earlier results stay tied to their commit.

---

Humans are welcome to play the baseline. Agents under test are not; see the rule above.
