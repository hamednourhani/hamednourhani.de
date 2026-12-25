---
title: "Rebuilding the Testbed: agenttrial"
date: 2026-12-25T00:30:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing"]
---

## Outgrowing the First Prototype

In [The game didn't change, new players joined](/daily/2026/12/20-the-game-didnt-change-new-players-joined/), I argued that engineering fundamentals still show up when AI writes the code. In [Building the testbed for codebase decay](/daily/2026/12/23-building-the-testbed-for-codebase-decay/), I built a blind harness to test that claim, and in [Testing codebase decay in Python: when the monolith beat modular code](/daily/2026/12/23-exp01-when-the-monolith-won/), I ran `exp01-b2b-py` with it. That original runner and its outputs remain frozen in [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) and [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs) so every published number stays reproducible.

`exp01` gave me a real baseline and a long list of follow-up questions: stronger reasoning models, different prompt guides and skills, coding-agent CLIs, compiled languages like Java, Go, and TypeScript, and domains outside retail. The first prototype was never built to vary those cleanly.

So I rebuilt it from scratch as **[agenttrial](https://github.com/hamednourhani/agenttrial)** (now published on PyPI as `v0.2.0`): a controlled, reproducible, longitudinal A/B experiment runner for AI coding setups. It runs an ordered sequence of blind tasks on an accumulating codebase and records passes, regressions, stalls, retries, tokens, and dollar cost across arbitrary arms - reporting facts and leaving the verdict to you.

## Separating the Question, the Runner, and the Record

For a first experiment, keeping everything in one repository was the right call. Runner logic, B2B retail tasks, treatment guides, and grading scenarios lived together, and I learned what actually mattered by running it.

The trouble starts with the second experiment. Whenever I wanted to change one variable - swap a guide, test a different model, add a new domain - I had to edit the same repository that held the benchmark. Once the runner and the experiment are tangled, you can no longer tell whether a shift in cost or failure rate came from the agent or from an accidental change in the harness.

So I split the system into three separate boundaries:

- **[agenttrial](https://github.com/hamednourhani/agenttrial)** - the reusable runner, completely free of domain-specific logic or terminology.
- **[agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)** - treatment-neutral suites holding the shared interface brief, ordered task prompts, hidden black-box checks, optional reference solutions, and self-tests.
- **[agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)** (or any local results folder) - the permanent record holding frozen suite snapshots, per-arm treatments, append-only event logs, exported final code, and deterministic reports.

![Splitting the runner from the suites](splitting-runner-from-suites.jpg)

The suite is the question and the ruler, the runner applies it identically to every arm, and the runs folder is the permanent record.

## Architecture: A Small Core Around Five Contracts

The longitudinal loop almost never changes: freeze the suite, hand the agent one blind task, check it, retry within a budget, log, and report. What changes is everything around it - today OpenAI-compatible API calls and Python subprocess checks, tomorrow coding-agent CLIs, HTTP or command-line checks, other languages, and containerized sandboxes.

If the core engine knew about Python test runners or a specific LLM SDK, every new experiment would mean surgery on the engine. Instead, the core owns only orchestration, snapshotting, validation, feedback formatting, and append-only logging. Everything swappable plugs into one of five contracts:

![Small core surrounded by five contracts and pluggable adapters](core-contracts-adapters.jpg)

- **Agent** runs one turn against a workspace and reports normalized tokens, cost, served model, stop reason, and tool usage.
- **Workspace** manages isolated repository state, task checkpoints, clean final code export, and history-preserving forks.
- **SmokeCheck** verifies the code still compiles and boots before grading, without revealing any test scenarios.
- **Gate** is the sole pass/fail authority, running all cumulative black-box checks in a fresh isolated process.
- **Metrics** collects optional structural signals after each task without ever blocking pass or fail.

### Five Architectural Decisions That Keep It Honest

Having five interfaces on a whiteboard is easy. Keeping new adapters cheap, old logs readable, and comparisons trustworthy takes strict guardrails enforced automatically in CI:

1. **Strict one-way boundaries.** Core and adapters communicate only through immutable data objects in a dependency-free contract layer. Automated checks fail the build if the core depends on concrete adapters, if the contract layer pulls in external packages, if one adapter imports another, or if the public contract surface drifts silently.
2. **Versioned schemas with automatic compatibility.** Every suite definition, check, provenance record, treatment description, and log event conforms to a formal versioned schema. Schema fingerprints are locked in CI, and an in-memory upcaster lets newer versions of the runner keep reading older experiment logs cleanly as formats evolve.
3. **Frozen snapshots, locked treatments, and transparent limit overrides.** When an experiment starts, the runner atomically snapshots the suite and each arm's context files. Editing live suites or guides afterward can never leak into a running or resumed arm. Changing what an arm *is* (its model, prompt context, or provider settings) is blocked on resume so comparisons stay fair, while operational safety caps (retries, token budgets, response size, step limits, timeouts) can be adjusted after a stall and are recorded automatically as explicit change notes in the log.
4. **Honest, crash-proof cost and telemetry accounting.** Every step appends a validated event to an append-only log. Report totals sum individual iterations rather than only completed tasks, so a stall or crash mid-attempt never hides spent tokens. Prompt-cache and reasoning tokens are normalized, truncated model responses are counted, the actual model served by the provider is recorded, unknown pricing is reported as unavailable rather than zero, and generated reports are deterministic with no hidden averages or pre-judged verdicts.
5. **Blind delivery, scrubbed environments, and path privacy.** The built-in API agent exposes only six path-jailed file tools with no shell access and no agent-callable smoke check. Only the *name* of the credential environment variable is accepted and stored, preventing an API key from ever being sent to the wrong host. Smoke checks and gates execute in fresh child processes with an allow-listed environment, and every log, traceback, feedback message, and report strips local workstation paths automatically.

## Inside One Task Loop

For every task in order, the core drives the same bounded loop:

![A small loop around five contracts](five-contracts-loop.jpg)

1. **Blind prompt assembly.** The agent sees only the current task prompt, the optional neutral interface brief, and the arm's ordered context blocks. Future tasks, hidden checks, reference code, and suite tests never enter the workspace.
2. **Bounded auto smoke check.** After each turn, the harness verifies the code compiles and starts in a fresh process. If it fails to boot, the agent gets a small number of fix turns inside the same iteration before grading begins (or the check can be skipped entirely).
3. **Cumulative black-box gate.** The gate runs every check from the first task through the current task, skipping only older checks explicitly retired when a later task intentionally changes a rule. Pass or fail depends strictly on observable behavior at the boundary.
4. **Deterministic feedback channel.** When checks fail and budget remains, the runner returns a capped, path-scrubbed summary of failures without ever exposing the test files on disk.
5. **Optional metrics, checkpoint, and clean export.** After grading, structural collectors record supporting evidence (size, churn, complexity, coupling), the workspace checkpoints the commit with a neutral identity, and clean final code without repository metadata or bytecode is exported for inspection.

## What `agenttrial` Does Today (`v0.2.0`)

`agenttrial` is installable directly from PyPI and runnable from any directory:

```bash
pip install agenttrial      # or: pipx install agenttrial / uv tool install agenttrial
```

What ships today:

- **Offline validation and zero-cost dry runs:** Validate suite structure, pairing, retired rules, path safety, and syntax for free. A built-in scripted stub agent runs the full loop with no API keys so suite authors can prove a working solution passes and deliberately broken variants fail before spending a cent.
- **OpenAI-compatible live runs:** Talk to OpenAI-compatible chat-completions endpoints (OpenAI, DeepSeek, OpenRouter, Gemini's OpenAI-compatible endpoint) with sequential tool calling, hashed prompt and tool definitions, automatic exponential backoff on transient failures, and omitted temperature support for reasoning models.
- **Multi-arm comparisons, replicates, and slicing:** Add new arms onto the same frozen snapshot, run independent replicates of an arm, or run a cheap slice of tasks first.
- **Generous, tunable safety defaults:** Out of the box, retry, token, response-length, step, timeout, and smoke-check caps are set high enough that multi-file runs do not stall prematurely - and can be tightened on demand for tight budgets.
- **Safe resume and history-preserving forks:** Model stalls (budgets, steps, context overflow) and provider failures (rate limits, outages, network drops) are cleanly separated and resumable from the last clean checkpoint. You can also fork a new arm from any passed task with full git history.
- **Live observability and safe concurrency:** Per-run locks prevent overlapping writes to the same run, live heartbeats distinguish active runs from stale ones, structured status output suggests the next action, and scrubbed debug logs stay local for troubleshooting.
- **Built-in guides and vendor-agnostic AI skills:** Packaged playbooks and assistant skills help both humans and AI agents design, validate, run, monitor, and interpret experiments consistently.

A minimal A/B comparison looks like this:

```bash
# 1. Validate the suite offline (free, zero LLM calls)
agenttrial validate agenttrial-suites/codebase-decay-b2b-retail-py/suite

# 2. Run the control arm (creates the experiment and freezes the snapshot)
agenttrial run \
  --suite agenttrial-suites/codebase-decay-b2b-retail-py/suite \
  --experiment-id b2b-retail-demo \
  --arm unguided \
  --agent direct_api \
  --base-url https://api.deepseek.com/v1 \
  --api-key-env DEEPSEEK_API_KEY \
  --model deepseek-flash

# 3. Add a treatment arm (omits --suite to reuse the frozen snapshot)
agenttrial run \
  --experiment-id b2b-retail-demo \
  --arm guided \
  --agent direct_api \
  --base-url https://api.deepseek.com/v1 \
  --api-key-env DEEPSEEK_API_KEY \
  --model deepseek-flash \
  --context agenttrial-suites/codebase-decay-b2b-retail-py/treatments/path_a_guide.md

# 4. Print the summary and write the deterministic report
agenttrial report b2b-retail-demo
```

## Current Boundaries, Roadmap, and Non-Goals

I want to be just as honest about what `agenttrial` does *not* do yet:

- **Today's scope:** Only OpenAI-compatible HTTP endpoints and the offline stub agent are implemented. Suites currently use Python black-box checks and smoke checks. Subprocess execution scrubs environment variables, but filesystem and network access are not yet OS-sandboxed - run untrusted code under a disposable OS user or machine.
- **Planned next:** Every upcoming capability slots behind one of the existing five contracts:
  - External coding-agent CLIs (Claude Code, Codex, opencode) with their native tools and telemetry.
  - Language-agnostic shell smoke checks, HTTP and command-line black-box gates, and TypeScript/Go structural metrics.
  - Remote pinned git suite resolution and pre-rollout CI gates that compare baseline and candidate setups.
  - Containerized workspaces for multi-service experiments when a real experiment demands them, plus an optional static report viewer.
- **Explicit non-goals:** `agenttrial` will not become a hosted SaaS runner, a public benchmark leaderboard, a general-purpose coding agent, or a repo with domain suites bundled inside it. Keeping the core small and separate from the questions it tests is the whole point.

## Links

- **Package (PyPI):** [pypi.org/project/agenttrial](https://pypi.org/project/agenttrial/)
- **Runner:** [hamednourhani/agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [hamednourhani/agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [hamednourhani/agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)
- **Frozen original harness & run:** [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) · [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs)

If you model a different domain or spot a blind spot in these boundaries, I'd love to hear about it.
