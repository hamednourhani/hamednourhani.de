---
title: "Testing codebase decay: the same guide in Go, TypeScript and Java"
date: 2026-12-30T12:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "metrics", "agenttrial"]
---

## Where We Left Off

In [taking the AI guide apart](/daily/2026/12/27-dissecting-context-and-guides/), a small guide of four hints plus a short `ARCHITECTURE.md` map changed how the model structured Python code. Then [a bigger model did not flip the result](/daily/2026/12/27-does-a-bigger-model-change-the-answer/). Both posts left the same doubt: **is this about the guide, or about the language?**

Since then I [rebuilt agenttrial](/daily/2026/12/30-rebuilding-the-testbed-again/) so that one runner can run any language, with only the blueprint and the suite changing. This is its first longer use: the same experiment in Go, TypeScript and Java.

One thing before the charts. **This is one run per setup, on 11 of the suite's 23 tasks.** What follows are signals to test again, not proof.

## What I Ran

| | |
| --- | --- |
| **Languages** | Go, TypeScript, Java, next to the earlier Python runs |
| **Setups** | **unguided** (only the tasks) and **guided** (four structure hints and a living `ARCHITECTURE.md`) |
| **Tasks** | the first 11 of the B2B retail suite, with 45 hidden scenarios by the last one |
| **Model** | `deepseek-flash` everywhere, with the same settings |
| **Guide** | the same file, byte for byte, in all four languages |

The hidden scenarios are identical in every language. The task texts are the same tasks, rewritten for a program that reads and writes JSON instead of being called from Python. The porting of the suite to the three new languages, and all six runs, were done by an AI agent that had not worked on the tool, using its docs and skills.

All eight setups, Python included, passed all 11 tasks. So the interesting part is what it took and what was left behind.

## The Same Tasks Were Hard Everywhere

This is what I did not expect to see so clearly.

![Which of the eight setups failed the hidden checks at least once on tasks 8, 10 and 11: every setup except guided Java failed at least one of them](hard-tasks.jpg)

Three tasks caused the trouble:

- **Task 8** adds expiry: reservations time out and lots must be restored.
- **Task 10** reverses a credit rule. Where it went wrong here, it was always by breaking the same older scenario from task 6.
- **Task 11** adds an event outbox, with ordering and acknowledgements.

Seven of the eight setups failed at least one of them on the first attempt. Only guided Java went through clean. Outside these three, there was a single failed attempt in all eight runs, on task 5 in guided Go.

The cost shows the same pattern.

![Cost of each task from 1 to 11 for all eight setups, with tasks 8, 10 and 11 standing out](cost-per-task.jpg)

These are the tasks where a late rule cuts across almost everything built before. That this happens in four languages, with and without the guide, points to the **design of the task** more than to the language or the guidance.

## The Guide Changed the Shape of the Code

This is the most consistent difference between the two setups.

![The source files of each setup at task 11, one block per file: unguided code sits in a few large files, guided code in about thirty small ones](code-shape.jpg)

Without the guide, each language found its own way to pile up:

- **Python** put practically everything into one file.
- **TypeScript** kept one very large handler file.
- **Java** did the same with its main class.
- **Go** did split, but partly by arrival: files named `task05.go` up to `task11.go`.

With the guide, all four ended with a few dozen files organised around the domain, and no file holding much more than a tenth of the code. The guided versions are also somewhat longer in total.

This is a statement about shape, not about quality. Both shapes pass the same hidden scenarios.

## What It Cost

![Cost in US dollars and number of tool steps for unguided and guided in each language](cost-and-steps.jpg)

**Effort:** with the guide, the agent took 1.4 to 1.7 times as many steps in every language. More files mean more reading and more editing.

**Money:** the difference was much smaller than the difference in steps, because most of what the model reads again is cached and cheap. Guided cost about the same as unguided in Go, and between 7% and 15% more in the other three.

**The map is not free.** In Go, TypeScript and Java, roughly one file change in six went into `ARCHITECTURE.md`.

Costs are list prices at off-peak rates. The new runs were priced with the peak table, so I halved them to compare.

