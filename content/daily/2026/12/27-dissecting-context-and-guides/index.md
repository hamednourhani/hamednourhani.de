---
title: "Testing codebase decay in Python: taking the AI guide apart"
date: 2026-12-27T11:30:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "metrics"]
---

## Where We Left Off

In [Testing codebase decay in Python: when the monolith beat modular code](/daily/2026/12/23-exp01-when-the-monolith-won/), the agent with no guidance grew one big file, and it still beat the guided, modular codebase on cost and speed.

That left me with a sharper question than "guide or no guide": **which parts of a guide actually help, and which ones only add to the bill?**

My assumption was that much of the extra cost came from the heavy rules and constant refactoring, and that the monolith came partly from the agent not knowing where the product was heading. If so, something much leaner than my full guide should do as well or better.

As before, the agent builds a B2B retail system one task at a time, starting each task with a fresh session. It never sees the tests. A task passes only when all the black-box scenarios so far pass, and breaking an earlier one counts as a regression.

## Taking the Guide Apart

To make this affordable, I first packed the 37 tasks into 23 denser ones, keeping all the black-box scenarios. I reran the two starting points on that compact suite, **no guide** and the **full guide**, and over all 23 tasks the guided run still cost about 1.8 times as much. So the gap was still there to explain.

Then I added seven variations. Each got the same tasks, the same tests and the same model. Only the guidance text changed.

![Nine setups: two baselines and seven variations of the guidance text, all facing the same tasks and tests](exp03-setups.jpg)

Here is what each setup received. The file names link to the exact text in the suites repo.

**The two starting points**

- **No guide:** only the tasks, with no extra file.
- **Full guide** ([`guided_v2_guide.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/guided_v2_guide.md)): my 83-line engineering guide, with coding guardrails, strict "don't repeat yourself" rules, a routing template, continuous refactoring and an `ARCHITECTURE.md` to keep current.

**Added to no guide**

- **Roadmap** ([`known_roadmap_v3.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/known_roadmap_v3.md)): the 23 releases in order, as product features only, with no coding advice.
- **Roadmap + four hints** ([`known_roadmap_v4.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/known_roadmap_v4.md)): the same roadmap plus four short bullets on how to structure code.
- **Four hints** ([`lightweight_hints_only.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/lightweight_hints_only.md)): only those bullets. Group code into modules by feature, keep the entry point thin, isolate shared rules, and split naturally as features arrive.
- **Four hints + code map** ([`hints_only_with_map.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/hints_only_with_map.md)): the hints plus one rule to read and update a short `ARCHITECTURE.md` listing what each module does and where each operation lives.
- **Refactoring rules only** ([`refactor_only.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/refactor_only.md)): refactor continuously and remove duplication early, with nothing about how to split modules.

**Changed from the full guide**

