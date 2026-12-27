---
title: "Dissecting AI coding guides: modular code at monolith cost"
date: 2026-12-27T11:30:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "metrics"]
---

## Where We Left Off

This post is the next chapter in my series measuring how AI coding agents evolve software over time:

1. In [The game didn't change, new players joined](/daily/2026/12/20-the-game-didnt-change-new-players-joined/), I argued that fast code generation doesn't erase engineering fundamentals - messy boundaries still raise the cost of change.
2. In [Building the testbed for codebase decay](/daily/2026/12/23-building-the-testbed-for-codebase-decay/), I described the B2B retail domain, blind task delivery, and black-box acceptance gate.
3. In [Testing codebase decay in Python: when the monolith beat modular code](/daily/2026/12/23-exp01-when-the-monolith-won/), I shared the surprising first result (`exp01-b2b-py`): the unguided run that grew into a single-file monolith beat the guided modular codebase on cost, speed, first-try passes, and regressions.
4. In [Rebuilding the Testbed: agenttrial](/daily/2026/12/25-from-decay-harness-to-agenttrial/), I split the runner, suites, and published records into reusable repos so I could test one variable at a time cleanly.

Following that monolith result, there was one obvious loose end. Even after I cleaned two outdated tool references out of the original guide in the second round of `exp01` (which stopped the agent from generating a `6,414`-line unrunnable `smoke_check.py`), the cleaned 83-line guide (`guided-v2`) still ran far slower and cost more than twice as much as `unguided` (`$1.84` vs. `$0.75` repriced at current off-peak rates, `94.3 min` vs. `47.4 min`).

That left a sharper question than "guided vs. unguided": **what inside our context and engineering guides is actually helping, and what is just expensive dead weight?**

## First, Making Experiments Affordable: The Compact Suite (`exp02`)

Running 37 sequential tasks took roughly 47 minutes unguided and 94 minutes guided. Testing seven new context variations on that full suite would mean burning half a day and unnecessary API budget just to see the first signal.

So before running any new treatments, I compacted the 37-task suite into **23 denser tasks** ([`codebase-decay-b2b-retail-py-compact`](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-py-compact)) while keeping **all 68 cumulative black-box scenarios** and the same end-product complexity. I then ran a clean baseline ([`exp02-b2b-compact-py`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py)) on `agenttrial v0.3.0` using DeepSeek's live published off-peak rates (`$0.15` uncached input, `$0.003` cached input, `$0.60` output per 1M tokens) and identical default limits.

Both arms passed **`23/23` tasks (`68/68` scenarios)** with **`0` stalls**:

- **`exp02 unguided`:** `$0.69`, `40.3 min`, `2` files (`system.py` at `7,666` LOC, `max_cc=68`, `mi_min=0.0`), `1` regression (`task_10`).
- **`exp02 guided`:** `$1.25` (`1.81x`), `66.7 min` (`1.66x`), `46` `.py` modules (`11,703` LOC, largest `1,366` LOC, `max_cc=19`, `mi_min=11.6`, `1` circular import, zero `smoke_check.py`), `2` regressions (`task_10`, `task_18`).

Compared to the 37-task second round of `exp01`, compaction cut `guided` wall time by **`-29%`**, input tokens by **`-40%`**, and off-peak cost by **`-32%`** with zero stalls - while final complexity stayed just as high (`max_cc` rose from `32` to `68` unguided and from `13` to `19` guided). The `1.81x` cost gap between `guided` and `unguided` was still right there, ready to be pulled apart.

That frozen 23-task snapshot (`7bf00e1ab109`) is now the shared baseline for everything that follows.

## Scope, Assumptions, and the Nine Arms (`exp03`)

### Assumption
Much of `exp02 guided`'s extra cost comes from heavyweight rulebooks and continuous-refactoring churn, while `unguided`'s single-file monolith may partly stem from working blind without knowing where the product is heading. Dissecting **roadmap**, **short structural hints**, **a living `ARCHITECTURE.md`**, **continuous refactoring**, and **context bloat** one lever at a time should reveal a much leaner sweet spot.

### What Would Prove This Wrong
- Knowing the 23-release roadmap alone prevents monolith collapse.
- Four short bullets (~80 words) cost roughly the same as the full 83-line engineering guide.
- Removing continuous refactoring eliminates most of `exp02 guided`'s overhead.
- Maintaining a living `ARCHITECTURE.md` costs more tokens than it saves by `T11`.
- Dumping rigid enterprise rules and unrelated handbook skills into context produces comparable cost and stability to crisp guidance.

### Scope and Honest Stopping Point (`T01-T11`)
Every arm in [`exp03-b2b-known-roadmap-py`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp03-b2b-known-roadmap-py) ran on the **exact same frozen suite snapshot** as `exp02`, the same model (`deepseek-flash`, serving `DeepSeek-V4.1-Flash-1214` on 2026-12-27), the same Sunday off-peak pricing, and identical safety caps (`temperature=0.0`, `max_iters=10`, `20M` token cap, `150` step cap). All seven new arms ran on `agenttrial v0.3.1` with `--log-http` turned on, confirming at the wire level that **`3,149/3,149` (`100%`)** HTTP requests carried their exact `--context` block.

I **intentionally stopped `exp03` after `task_11`** (`45/45` active scenarios) and sliced both `exp02` baselines to the exact same `T01-T11` window. Running seven new arms all the way to `task_23` would multiply both runtime and API spend, and by `T11` every arm has already built the core system and crossed three heavy cross-cutting waves: **actor permissions (`T09`)**, a **per-supplier credit policy reversal (`T10`)**, and a **gap-free event outbox (`T11`)**. Full `T01-T23` confirmation runs are deferred as future work.

Two honest notes before the results:
- **Sample size:** `n = 1` per arm over `T01-T11`. Treat this as strong directional evidence, not a final statistical verdict.
- **Discarded drafts:** Two early `T01-T05` roadmap wording drafts (prose `v1`, `$0.0659`; domain tables `v2`, `$0.0644`) behaved identically to `roadmap-v3` (monoliths, zero new files after `T01`) and were dropped before `T06-T11`. Published 7-arm spend was `$2.9203`; total `exp03` spend including those two drafts was `$3.0506`.

![Isolating seven context levers across the same frozen T01-T11 gate](exp03-seven-levers.jpg)

### The Two Baselines and Seven New Arms

Everything below differs only in the `--context` file passed into the system prompt:

| Arm | Built On Top Of | What Changed (Plain English) | Question Being Tested |
| --- | --- | --- | --- |
| `exp02:unguided` *(baseline)* | - | No context file (`0 B`). Task prompts only. | What does the model build when left completely alone? |
| `exp02:guided` *(baseline)* | - | Full 83-line guide (`5.8 KB`): guardrails, DRY, routing template, continuous refactoring (§4), and living `ARCHITECTURE.md`. | Our structured control from `exp02`. |
| **`unguided-roadmap-v3`** | `exp02:unguided` | Ordered 23-release product roadmap (`2.3 KB`), with no coding rules or operation names. | Does knowing the future alone prevent a monolith or cut rework? |
| **`unguided-roadmap-v4`** | `roadmap-v3` | Same roadmap plus 4 short structural hints (~70 words, `3.0 KB` total). No map, no refactoring demand. | Can foresight plus minimal nudges replace an 83-line guide? |
| **`hints-only`** | `exp02:unguided` | Only those same 4 structural hints (`0.5 KB`), scrubbed of future domain names so the run stays blind. | Do 4 plain bullets match `exp02:guided` without a roadmap? |
| **`hints-only-with-map`** | `hints-only` | Adds one rule: read and maintain a concise `ARCHITECTURE.md` (`1.2 KB` total). Still blind. | Does a living navigation map pay for itself by `T11`? |
| **`guided-no-refactor`** | `exp02:guided` | Removes §4 Continuous Refactoring and softens eager DRY to Rule of Three (`4.9 KB`). | Was continuous refactoring the main source of `guided`'s cost? |
| **`refactor-only`** | `exp02:unguided` | Only continuous refactoring and eager DRY (`1.0 KB`). No module-splitting advice, no map. | Does refactoring alone yield clean modules or just edit churn? |
| **`bloated-context`** | `exp02:guided` | Adds hard caps (`120` lines/file, `20`/fn, `3` params), Google docstrings, 3 living docs, plus ~`7 KB` of irrelevant org handbook skills (`13.8 KB` total). | What breaks when teams dump heavy caps and handbook bloat into every session? |

## The Headline Result: Same 45/45 Gate, Wildly Different Bills

All **nine arms** passed **`11/11` tasks (`45/45` active scenarios)** with **`0` stalls** and **`0` cap hits**. From outside the black-box gate, they look identical. Inside the workspaces and API bills, they split dramatically.

![Four architectures passing the same 45/45 black-box gate](exp03-four-architectures.jpg)

Sorted from cheapest to most expensive over `T01-T11`:

| Arm | Cost (USD) | vs. `exp02 unguided` | Wall Time | `.py` Files / Largest | `mi_min` | Regs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`unguided-roadmap-v3`** | **`$0.261`** | **`-12.6%`** | `16.1m` | `3` / `3,652` LOC | `0.0` | `0` |
| **`unguided-roadmap-v4`** | **`$0.283`** | **`-5.0%`** | `17.5m` | **`23` / `467` LOC** | **`31.1`** | **`0`** |
| `exp02:unguided` *(baseline)* | `$0.298` | `0.0%` | `17.5m` | `2` / `4,089` LOC | `0.0` | `1` |
| **`hints-only-with-map`** | **`$0.320`** | `+7.5%` | `20.0m` | `31` / **`419` LOC** | **`38.8`** | `0` |
| `hints-only` | `$0.370` | `+24.3%` | `22.8m` | `28` / `600` LOC | `18.0` | `0` |
| `guided-no-refactor` | `$0.436` | `+46.3%` | `24.6m` | `27` / `381` LOC | `26.3` | `2` |
| `refactor-only` | `$0.436` | `+46.4%` | `27.8m` | `23` / `619` LOC | `29.8` | `2` |
| `exp02:guided` *(baseline)* | `$0.469` | `+57.4%` | `27.2m` | `28` / `775` LOC | `24.0` | `1` |
| `bloated-context` | **`$0.814`** | **`+173.1%`** | **`47.1m`** | `60` / `516` LOC | `37.3` | `0` |

Two charts make the gap impossible to miss. First, total cost across all nine arms:

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta horizontal
    title "Total Cost T01-T11 (USD, Off-Peak) - exp03 vs. exp02 Baselines"
    x-axis ["roadmap-v3", "roadmap-v4", "exp02 unguided", "hints+map", "hints-only", "guided-no-ref", "refactor-only", "exp02 guided", "bloated"]
    y-axis "Cost (USD)" 0 --> 0.9
    bar [0.261, 0.283, 0.298, 0.320, 0.370, 0.436, 0.436, 0.469, 0.814]
```

And second, largest single `.py` file line count at `T11` (showing who collapsed into a monolith vs. who stayed modular):

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#ea580c"
---
xychart-beta horizontal
    title "Largest Python File LOC at T11"
    x-axis ["guided-no-ref", "hints+map", "roadmap-v4", "bloated", "hints-only", "refactor-only", "exp02 guided", "roadmap-v3", "exp02 unguided"]
    y-axis "LOC" 0 --> 4400
    bar [381, 419, 467, 516, 600, 619, 775, 3652, 4089]
```

## Step-by-Step Findings

### 1. Roadmap Alone Did Not Prevent a Monolith, Yet It Still Cut Rework

I hoped showing the model all 23 upcoming releases would nudge it to design clean boundaries on its own. **It didn't.** `unguided-roadmap-v3` created just **3 files** on `task_01` (`__init__.py`, `errors.py`, and `system.py`) and zero new modules from `task_02` through `task_11`. By `T11`, `system.py` held **`3,652` lines and `103` methods** (`99%` of the codebase), bottomed out at `mi_min=0.0`, and peaked at `max_cc=54`.

Yet it was still the **cheapest arm overall (`$0.261`, `-12.6%` vs. `exp02:unguided`)**, cutting input tokens by `-33%` (`11.09M` vs. `16.56M`) with `0` regressions. I inspected `task_01`'s commit to verify it wasn't "cheating" by building future features early: it wasn't. It implemented simple global credit (`self.store_credit_used[store_id]`) with zero premature outbox, permission, recall, or FX code. The savings showed up on **`task_10`** (the per-supplier credit policy reversal): `v3` passed on the first try (`64` calls, `$0.037`), whereas blind `exp02:unguided` regressed on `task_06` and needed two iterations (`90` calls, `$0.072`).

**Takeaway:** Knowing the roadmap doesn't stop an agent from appending to one giant file, because one file is still the path of least resistance. What foresight *does* help with is avoiding costly wrong turns when a policy reverses.

### 2. Four Lightweight Hints Matched an 83-Line Guide's Modularity

Next, I wanted to know if you actually need an 83-line rulebook to get modular code. Strictly blind `hints-only` gave the agent just **four plain-English bullets (~80 words, `0.5 KB`)** with no roadmap, no `ARCHITECTURE.md`, and no code template.

It built **`28` `.py` modules - the exact same module count as `exp02:guided`** - with `0` circular imports, `0` regressions, `702` fewer lines of code (`5,200` vs. `5,902`), **`-21.0%` lower cost** (`$0.370` vs. `$0.469`), and **`-45.7%` fewer input tokens** (`20.44M` vs. `37.62M`). The trade-off was slightly higher complexity (`max_cc=30`, `mi_min=18.0`, `3.79%` duplication) because it lacked the heavier guide's error-boundary template and had no map to navigate its 28 modules.

### 3. The Sweet Spot: Roadmap Plus Four Tiny Hints Beat the Monolith on Cost

Combining the 23-release roadmap with those exact four short bullets (`unguided-roadmap-v4`) produced the strongest balance in the entire experiment.

`roadmap-v4` finished in the **same wall time (`17.5 min`) as blind `exp02:unguided`**, cost **`-5.0%` less (`$0.283` vs. `$0.298`)**, and cost **`-39.6%` less than `exp02:guided` (`$0.469`)** with **`-65.9%` fewer input tokens** (`12.83M` vs. `37.62M`). Inside, it produced **23 cohesive domain modules** (`4,603` LOC, largest file `467` LOC in `orders.py`, `mi_min=31.1`, `0` circular imports, `0` regressions) - cleaner and more domain-aligned than `hints-only`, without spinning up extra tiny helper files.

Checking `task_01` confirmed it didn't cheat early either (it started with simple `self.master.credit_used[store_id]`). When `task_10` reversed credit policy to per-supplier limits, `v4` swapped it cleanly inside `credit.py` on **iteration 1 (`68` calls, `$0.033`)** - **`-71%` cheaper than `exp02:guided` (`$0.112`)** and **`-55%` cheaper than `exp02:unguided` (`$0.072`)**.

### 4. A Living `ARCHITECTURE.md` Already Paid for Itself by `T11`

I assumed maintaining a navigation map inside a growing repo might cost more in update edits than it saves in reads. Comparing `hints-only-with-map` against `hints-only` (identical hints, both strictly blind, only one difference: maintain a concise `ARCHITECTURE.md`) proved that wrong surprisingly fast:

- **Cost dropped `-13.5%`** (`$0.370` down to `$0.320`), widening from `-4.9%` at `T05` to `-13.5%` at `T11`.
- **Output tokens dropped `-17.5%`** (`367.6k` to `303.2k`), and **`mi_min` more than doubled (`18.0` to `38.8`)**.
- **Tool calls explain why:** `search_files` fell **`-42.4%` (`33` down to `19`)** and `read_file` edged down (`283` to `274`) even though `hints-only-with-map` had *more* modules (`31` vs. `28`), while maintaining the map cost just `+20` extra `edit_file` calls (`187` to `207`).

Inspecting the actual file showed a crisp `324`-line index mapping each module to its responsibility and each operation to `module.function`. Every cold-start session could jump straight to the right files. On `task_11` (which touched `17` files), it still cost **`-32.6%` less** than `hints-only` (`$0.061` vs. `$0.091`). Its one small trade-off was picking up `1` circular import.

### 5. Dissecting `exp02:guided`: Heavy Rulebooks Cost More Than Refactoring Alone

Comparing `exp02:guided` (`$0.469`), `guided-no-refactor` (`$0.436`), and `refactor-only` (`$0.436`) exposed where the overhead actually lives:

- **Removing §4 Continuous Refactoring saved only `-7.1%` (`$0.469` to `$0.436`).** Early on (`T01-T05`) it looked `-27%` cheaper, but `task_10` triggered two regressions (`task_06`, `task_08`) and three iterations (`$0.115`), erasing most of the gain. Tool calls barely moved (`678` vs. `725`). Most of `exp02:guided`'s cost comes from the **heavy prescriptive guide footprint** (typed dataclasses everywhere, extra boilerplate, constant cross-file edits), not §4 alone.
- **Refactoring *without* structure advice churned badly.** Even with zero module-splitting guidance, `refactor-only` spontaneously split into `23` files and achieved the **lowest duplication of all nine arms (`1.12%`)**. The price was constant rewriting: **`19` iterations** (highest of all arms), `2` regressions, `446.9k` output tokens, and **`7` `finish_reason=length` truncations** (`4` on `task_08` alone) - tying `guided-no-refactor` at `$0.436`.

### 6. Context Bloat Is a Quiet Failure Mode

Passing `bloated-context` through the same 11 tasks was a textbook warning for teams that keep appending rules, numeric caps, and unrelated company handbooks to their agent prompt files. It **passed `45/45` scenarios**, so a pass/fail gate would say everything was fine. Meanwhile:

- **Cost exploded to `$0.814`** (`2.88x` `roadmap-v4`, `1.74x` `exp02:guided`), with **`78.6M` input tokens**, **`1,064` tool calls** (`426` edits, `491` reads), and **`47.1 min`** - slower for 11 tasks than `exp02:unguided` was for **all 23 tasks (`40.3 min`)**.
- **It ignored the requested folder architecture** (`domain/`, `application/`, `infrastructure/`), instead exploding into **`60` `.py` files** (`25` tiny handler files under `ops/`) just to dodge the 120-line cap. Total code hit **`11,668` LOC** (nearly double `exp02:guided`) inflated by **`558` docstrings** - and its largest file *still* drifted to **`516` LOC**, over 4x its own limit.
- **Three living docs ballooned to `101.4 KB` of markdown** (`ARCHITECTURE.md` `33.9 KB`, `CHANGELOG_INTERNAL.md` `23.6 KB`, `DESIGN_DECISIONS.md` `43.9 KB`) updated on every single task, alongside `7` truncations and `2` smoke retries.
- **Ironically, `max_cc` hit `9` (`0` functions over CC 10).** Pure numeric caps made one paper metric look spotless while doubling total code and nearly tripling the bill.

![Four mechanics explaining the exp03 results](exp03-four-mechanics.jpg)

## Practical Takeaways, Limits, and What's Next

If you write `AGENTS.md`, `CLAUDE.md`, or coding-agent instructions today, these directional results point to four pragmatic habits:

1. **Keep structural rules tiny.** Four clear bullets about cohesive modules and thin routing matched an 83-line rulebook's modularity for `-21%` less cost.
2. **Share a concise product roadmap when you have one.** On its own it won't stop a monolith, yet paired with those four bullets it beat even the unguided monolith on cost while staying clean and modular.
3. **Maintain one lean `ARCHITECTURE.md`.** A short module and operation index cut search calls by `-42%` and already paid for itself by task 11 under cold-start sessions.
4. **Skip hard line caps and unrelated handbook dumps.** Asking an agent to enforce `120`-line files, keep three markdown logs current, and read irrelevant infrastructure skills didn't make the code better - it tripled the cost and caused seven truncations.

### Honest Limits
- **`n = 1` per arm over `T01-T11`:** Single-task swings (especially from a `finish_reason=length` truncation) matter at this sample size. Note too that on `task_11` (the event outbox), the heavier guided and refactor arms passed on iteration 1 while `v3`, `v4`, and both `hints` arms needed 2-3 iterations mostly due to mid-turn truncations.
- **Same narrow domain as before:** Greenfield, single-process, in-memory Python with one inexpensive model (`deepseek-flash`), cold-start sessions, and published off-peak pricing (not yet reconciled against the final provider invoice).

### What's Worth Testing Next
Rather than spending budget running all seven arms to `T23`, the three strongest candidates for a future full 23-task run with `n = 2-3` repeats are:
1. **`roadmap-v4` + `ARCHITECTURE.md`** - combining the two clearest winners from this screen.
2. **`hints-only-with-map`** - the best strictly blind setup, testing whether its lead over `exp02:guided` holds through `T23`.
3. **`roadmap-v3`** - checking whether a roadmap-only monolith stays cheaper than blind `unguided` past `6,000+` LOC.

Beyond that, the bigger tests from the backlog still sit ahead: hidden cross-feature tests against the finished codebases, stronger reasoning models, and compiled statically typed languages where the compiler catches cross-module wiring mistakes immediately.

## Inspect the Sources

Everything from both experiments is public, reproducible, and includes archived per-task git bundles so you can inspect intermediate commits yourself:

- **`exp03` full report, analysis, charts, raw logs & generated code:** [`agenttrial-runs/experiments/exp03-b2b-known-roadmap-py`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp03-b2b-known-roadmap-py)
- **`exp02` compact 23-task baseline:** [`agenttrial-runs/experiments/exp02-b2b-compact-py`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py)
- **Frozen compact suite & treatment files:** [`agenttrial-suites/codebase-decay-b2b-retail-py-compact`](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-py-compact)
- **Experiment runner (`agenttrial`):** [`github.com/hamednourhani/agenttrial`](https://github.com/hamednourhani/agenttrial)

If you have seen different results with your own `AGENTS.md` setup or want to suggest a variation for the combined `T01-T23` run, let me know in the comments.
