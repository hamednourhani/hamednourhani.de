---
title: "Testing codebase decay in Python: when the monolith beat modular code"
date: 2026-12-23T20:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "metrics"]
---

## Where We Left Off

This post is the third part of a small series on how AI coding agents evolve software over time:

1. In [The game didn't change, new players joined](/daily/2026/12/20-the-game-didnt-change-new-players-joined/), I argued that fast code generation doesn't erase software engineering fundamentals - messy boundaries and structural drift still raise the cost of changing and operating a system.
2. In [Building the testbed for codebase decay](/daily/2026/12/23-building-the-testbed-for-codebase-decay/), I laid out the B2B retail domain, the blind execution harness, and the external black-box acceptance gate built to test that idea with real measurements.

With the testbed running, this post shares the honest story of my first comparative Python experiment (`exp01-b2b-py`) - including the part that surprised me.

## Two Paths, One Variable

To keep the first run readable instead of muddying the signal with ten factors at once, I intentionally kept the scope narrow: a greenfield, single-process, in-memory Python codebase built sequentially across **37 blind tasks** (`T01–T37`, ending at **68 cumulative black-box scenarios**).

Both runs (`n = 1` per path) used `deepseek-flash` (a fast, inexpensive model at `temperature=0.0`), the same seven path-jailed tools inside [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness), cold-start sessions (no carried-over chat memory and no symbol graph), and the same black-box acceptance gate. Only one thing changed:

- **Guided (`path-a`):** Received a pragmatic, architecture-agnostic engineering guide ([`path_a_guide.md`](https://github.com/hamednourhani/agent-decay-runs/blob/main/experiments/exp01-b2b-py/snapshot/guides/path_a_guide.md)) encouraging cohesion, decoupling, DRY code, and a living `ARCHITECTURE.md` - with no rigid numeric line caps.
- **Unguided (`path-b`):** Received only the shared brief and each task, with no engineering guide at all. Nobody asked it to build a monolith - the agent naturally grew into a single-file monolith on its own.

Throughout this post I refer to them as **Guided** and **Unguided** (tables, chart legends, and repo links include `path-a` / `path-b` so they match the repository folders). Everything - raw logs, frozen prompts, black-box scenarios, and both final codebases - lives in [`experiments/exp01-b2b-py`](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py).

### Quick Reference: Terms Used Below

- **Guided (`path-a`) / Unguided (`path-b`):** The run given an engineering guide vs. the run given no guide (which organically converged on a single-file monolith).
- **Cold-start:** Every task starts a brand-new agent session with zero chat memory - it only knows what it reads from disk.
- **Prompt caching:** Reusing repeated input text across turns at a steep discount, so re-reading large files costs far less than uncached tokens.
- **Cyclomatic complexity (CC):** Counts how many branching paths live inside one function; past ~10, humans and models have a much harder time tracing every edge case.
- **Maintainability Index (MI):** A 0–100 score combining file size, branching complexity, and token density (lower is worse; `0` means a file is long and dense enough to bottom out the scale).
- **Regression event:** A change for a new task that breaks a previously passing black-box scenario.

## The Honest Result: The Monolith Won

I expected the Guided run to pay an upfront cost and then gradually catch up as cross-cutting tasks piled on. **That crossover never happened.**

On every primary outcome I measured in this setup, the Unguided run - which ended up as a single-file monolith - beat the Guided modular codebase:

| Task Block | Guided (`path-a`) | Unguided (`path-b`) | Ratio (`A / B`) |
| --- | ---: | ---: | ---: |
| `T01–T24` | `$1.68` (`41.2M` tok) | `$0.84` (`19.0M` tok) | `1.99×` |
| `T25–T30` | `$0.75` (`19.0M` tok) | `$0.38` (`9.0M` tok) | `1.96×` |
| `T31–T37` | `$0.95` (`24.3M` tok) | `$0.51` (`12.3M` tok) | `1.84×` |
| **Total `T01–T37`** | **`$3.37` (`84.5M` tok)** | **`$1.74` (`40.4M` tok)** | **`1.94×` USD** |

Beyond raw cost, Unguided also finished faster (**34.6 min** vs. **64.7 min**), passed more tasks on the first try (**32/37** vs. **26/37**), and triggered fewer regression events (**2** vs. **4**).

And there was one more honest data point worth calling out: under the original `8M`-token-per-task cap, Guided **stalled at `T31`** (when multi-currency pricing broke an earlier single-currency assumption across modules). I preserved that exact stall in [`stalled-8m-t31.jsonl`](https://github.com/hamednourhani/agent-decay-runs/blob/main/experiments/exp01-b2b-py/stalled-8m-t31.jsonl) and reran `T31–T37` from the `T30` checkpoint with a `16M` cap so I could still see the full 37-task curve. Unguided never hit the `8M` cap once.

Guided did win on two individual tasks (`T26` and `T34`) and narrowed the gap slightly in the final block - from `1.99×` down to `1.84×` - but it stayed nearly twice as expensive from start to finish.

## Two Completely Different Codebases Behind the Same Gate

Here is the interesting paradox: from the outside, **both systems are indistinguishable against our gate.** Both final code trees pass all **68/68** black-box scenarios with zero boot failures and zero invariant violations.

![Comparison of Guided path-a (57 files, $3.37) versus Unguided path-b (5 files, $1.74) both passing the 68/68 external black-box acceptance gate](exp01-gate-paradox.jpg)

Look inside, though, and they couldn't look more different:

- **Guided (`path-a`, [browse code](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py/code/path-a/run-01)):** **57** Python files (~11.3k LOC), largest file **1,058** lines, max CC **15** (only 1 function over 10), **6.4%** duplication, minimum MI **18.5**.
- **Unguided (`path-b`, [browse code](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py/code/path-b/run-01)):** **5** Python files (~7.5k LOC) - without being told to build a monolith, the agent packed **7,188** lines and **192** methods into a single `system.py`, max CC **53** (27 functions over 10), **13.5%** duplication, minimum MI **0.0** (hit zero back at `T11`).

The guide clearly worked at shaping structure. The chart below shows how sharply the two repositories diverged in file size:

![Largest file LOC per task from T01 to T37 comparing Guided path-a (1,058 LOC) and Unguided path-b (7,188 LOC)](largest-file-loc.jpg)

I kept extending the run from `T24` to `T30` and then `T37` specifically to see if a crossover would show up. It didn't - and notice how *both* lines still climb as the system grows (even on Unguided, average cost per task rose roughly **10×** from `T01–T08` to `T17–T30`):

![Total tokens per task from T01 to T37 comparing Guided path-a (84.5M total, $3.37) and Unguided path-b (40.4M total, $1.74)](total-tokens-per-task.jpg)

## Why the Unguided Run Stayed Cheaper Here

![Three mechanics explaining why the unguided monolith stayed cheaper: cold-start navigation tax, prompt caching plus dynamic Python, and cross-file wiring cascades](why-monolith-won.jpg)

Cleaner code didn't lose because cleanliness is bad - it lost because of three very concrete mechanics in this specific environment:

1. **Cold-start navigation tax:** Every task started with zero memory and no symbol index. On Guided, the agent had to rediscover and wire changes across 57 files - making **2,087 tool calls** (`812` reads, `894` edits). On Unguided, almost everything lived in one file, cutting total tool calls roughly in half (**1,067** total). Every extra tool round-trip resends the growing conversation history.
2. **Prompt caching plus dynamic Python:** DeepSeek's prefix caching hit **96.1%** on Unguided (**97.0%** on Guided), which heavily discounted re-reading a 7.2k-line file inside a large context window. Add dynamic Python with shared state on one object, and the agent avoided constructor wiring and cross-module imports - mistakes a static compiler would catch immediately in a multi-file typed language, but that go unchecked until runtime in Python.
3. **Cross-file wiring slips (and the `T31` cascade):** Without a compiler catching missing links across modules, Guided forgot to hook up new operations **7 times** (vs. **1** on Unguided). And when `T31` introduced multi-currency pricing, changing a shared assumption rippled across ~18–22 files on Guided - stalling at `8M` tokens - while Unguided saw all callers in one file, broke just one prior scenario, and fixed it on the next turn. (You can inspect the exact failure log inside the runs repo.)

That doesn't mean the test is broken - it mirrors how real software starts. For a single developer or agent building greenfield Python under ~10k lines, a single file really *is* faster and cheaper early on, which is the exact reason startups begin with a monolith before splitting it later.

## What This Does - and Doesn't - Prove

I kept `exp01-b2b-py` deliberately simple to avoid stacking too many variables into one experiment. That means its conclusion is narrower than the broader thesis I wrote in [The game didn't change, new players joined](/daily/2026/12/20-the-game-didnt-change-new-players-joined/):

- **What it *does* show:** On a single run per path (`n = 1`), for a cold-start `deepseek-flash` agent evolving a greenfield, in-memory Python codebase up to ~11k LOC with 96%+ prompt caching, an unguided run that grew into a single-file monolith can be genuinely faster, cheaper, and less error-prone than a well-factored 57-file codebase.
- **What it does *not* cover yet:** Pre-existing legacy monoliths, distributed or networked components, safe multi-component rollouts, multi-agent or human team collisions, compiled statically typed languages, or agents equipped with persistent memory and codebase indexing.

That makes `exp01` a starting baseline - not a final verdict. Next, I plan to reuse this same frozen suite and vary **one dimension at a time** to see where the curve actually flips:

- **Stronger reasoning model:** does a more capable model handle multi-file coordination without the wiring overhead?
- **Warm memory & codebase-graph tooling:** if both runs stop rediscovering the repo cold every task, does the navigation tax disappear?
- **Brownfield fork-swap:** take the finished Guided and Unguided codebases and swap whether the agent gets a guide - testing whether agents amplify existing structure.
- **Compiled, statically typed languages** (`Java`, `Go`, `TypeScript`): where a compiler immediately catches cross-module wiring mistakes before runtime.

> **Update (2026-12-27):** The first of these follow-ups is out. I packed the 37 tasks into a compact 23-task suite and changed only the guidance the agent received, over the first 11 tasks. Read more in [Testing codebase decay in Python: taking the AI guide apart](/daily/2026/12/27-dissecting-context-and-guides/).

## Inspect It Yourself

You don't have to take my summary for it - everything from this run is public and reproducible:

- **Full experiment report & charts:** [`experiments/exp01-b2b-py/`](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py)
- **Generated codebases:** [Guided (`path-a`, 57 files)](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py/code/path-a/run-01) · [Unguided (`path-b`, 5 files)](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py/code/path-b/run-01)
- **Frozen prompts & black-box scenarios:** [`snapshot/`](https://github.com/hamednourhani/agent-decay-runs/tree/main/experiments/exp01-b2b-py/snapshot)
- **Raw telemetry:** [`run-log.jsonl`](https://github.com/hamednourhani/agent-decay-runs/blob/main/experiments/exp01-b2b-py/run-log.jsonl)
- **Runner repository:** [`agent-decay-harness`](https://github.com/hamednourhani/agent-decay-harness)

If you see a flaw in the setup, a better metric to pull from the logs, or a variation you want tested next, feel free to poke at the repos and let me know.

> **Update (2026-12-25):** `agent-decay-harness` and `agent-decay-runs` are now frozen as the archive for this first round. The runner has been rebuilt as [agenttrial](https://github.com/hamednourhani/agenttrial), with the B2B retail suite moved to [agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites) and a second round of this same 37-task experiment published in [agenttrial-runs/experiments/exp01-b2b-py](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp01-b2b-py) (including a side-by-side comparison between both rounds). Read more in [Rebuilding the Testbed: agenttrial](/daily/2026/12/25-from-decay-harness-to-agenttrial/).