## All the Numbers

| Setup | Cost | Steps | Attempts | Passed first time | Source files | Largest file |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Python unguided | $0.30 | 369 | 13 | 9 of 11 | 2 | 99.6% |
| Python guided | $0.32 | 548 | 14 | 9 of 11 | 31 | 9% |
| Go unguided | $0.38 | 412 | 15 | 9 of 11 | 9 | 42% |
| Go guided | $0.38 | 590 | 13 | 9 of 11 | 27 | 9% |
| TypeScript unguided | $0.34 | 456 | 13 | 9 of 11 | 6 | 66% |
| TypeScript guided | $0.36 | 654 | 12 | 10 of 11 | 36 | 9% |
| Java unguided | $0.30 | 332 | 13 | 9 of 11 | 3 | 90% |
| Java guided | $0.35 | 577 | 11 | 11 of 11 | 30 | 11% |

"Attempts" is how often the hidden checks ran over the 11 tasks, so 11 is the minimum. "Largest file" is its share of all source lines. One run per setup.

## How Sure Am I?

I sort what I saw into two piles.

**Appeared in all four languages:**

- the guide turns a few large files into many small ones
- the guide means more steps
- the same tasks are hard

**Too small to tell from one run:**

- the cost gap between guided and unguided
- the number of attempts, which went down in three languages and up in Python
- any difference between the languages in cost or speed

So I can't say that guided is better or worse, or that one language is cheaper than another. Nothing here says anything about tasks 12 to 23, other models or other guides.

The languages were also not checked equally. The Python checks include extra ledger invariants and code complexity metrics, which the other three do not have. The TypeScript build check is very weak. The Python runs were made a few days earlier with an older version of the runner.

## What the Runs Told Me About agenttrial

The six new setups ran on [agenttrial 1.0.0](https://github.com/hamednourhani/agenttrial/releases/tag/v1.0.0) with the [blueprints at v0.1.0](https://github.com/hamednourhani/agenttrial-blueprints/tree/v0.1.0). All finished with no stall and no provider error. Using the tool for real also showed gaps, and some are closed by now. None of the newer versions produced any number here.

- **Fixed in agenttrial 1.0.1:** a long run printed no progress although the docs promised it, `status` said little about where a run was, and ordinary code names were often flagged as possible secrets.
- **Fixed in blueprints v0.2.0:** the report did not show cached or reasoning tokens.
- **Still open:** the new suites have no reference solutions, tests or free stub arm. Go, TypeScript and Java have no structure metrics or invariant checks, and the TypeScript build check needs to become a real one.

## What's Next

I want to repeat these runs, go past task 11, give TypeScript a real build check and measure code structure in the other languages too. Then the second pile above has a chance to move into the first.

I also want to try other factors and add stages to the flow, such as an LLM acting as a judge, and see what that changes.

## Inspect It Yourself

The code, the raw logs and the frozen setup of every run are public:

- **Go:** [run folder](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp05-b2b-compact-go) - [suite](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-go-compact-v1) - [blueprint](https://github.com/hamednourhani/agenttrial-blueprints/tree/v0.1.0/blueprints/longitudinal/go-dev-one-gate)
- **TypeScript:** [run folder](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp06-b2b-compact-ts) - [suite](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-ts-compact-v1) - [blueprint](https://github.com/hamednourhani/agenttrial-blueprints/tree/v0.1.0/blueprints/longitudinal/typescript-dev-one-gate)
- **Java:** [run folder](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp07-b2b-compact-java) - [suite](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-java-compact-v1) - [blueprint](https://github.com/hamednourhani/agenttrial-blueprints/tree/v0.1.0/blueprints/longitudinal/java-dev-one-gate)
- **Python baselines:** [unguided](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py) - [guided](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp03-b2b-known-roadmap-py)
- **Tool and quick start:** [agenttrial 1.0.0, as used here](https://github.com/hamednourhani/agenttrial/tree/v1.0.0) - [quick start](https://github.com/hamednourhani/agenttrial/blob/main/docs/start/quickstart.md)

If you want your own guide or language tested this way, let me know.
