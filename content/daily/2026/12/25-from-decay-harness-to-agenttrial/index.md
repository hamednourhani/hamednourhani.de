---
title: "Rebuilding the Testbed: agenttrial"
date: 2026-12-25T00:30:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing"]
---

## Outgrowing the First Harness

In [Building the testbed for codebase decay](/daily/2026/12/23-building-the-testbed-for-codebase-decay/) I walked through the original setup. Its runner and output stay frozen in [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) and [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs), so every number stays reproducible.

The next experiments need different coding agents, stronger models, warm memory, compiled languages, and domains outside retail. The first prototype was never built for that.

## Splitting the Runner From the Suites

For a first experiment, keeping everything in one repository was the right call. Runner, B2B retail tasks, guides, and grading checks lived together, and I learned what mattered by running it.

The trouble starts with the second question. I wanted to change one variable at a time: swap the guide, try another agent, test a new domain. Each change meant editing the repo that also held the benchmark. Once runner and experiment are tangled, you can't tell whether a shift in cost or failures came from the agent or from an accidental change in the harness.

So I split it into two repos: **[agenttrial](https://github.com/hamednourhani/agenttrial)**, a reusable runner that knows nothing about retail, and **[agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)**, the home for the retail suite and future ones. Results live outside both, in a runs folder of your choice.

![Splitting the runner from the suites](splitting-runner-from-suites.jpg)

The suite is the question and the ruler, the runner applies it the same way to every arm, and the runs folder is the record.

## A Small Loop Around Five Contracts

The experiment loop rarely changes: freeze the suite, give the agent one blind task, check it, retry within a budget, log, report. What changes is everything around it: today Python and direct API calls, tomorrow coding-agent CLIs and Java, Go, or TypeScript. If the loop knew about Python imports or one LLM client, every new experiment would mean surgery on the engine.

So the core owns only the loop. Everything else sits behind one of five contracts. One task looks like this:

![A small loop around five contracts](five-contracts-loop.jpg)

- **Agent** runs one turn and reports tokens, cost, and the model actually served.
- **SmokeCheck** confirms the code still compiles and boots.
- **Gate** alone decides pass or fail, running all black-box scenarios so far in an isolated process the agent can't touch.
- **Metrics** records structure signals after a pass and never blocks a run.
- **Workspace** stores the code, checkpoints each task, and makes resume and fork possible.

## How It Stays Extensible

Having five contracts is easy. Keeping a new adapter cheap and safe takes enforcement:

![How it stays extensible](extensible-contracts-architecture.jpg)

- **Typed boundaries.** Core and adapters exchange only frozen dataclasses from a standard-library-only `contracts/` package. No adapter sees engine internals.
- **Enforced dependencies.** An import linter fails the build if the core imports anything but the contracts, or one adapter imports another.
- **Adapters by name.** A suite or run names its adapters. A registry builds each one and validates its config against the adapter's own schema before anything runs. Registration is in-process today; installable third-party adapters come later.
- **One telemetry shape for every agent.** Tokens (cached and reasoning included), served model, and cost or "unknown". Agent-specific data goes into namespaced extension fields, so a CLI agent can join the same report without the core learning its log format.
- **The stub is the test double.** The offline stub agent lets suite authors prove a correct solution passes and a broken one fails, for free. The same stub drives the contract tests every adapter must pass.
- **Versioned formats.** Every file format has a schema version and an upcaster. v1 is frozen, so old experiments stay readable.
- **Cold sessions, for now.** Each task starts with only the code in the workspace. The session mode is already a typed field, which is where warm memory will plug in.

A new agent or language means implementing one contract and passing its tests. Freezing, logging, and reporting stay untouched.

## Built-In Fairness

Fair comparison can't depend on remembering not to edit a prompt mid-run. So the design enforces it:

- **Treatment-neutral suites.** A suite holds only the domain, tasks, and checks, never the guide, model, or prompt under test. It is validated data outside the runner, so anyone can write one for their own domain (with an AI assistant if they like) without touching `agenttrial`.
- **Snapshot first.** The suite is frozen once per experiment. Each arm gets its own workspace and grading process, so resume and fork never pick up edited files, and future tasks stay hidden. Local paths are scrubbed from every output, and API keys are never stored, only the name of their environment variable.
- **Honest reports.** Deterministic output that shows stalls, unknown prices, and model substitutions by the provider, with no averaging and no verdicts.

## Scope

| | |
| --- | --- |
| **Built** | Single-process Python systems, any OpenAI-compatible chat API, and the offline stub: five contracts, seven adapters. |
| **Planned** | Coding-agent CLIs; HTTP and command-line gates as the path to Java, Go, and TypeScript; installable third-party adapters. |
| **Not a goal** | A hosted runner, a public leaderboard, or real suites bundled in the runner. |

Every planned item is a new adapter behind an existing contract. The first non-Python experiment will show whether that bet holds.

## Links

- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)
- **Frozen runner and run:** [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) · [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs)

If you model a different domain or spot a blind spot in these boundaries, let me know.
