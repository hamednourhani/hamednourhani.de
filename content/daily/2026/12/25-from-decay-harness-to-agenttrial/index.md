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

- **[agenttrial](https://github.com/hamednourhani/agenttrial)** - the reusable runner, completely free of domain-specific identifiers.
- **[agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)** - treatment-neutral Suite Packs holding the standing brief, ordered task prompts, hidden black-box scenarios, optional reference code, and mutation tests.
- **[agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)** (or any local `--runs-root`) - the permanent record holding frozen suite snapshots, per-arm treatments, append-only event logs, exported final code, and deterministic reports.

![Splitting the runner from the suites](splitting-runner-from-suites.jpg)

The suite is the question and the ruler, the runner applies it identically to every arm, and the runs folder is the permanent record.

## Architecture: A Small Core Around Five Contracts

The longitudinal loop almost never changes: freeze the suite, hand the agent one blind task, check it, retry within a budget, log, and report. What changes is everything around it - today OpenAI-compatible API calls and Python subprocess gates, tomorrow coding-agent CLIs, HTTP/CLI gates, other languages, and containerized sandboxes.

If the core engine imported Python test logic or a specific LLM SDK, every new experiment would mean surgery on the engine. Instead, the core owns only orchestration, snapshotting, schema validation, feedback formatting, and append-only logging. Everything swappable plugs into one of five typed `Protocol` contracts:

![Small core surrounded by five contracts and pluggable adapters](core-contracts-adapters.jpg)

- **Agent** runs one turn against a workspace and returns normalized tokens, cost, served model, stop reason, and tool stats (`direct_api`, `stub`).
- **Workspace** manages isolated git state, task checkpoints, clean final code export, and history-preserving forks (`local_git`).
- **SmokeCheck** verifies the code still compiles and boots before grading, revealing zero scenarios (`python_callable`).
- **Gate** is the sole pass/fail authority, running all cumulative black-box scenarios in a fresh child process (`python_subprocess`).
- **Metrics** collects optional structural signals after each task without ever blocking pass/fail (`baseline_git`, `python_ast`).

### Five Architectural Decisions That Keep It Honest

Having five interfaces on a whiteboard is easy. Keeping new adapters cheap, old logs readable, and comparisons trustworthy takes strict guardrails enforced in CI:

1. **Strict one-way layer boundaries.** Core and adapters exchange only frozen dataclasses from a standard-library-only `contracts/` package. `import-linter` fails CI if `core/` imports concrete adapters, if `contracts/` depends on anything external, or if one adapter imports another. The public `contracts.__all__` surface is snapshot-pinned in tests so changes cannot slip in silently.
2. **Versioned JSON Schemas with in-memory upcasting.** Five formal schemas (`suite`, `scenario`, `provenance`, `treatment`, `run-log`) govern every suite input and output file. Their SHA-256 hashes are pinned in CI, and an in-memory upcaster lets newer runners keep reading older experiment logs cleanly as formats evolve.
3. **Snapshot-first execution and frozen treatment identity vs. overridable limits.** The moment an experiment starts, the runner atomically copies the suite into `snapshot/` (writing `provenance.json` last as the completion marker) and snapshots every `--context` file into `treatments/<arm>/context/`. Live edits to suites or guides can never leak into a running or resumed arm. Passing a treatment flag on resume is rejected outright (`exit 2`), while operational safety caps (`--max-iters`, `--max-task-tokens`, `--max-response-tokens`, `--step-cap`, `--auto-smoke-retries`, `--request-timeout`, `--provider-retries`) can be adjusted on resume and are recorded transparently in `limits_changed` notes.
4. **Event-stream telemetry with honest cost accounting.** Every step appends a schema-validated JSON line to `run-log.jsonl`. Totals sum `iteration_finished` events rather than only `task_finished`, so a crash or stall mid-attempt never hides spent tokens. Input tokens always include `cached_tokens`, reasoning tokens and `served_model` are tracked, truncated replies (`finish_reason=length`) are counted under `extensions.direct_api.truncated_responses`, unknown `(host, model)` pricing reports `n/a` (never `$0`), and `REPORT.md` is byte-identical on regeneration with no hidden averages or pre-judged verdicts.
5. **Blind delivery, env scrubbing, and path privacy.** `direct_api` exposes six pure path-jailed file tools (`read_file`, `write_file`, `edit_file`, `list_files`, `delete_file`, `search_files`) with no shell access and no agent-callable `smoke_check`. Only the environment variable *name* (`--api-key-env`) is accepted and stored, preventing keys from ever being sent to the wrong host. Smoke checks and gates run in fresh child processes with an allow-listed environment (`PATH`, `PYTHONDONTWRITEBYTECODE=1`, `PYTHONPATH=<workspace>`), and `PathScrubber` strips workstation paths from logs, tracebacks, gate feedback, and reports.

## Inside One Task Loop

For every task in natural order (`task_01`, `task_02`, ...), the core drives the same bounded loop:

![A small loop around five contracts](five-contracts-loop.jpg)

1. **Blind prompt assembly.** The agent receives only the current task prompt, the optional neutral `standing_brief.md`, and the arm's ordered `--context` blocks. Future tasks, `scenarios/`, `hooks.py`, `reference/`, and `tests/` never enter the workspace.
2. **Bounded auto smoke check.** After each turn, the harness runs `SmokeCheck` in a fresh subprocess. If it fails to compile or boot, the agent gets up to `auto_smoke_retries` fix turns inside the same iteration (set `0` to skip entirely).
3. **Cumulative black-box gate.** `Gate` executes every scenario from `task_01` through the current task (minus any older checks explicitly retired via `"supersedes"` when a rule intentionally changes). Passing or failing depends strictly on observable `handle(request)` outputs.
4. **Deterministic feedback channel.** If the gate fails and budget remains, the core-owned `FeedbackFormatter` returns a capped (max 15 failures), path-scrubbed summary without ever exposing scenario files on disk.
5. **Optional metrics, checkpoint, and clean export.** After the gate finishes, `Metrics` collectors record structural evidence (such as file count, LOC, churn, complexity, or import cycles), `Workspace` checkpoints the commit with neutral git identity (`agenttrial@local`), and clean code (no `.git` or bytecode) is exported to `code/<arm>/<run_id>/`.

## What `agenttrial` Does Today (`v0.2.0`)

`agenttrial` is installable directly from PyPI and runnable from any directory:

```bash
pip install agenttrial      # or: pipx install agenttrial / uv tool install agenttrial
```

What ships today:

- **Offline validation and dry runs (`stub` agent):** `agenttrial validate` checks schemas, 1:1 task/scenario pairing, `supersedes` targets, path containment, and `hooks.py` syntax for free. The scripted `stub` agent runs the full loop with zero API keys so suite authors can prove a reference solution passes and deliberately broken mutants fail.
- **Real runs (`direct_api` adapter):** Talks to OpenAI-compatible chat-completions endpoints (OpenAI, DeepSeek, OpenRouter, Gemini's OpenAI-compatible endpoint) with sequential function calling, committed hashed prompt and tool assets, exponential backoff retries on `429`/`5xx`/network errors, and `--temperature none` support for reasoning models.
- **Arbitrary N arms x K replicates and task slicing:** Add new arms onto the same frozen snapshot, run independent replicates (`--run-id run-02`), or test a cheap subset first (`--tasks task_01..task_03`).
- **Generous, tunable safety defaults (`v0.2.0`):** Defaults are centralized in `contracts/defaults.py` (`max_iters=10`, `max_task_tokens=20M`, `max_response_tokens=16384`, `step_cap=150`, `auto_smoke_retries=3`, `request_timeout=240s`, `provider_retries=5`) so multi-file runs do not stall prematurely, and you can tighten them on demand.
- **Safe resume and history-preserving forks:** Stalls (`exit 6`: `max_iters`, `token_cap`, `step_cap`, `context_overflow`) and provider errors (`exit 7`: `infra_error`) are distinct and resumable from the task's clean base commit. `--fork-from <arm>:<run_id>@<task_id>` branches a new arm from any passed task commit with full git history.
- **Live observability and concurrency safety:** Per-run `flock` locks, atomic `.state.json` heartbeats, `stderr` progress prefixes, `agenttrial status <id> --json` (`running` / `stale` / `next_action`), and always-DEBUG scrubbed operator logs under `.logs/`.
- **Vendor-agnostic AI skills:** Two bundled playbooks (`suite-design` and `run-experiment` under `.claude/skills/`) plus built-in `agenttrial guide` output let humans and AI assistants design, validate, run, and analyze suites consistently.

A minimal A/B comparison looks like this:

```bash
# 1. Validate the suite offline (free, zero LLM calls)
agenttrial validate agenttrial-suites/codebase-decay-b2b-retail-py/suite

# 2. Run the control arm (creates the experiment and freezes snapshot/)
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

# 4. Print summary and atomically write REPORT.md
agenttrial report b2b-retail-demo
```

## Current Boundaries, Roadmap, and Non-Goals

I want the documentation to be just as honest about what `agenttrial` does *not* do yet:

- **Today's scope (Phase 1):** Only OpenAI-compatible HTTP APIs (`direct_api`) and the offline `stub` agent are implemented. Suites currently use Python black-box gates (`python_subprocess`) and smoke checks (`python_callable`). Subprocess execution scrubs environment variables, but filesystem and network access are not yet OS-sandboxed - run untrusted code under a disposable OS user or machine.
- **Planned next (Phases 2-4):** Every upcoming capability slots behind one of the existing five contracts:
  - External CLI agent adapters (`Claude Code`, `Codex`, `opencode`) with native tool and telemetry bundles.
  - Non-Python smoke checks (`shell_command`), HTTP and CLI black-box gates, and `ts_ast` / `go_ast` metrics collectors.
  - Remote git suite resolution (`git+https://...@sha#subdir=...`) and pre-rollout CI regression gates comparing `baseline` vs. `candidate` setups.
  - Containerized Docker `Workspace` sandboxes for multi-service experiments if a real experiment demands them, plus an optional static viewer over `run-log.jsonl`.
- **Explicit non-goals:** `agenttrial` will not become a hosted SaaS runner, a public benchmark leaderboard, a general-purpose coding agent, or a repo with domain suites bundled inside it. Keeping the core small and separate from the questions it tests is the whole point.

## Links

- **Package (PyPI):** [pypi.org/project/agenttrial](https://pypi.org/project/agenttrial/)
- **Runner:** [hamednourhani/agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [hamednourhani/agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [hamednourhani/agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)
- **Frozen original harness & run:** [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) · [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs)

If you model a different domain or spot a blind spot in these boundaries, I'd love to hear about it.