- **Guide without refactoring** ([`guided_no_refactor.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/guided_no_refactor.md)): the refactoring section removed, and the duplication rule relaxed to "wait for the third repeat".
- **Bloated guide** ([`bloated_context.md`](https://github.com/hamednourhani/agenttrial-suites/blob/main/codebase-decay-b2b-retail-py-compact/treatments/bloated_context.md)): the full guide plus hard limits on file, function and parameter size, docstrings everywhere, three documents to keep current and handbook pages on unrelated topics such as SQL and Kubernetes.

## Same Tests, Very Different Bills

All nine setups passed every task and every scenario, with no stalls. From outside the gate they look the same. The bills don't.

![Cost per setup over tasks 1 to 11, from the roadmap run at the low end to the bloated guide at the high end](exp03-cost.jpg)

The chart raises three questions. Why is the bottom bar so long? Can a tiny guide replace a long one? And why does knowing the roadmap look like the cheapest option of all?

## Why the Bloated Guide Cost So Much

This is the clearest result. The bloated guide cost far more than any other setup, about 1.7 times the full guide, and took longer for 11 tasks than the no-guide run needed for all 23.

It didn't follow the folder layout it was given. To stay under the file size limit it scattered the code into many tiny files, roughly doubled the amount of code compared with the full guide, and still broke that limit. Its three documents grew on every task and had to be read and rewritten. Several replies were long enough to get cut off, which forced retries.

One thing did improve: its functions were the simplest of all nine setups. A complexity metric alone would have called this a success.

If a gate only checks pass or fail, none of this shows. So if more text is this costly, how little is enough?

## Can Four Hints Replace a Full Guide?

For modularity, largely yes. With only the four hints, the agent built as many modules as with the full guide, and paid about a fifth less. It was cheaper on 9 of the 11 tasks.

It was not free of trade-offs. Compared with the full guide, the most complex function had more branches, the weakest file scored lower on maintainability and there was nearly twice as much duplicated code. What I got was the same number of modules, not the same quality.

I also checked my favourite suspect. I expected the "refactor continuously" section to cause most of the full guide's cost. Removing it, and relaxing the duplication rule with it, saved only about 7%. That run also broke earlier features twice.

The opposite test surprised me too. With **only** refactoring rules, the agent split the code into modules without being asked and had the least duplication of all. But it rewrote so much that it needed the most retries, and it cost almost as much as the full guide.

There is one catch. The hints still cost more than having no guide at all. They are a cheaper way to get modules, not yet a cheaper way to build. That is where the roadmap looked like it might help.

## Does Knowing What Comes Next Help?

Not with structure. The agent knew what was coming and still put nearly everything into one file. Two other wordings of the roadmap, tried on the first five tasks, ended the same way. It also didn't build future features early.

With cost, it first looked like it did. The roadmap run came out cheapest, and I read that as foresight paying off. Then I looked task by task:

![Cost split into task 10 and the other ten tasks for no guide, roadmap, and roadmap plus four hints](exp03-task-ten.jpg)

The whole lead comes from task 10, where the credit rule is reversed. The no-guide run broke an earlier feature there and needed a second try. The roadmap runs got it right the first time. But the two hint runs, which knew nothing about the future, also got through it without breaking anything. So it may be foresight, or just one run's bad luck for the no-guide setup.

Task 11, the event log, cut the other way. The full guide passed it on the first try, while the roadmap and hint runs needed more than one attempt, mostly because replies were cut off.

The code map tells a similar story. The run with it was cheaper than the run with hints alone, but most of that gap comes from the last two tasks. It searched the code less often, yet made about the same number of tool calls overall, so I can't say the map is why.

## What I Take From This

![What held up: bloat is expensive, short hints split the code with trade-offs, roadmap and code map are not proven yet](exp03-findings.jpg)

Here is how my expectations held up:

| What I expected | What happened |
| --- | --- |
| Knowing the roadmap would make the agent split the code | **Did not hold.** It stayed one big file. |
| A roadmap would cut cost and rework | **Unclear.** The gain sits in one task. |
| A few hints would cost less than the full guide | **Held**, with weaker code quality. |
| Continuous refactoring caused most of the full guide's cost | **Did not hold.** Removing it saved little. |
| A code map would pay for itself by task 11 | **Unclear.** Cheaper, but I can't show why. |
| A bloated guide would cost more | **Held**, by a wide margin. |

If you write guidance for coding agents today, I would start short, leave out anything the task doesn't need, and check the bill and the code, not only whether the tests pass.

## What This Does - and Doesn't - Prove

- **One run per setup.** Small cost gaps are ties until repeated runs say otherwise. The bloated guide's gap is large enough that I trust its direction.
- **Only 11 tasks.** I had planned all 23 and stopped early to control spend. The monolith may look very different later.
- **Mostly exploration.** Only the roadmap question was written down before the runs. The other variations came as results arrived.
- **One narrow setting.** Greenfield, in-memory Python, one inexpensive model (`deepseek-flash`), a fresh session for every task.
- **Baselines ran separately.** They ran the evening before, on a slightly older version of the runner.
- **Costs are list prices.** Off-peak rates applied to logged tokens, not checked against the invoice.

## What's Next

First, repeat the close setups, because that decides whether any of the small gaps are real. Then run the roadmap with a code map over all 23 tasks. After that: hidden tests on the finished codebases, stronger reasoning models, and typed languages where the compiler catches wiring mistakes.

## Inspect It Yourself

Everything from this run is public, including every guidance text, the generated code and the raw logs:

- **Full report for this experiment:** [`experiments/exp03-b2b-known-roadmap-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp03-b2b-known-roadmap-py)
- **Baselines:** [`experiments/exp02-b2b-compact-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py)
- **Runner:** [hamednourhani/agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [hamednourhani/agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [hamednourhani/agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)

If you see a flaw in the setup, or you want your own guide tested this way, let me know.
