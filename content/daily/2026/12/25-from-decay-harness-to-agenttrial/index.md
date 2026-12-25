---
title: "Rebuilding the Testbed: agenttrial"
date: 2026-12-25T00:30:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing"]
---

## Outgrowing the First Harness

In [Building the testbed for codebase decay](/daily/2026/12/23-building-the-testbed-for-codebase-decay/), I set up the original blind harness, and in [Testing codebase decay in Python: when the monolith beat modular code](/daily/2026/12/23-exp01-when-the-monolith-won/), I used it to run `exp01-b2b-py`. That runner and its output stay frozen in [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) and [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs), so every number remains reproducible.

`exp01` gave me a baseline, and a list of follow-up questions: stronger reasoning models, warm memory, different coding-agent CLIs, compiled languages, and domains outside retail. The first prototype was never built to vary those cleanly.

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

Having five contracts is easy. Keeping a new adapter cheap and isolated takes a few strict rules:

![How it stays extensible](extensible-contracts-architecture.jpg)

- **Strict boundaries.** Core and adapters exchange only frozen dataclasses from a standard-library-only `contracts/` package. An import linter fails the build if the core imports anything outside `contracts/`, or if one adapter imports another.
- **One telemetry shape.** Every agent reports the same core fields - tokens (cached and reasoning included), served model, and cost (or `"unknown"`) - while agent-specific details sit in namespaced extensions. That lets CLI agents and direct API runners feed the exact same report.
- **Free validation and readable history.** An offline stub agent lets suite authors prove a good solution passes and a broken one fails without spending API credits, and versioned run formats keep older experiments readable as the schema evolves.

Adding a new agent or language means implementing one contract and passing its contract tests. Freezing, logging, and reporting stay untouched.

## What's Next and Non-Goals

Every planned item in the diagram above - coding-agent CLIs like Claude Code and Codex, HTTP and command-line gates for Java, Go, and TypeScript, and installable third-party adapters - slots behind an existing contract. The first non-Python experiment will test whether that bet holds.

Just as important is what `agenttrial` will not become: a hosted runner, a public leaderboard, or a repo with real suites bundled inside it. Keeping the runner small and separate from the questions it tests is the whole point.

## Links

- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)
- **Frozen runner and run:** [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) · [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs)

If you model a different domain or spot a blind spot in these boundaries, let me know.
