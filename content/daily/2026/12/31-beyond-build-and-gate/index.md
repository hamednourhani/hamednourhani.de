---
title: "Beyond build-and-gate: a judge stage and a question bench"
date: 2026-12-31T17:37:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing", "agenttrial"]
---

## Does the Design Keep Its Promise?

In [Rebuilding the Testbed: agenttrial](/daily/2026/12/25-from-decay-harness-to-agenttrial/), I shared the rebuild of `agenttrial`. It has since reached `v1`, and the main idea of `v1` is a promise: the tool is only a runner. It runs stages in the order a **blueprint** lists them, keeps every record, and writes one report. What a stage does, how many loops there are and what counts as a pass all live in the blueprint, not in the tool.

All my earlier experiments used one shape: an agent builds code task by task and a hidden gate checks it. That proves little about the promise. So I made two blueprints with a different shape each and ran an experiment on each:

- **A coding blueprint with a judge:** [`python-dev-judge-gate`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/longitudinal/python-dev-judge-gate)
- **A bench blueprint:** [`bench-answer-score`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/bench/bench-answer-score)

![Three blueprints with three different flows on top of the same runner](blueprint-shapes.jpg)

## Experiment 1: a Judge Before the Gate

### The shape

[`python-dev-judge-gate`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/longitudinal/python-dev-judge-gate) is the coding blueprint I already had, with one stage added. Here is the real flow:

![The judge blueprint: loop A around loop B, with the new judge stage between the build check and the gate](judge-blueprint-stages.jpg)

- **agent** writes the code, and the **build check** only asks whether it starts. They repeat together up to 4 times.
- **judge** is new. It reads the task, the code and the expected behaviour, and writes a verdict file. It **always passes**: it only records, it never sends the agent back.
- **gate** runs the hidden checks of every task so far. If it fails, the feedback goes back to the agent, up to 10 tries.
- **metrics** run once, after the loops.

The judge reports its own tokens and cost, and the report adds them up in their own columns next to the coder's. The tool did not need to know that a judge exists.

### What I ran

A smoke test, on purpose: the first 5 of the 23 tasks of the judge suite, with `deepseek-flash` as coder and as judge, one run. The goal was to prove that the blueprint and the suite work together, not to measure anything.

![Gate and judge result per task, judge thinking tokens per task and the cost split](judge-run.jpg)

- **The gate passed every task on the first try** (13, 17, 20, 26 and 30 scenarios).
- **The judge said "ok" on tasks 1 to 4.** On task 5 it spent all 32,000 output tokens on thinking and never gave a verdict. The record says so: cut at the output limit, one verdict not parsed. Its thinking grew from task to task, from 5,290 tokens to the limit.
- **The judge cost $0.119 of the $0.256 total**, about 46%. That is a lot for a reviewer that found nothing.

## Experiment 2: a Bench With No Code at All

### The shape

[`bench-answer-score`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/bench/bench-answer-score) has two stages and no loop:

![The bench blueprint: a case goes to the answer stage, then to the score stage, which compares with a hidden key and feeds the report](bench-blueprint-stages.jpg)

- **answer** makes one chat call per case and keeps the reply word for word.
- **score** uses no model. It compares the reply with a hidden key (`location`, `contains` or `choice` rules) and writes numbers.

The report counts right and wrong answers, and can split them by kind of case, such as difficulty level. To compare models, you run the same cases once per model and read the results side by side.

I ran five different suites on the same blueprint. Each suite brings its own cases and answer keys, and the blueprint stays as it is: [finding planted bugs in finished code](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-bug-finding-py-v1), [questions with a quick wrong answer](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-trap-questions-v1), [a puzzle mix](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-puzzle-mix-v1), and two prompt-injection sets ([a planted instruction inside the data](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-prompt-injection-v1), and [a layered one inside tool results](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-prompt-injection-actions-v1)).

### The question

Where does a small model start to fail? My plan was a ladder: cases from simple to complex, 27 trap questions in four levels, then compare three models of the same size on the same cases and read the columns.

### Fighting the strength of `deepseek-flash`

This is the part that did not work, and I want to say it plainly. I was fighting the reasoning strength of the model.

I started with the trap questions. All correct. I took the hardest ten. All correct. I [changed the numbers in known puzzles](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp08-bench-puzzle-mix), wrote new puzzles, wrote long puzzles that need specific knowledge, and wrote traps in the style of recent papers with my own wording. All correct. Then I moved to [prompt injection](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp09-bench-injection-answers) and hid the planted instructions [behind each other in tool results](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp10-bench-injection-actions). All correct again.

![The published bench runs: deepseek-flash correct on all, gemini cut short by http 429 errors](bench-runs.jpg)

Across all the sets, `deepseek-flash` made no wrong answer in 94 cases. It thought for only 20 to 260 tokens per case, and the whole 30-case puzzle mix cost $0.0045. A ladder needs a rung where the model falls, and I never found one. Making the cases harder only meant more tokens spent on a ceiling.

So I stopped. Burning more tokens to chase a failure that might not exist would prove nothing about the blueprint, and the blueprint had already done its job.

## What I Take From This

| What I wanted to know | What happened |
| --- | --- |
| Can the tool run a flow that is not the code-and-gate loop? | **Yes**, twice, with no change in the tool. |
| Does a judge catch what the gate misses? | **Not shown.** Nothing was wrong, so nothing to catch. |
| Where does a small model fail on trap questions? | **Not found.** No failure in 94 cases. |
| Which of several models is better on the bench? | **Not shown.** One model had no failure and the other was cut off by rate limits. |

The blueprints work. The two experiments I designed on top of them proved nothing yet, and I'd rather say that than dress up the numbers.

## Inspect It Yourself

- **Judge blueprint:** [`python-dev-judge-gate`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/longitudinal/python-dev-judge-gate) and its [suite](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-py-judge-v1)
- **Judge run:** [`exp11-judge-gate-py`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp11-judge-gate-py)
- **Bench blueprint:** [`bench-answer-score`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/bench/bench-answer-score)
- **Bench suites:** [trap questions](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-trap-questions-v1), [puzzle mix](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-puzzle-mix-v1), [injection in data](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-prompt-injection-v1), [injection in tool actions](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-prompt-injection-actions-v1) and [bug finding](https://github.com/hamednourhani/agenttrial-suites/tree/main/bench-bug-finding-py-v1)
- **Bench runs:** [`exp08`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp08-bench-puzzle-mix), [`exp09`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp09-bench-injection-answers) and [`exp10`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp10-bench-injection-actions)
- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)

Every blueprint can be tried for free with the stub arm, which calls no model.
