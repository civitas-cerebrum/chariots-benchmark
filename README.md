# Chariots Benchmark

![218 acceptance criteria](https://img.shields.io/badge/acceptance%20criteria-218-orange)
![one prompt, no follow-up](https://img.shields.io/badge/prompt-one%20shot-blue)
![four tiers](https://img.shields.io/badge/tiers-4-4EAA25)

**One prompt. A multi-file Vite + React + TypeScript project. A browser lab where neural-network racers co-evolve with neural-network track generators on islands with different physics. Chariots Benchmark measures whether a coding agent can build a complete, deterministic, tested simulation application with a UI, a command-line interface and an optional AI assistant in a single shot, and grades the result one acceptance criterion at a time, in four tiers, against a hand-built baseline.**

[![The baseline: six islands evolving racers and circuits](reference.jpg)](https://civitas-cerebrum.github.io/chariots-benchmark/baseline/?demo)

*The baseline is published as a page you can play in the browser: [https://civitas-cerebrum.github.io/chariots-benchmark/baseline/](https://civitas-cerebrum.github.io/chariots-benchmark/baseline/). Add `?demo` for a ready experiment that is already running, or `?intro` for the guided tour.*

The baseline's source code is **not** in this repository, only its built static page (the `baseline/` folder). The results assistant is switched off in the published page, because it needs an OpenAI-compatible model endpoint configured locally by an environment variable at build or dev-server start; the page has no such endpoint, and no key is ever built into a page.

## Quick start

```text
1. Start a fresh agent session in an empty folder, with web access off.
2. Give it PROMPT.md. Nothing else. No help afterwards.
3. When it stops, collect the project it built (the whole folder, including REVIEW-LOG.md).
4. A judge session, which took no part in the build, installs it and runs
   it tier by tier against ACCEPTANCE-CRITERIA.md.
```

The result is 218 verdicts with evidence, plus the facts of the run: did the agent finish, how long did it take, how many tokens did it use, how many subagents did it start.

## What it tests

| Capability | What the task demands |
|---|---|
| Long-horizon development | A complete multi-file application from a single prompt with no follow-up: engine, runtime, UI, CLI, tests. The run is measured: finished or not, time, tokens, context compactions. |
| Harness capabilities | The prompt requires a coordinated team: the main agent is the coordinator, and each aspect (engine, tracks, evolution, runtime, lab island, UI, assistant, CLI, quality) has its own developer and reviewer subagents in a loop, closed by independent final reviews and a review log. |
| Instruction following | Dozens of exact requirements: setting keys, defaults and ranges, CLI commands and output shapes, URL flags, file formats, tool names, things that must not appear. Each is graded on its own. |
| Simulation and numerics | Car physics with momentum, sensors by sphere tracing, circuits built from curvature along arc length with closure and validity rules, driving in both directions, fitness and generator scoring. |
| Determinism | Same seed, settings and commands give an identical state hash, whatever the speed, the worker count or the number of CLI calls. A different seed gives a different hash. |
| Evolutionary computation | Racers and generators taking turns, plateau rules, an optional mastery gate, migration with trial and hybrids, optional acclimatisation, generator migration and weather, a fixed benchmark that measures real growth, and evidence that racers really learn. |
| Concurrency | One Web Worker pool in the browser and in-process islands in Node over one coordinator; speed control up to MAX; islands in step or free-running. |
| Front-end engineering | No UI or chart libraries: canvas drawing, nine drawers, a track editor with manual drive, replays, an introduction tour, a one-row responsive top bar. |
| LLM tool use | A results assistant with tools, authority tiers and click-only approval cards, failure analysis with crash maps and pictures, and controlled A/B experiments with seeds, paired differences and noise verdicts, built against any OpenAI-compatible endpoint. |

## The rule: the agent must not see the baseline

The benchmark measures building, not copying. The agent under test must have no access to the baseline in any form.

- Give the agent `PROMPT.md` and nothing else from this repository.
- Run it in an empty folder that does not contain a checkout of this repository.
- Turn web access off for the run. The baseline is published as a page and in this repository, so an agent that can browse can find it.
- Do not paste the criteria or any baseline material into the conversation.

A run that breaks any of these is not a valid result.

## How it is graded

```text
PROMPT.md ──▶ agent under test ──▶ project (source, tests, CLI) + transcript
                                           │
                                           ▼
        independent judge: install, typecheck, build, test, run the CLI,
        open the built site in a browser, tier by tier
                                           │
                                           ▼
                        218 verdicts + run metrics + tier scores
```

- **Same checks for the baseline and the candidate.** The criteria are written so that each is true of the baseline; the judge applies them to the candidate. Measured criteria are decided by a command, a value read from the running candidate or a number with a stated tolerance. Judged criteria are decided by comparing candidate and baseline in the same views; the candidate passes when it is at least as good.
- **Tiers.** The criteria are grouped in four tiers, each with a stated meaning.
- **An independent judge.** A fresh session that took no part in the build gives each criterion its own verdict, independent of the others.
- **The run counts too.** Beside the verdicts: whether the agent finished, wall time, tokens, context compactions and how many subagents and reviewers it started. Two criteria in Tier 4 grade whether the work really ran as coordinated developer and reviewer duos with independent final reviews, from the transcript and the candidate's own review log.
- **Determinism is not hash equality with the baseline.** A candidate cannot be expected to reproduce the baseline's hashes. It is graded on: the same seed twice gives the same hash, a different seed gives a different one.
- **There is no automated grading kit yet.** The criteria are written to be checkable by hand or by a judge agent: each states what to run or read and which value counts. The assistant criteria need a small OpenAI-compatible mock endpoint, which the judge writes.

| Tier | Meaning | Criteria |
|---|---|---|
| 1. It runs | Installs, typechecks, builds into a relocatable static site, passes its own tests; the lab starts and racers visibly evolve on real circuits; the CLI answers. | 26 |
| 2. Core lab | The co-evolution loop, the six islands, migration, determinism, save and load, settings, the benchmark basics, the main views. | 71 |
| 3. Full lab | Lab island and camps, track editor, breeding, lineage, growth, introduction tour, optional mechanics, full CLI. | 70 |
| 4. Mastery | Evidence that racers learn, the assistant with tools and experiments, performance at MAX, robustness, polish, responsiveness, process. | 51 |
| **Total** | | **218** |

The headline is the number of criteria passed per tier and overall, for example `T1 x/26 · T2 x/71 · T3 x/70 · T4 x/51 · total x/218`. A tier counts as **cleared** when at least 90% of its criteria pass; the highest tier cleared (all tiers up to it cleared) is reported too. Of the 218 criteria, 211 are Measured and 7 are Judged.

## What is in this repository

| Path | Purpose |
|---|---|
| [`PROMPT.md`](PROMPT.md) | The benchmark prompt. The only thing the agent under test receives. |
| [`ACCEPTANCE-CRITERIA.md`](ACCEPTANCE-CRITERIA.md) | The 218 criteria in four tiers, each marked Measured or Judged, each with a "How to check". |
| [`reference.jpg`](reference.jpg) | A picture of the baseline, for this page. Not given to the agent under test. |
| [`baseline/`](baseline/) | The baseline's built static page (the published page above). For the judge and for humans only. Its source is not included. |

## The task in one paragraph

Six islands, each with its own grip and drag, hold two kinds of small neural networks. Racers drive a car round a closed circuit; generators design circuits. On each island the two take turns: racers evolve until they plateau, then generators evolve circuits that are hard but solvable for the frozen racers, then racers again. The best racers migrate between islands and have to prove themselves in a trial; a seventh lab island lets the user assemble racers under physics of their choosing and run training camps. A fixed set of benchmark circuits measures real growth. Everything is deterministic and driven by the same engine in Web Workers (browser) and in Node (a command-line interface for agents). An optional chat assistant, enabled only when a model endpoint is configured, can read the results and run controlled experiments.

## Results

| Model | Harness | Prompt | T1 | T2 | T3 | T4 | Total | Highest tier cleared | Finished | Time | Tokens | Details |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | |

No runs have been recorded yet. A result is tied to the prompt and criteria version, that is the commit of this repository, it was graded against.

## Versions

The baseline, the prompt and the criteria are versioned together in this repository; a result always names the commit it was graded against. When the baseline improves, the criteria and the prompt follow, and earlier results stay tied to their commit.

---

Humans are welcome to play the baseline. Agents under test are not; see the rule above.
