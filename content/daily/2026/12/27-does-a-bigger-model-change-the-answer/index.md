---
title: "Testing codebase decay in Python: does a bigger model change the answer?"
date: 2026-12-27T18:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "metrics", "agenttrial"]
---

## Where We Left Off

In [when the monolith beat modular code](/daily/2026/12/23-exp01-when-the-monolith-won/), an agent with no guidance grew one big file and still beat the guided, modular codebase on cost and speed. In [taking the AI guide apart](/daily/2026/12/27-dissecting-context-and-guides/), I changed the guidance. The model stayed the same small, cheap one: `deepseek-flash`.

That leaves the obvious objection: **maybe a bigger reasoning model flips the result once the codebase is large.** A stronger model might find its way around many modules more easily than a small one. It might also handle one huge file even better. So I tested it.

## Starting Where the Code Is Already Big

I first tried the bigger model, `deepseek-v4-pro`, from an empty folder. Over the first three tasks it cost about five times as much and took about six times as long as the small model, and it still put everything into one file. Paying that to rebuild 17 tasks, just to reach the interesting part, made no sense.

So I forked. I took the two codebases the small model had already built up to task 17 and gave each of them to both models for the next two tasks. I name them after how they were built:

- **No guide code:** built without any guidance, mostly one big file.
- **Full guide code:** built with my full guide, split into many modules.

The **small model** is `deepseek-flash` and the **big model** is `deepseek-v4-pro`. The two new tasks:

- **Task 18, lot recall:** block a bad batch of stock everywhere it has travelled, from orders and shipments to returns and replenishment.
- **Task 19, multiple currencies:** convert prices, orders, credit and purchases, without changing how the existing single-currency answers look.

![Two codebases at task 17, each continued by the small model and by the big model for tasks 18 and 19](exp04-setup.jpg)

One catch before you read on: **bigger does not mean newer here.** The big model version served on run day dates from August 2026, and the small one from December. This compares a newer small model with an older big one.

Both models got the same settings: low reasoning effort and the same reply length limit.

## The Whole Picture

Each run does **only tasks 18 and 19**, starting from the code as it stood after task 17. Cost, time and failures are for those two tasks, and the code measures show the result after task 19.

All four runs passed all 60 scenarios, including every earlier one, with no stalls. As before, the difference is in what it took and what was left behind.

![Scorecard for tasks 18 and 19: cost, minutes, input tokens, tries, earlier tasks broken, new lines, largest file, worst function, weakest file score and duplicated code for the four runs](exp04-scorecard.jpg)

## Did the Bigger Model Change the Answer?

No. With either model, the same two tasks cost more on the full guide code than on the no guide code:

| | No guide code | Full guide code | Full guide costs |
| --- | ---: | ---: | ---: |
| Small model | $0.08 | $0.14 | 1.8 times as much |
| Big model | $0.61 | $1.00 | 1.6 times as much |

The big model made both far more expensive, but it did not change which one was cheaper. The step from 1.8 to 1.6 is too small to mean much with one run each: before the runs I had decided that only a change of at least 25% would count.

## What the Bigger Model Did Differently

### Cost

![Cost of task 18 and task 19 for the small and big model on each codebase](exp04-cost.jpg)

The big model cost several times more on every task. Its price per token is higher, and it also read more.

Task 19 on the no guide code jumps the most for the big model. It needed a second try there, which explains most of why its full guide figure looks closer (1.6 times instead of 1.8). On task 18, where nothing went wrong, the full guide code cost 2.3 times as much with the small model and 2.4 times with the big one.

### Time

![Minutes taken for task 18 and task 19 for the small and big model on each codebase](exp04-time.jpg)

It was also far slower. A task the small model finished in a few minutes took the big one between about 9 and 21 minutes.

### Reliability

![Which runs passed on the first try on each task, and which one broke earlier tasks](exp04-reliability.jpg)

Only one run stumbled, and it was the big model. On task 19 it added five new currency fields to the answers for old single-currency purchase orders. The new logic worked, but the old answers no longer looked the same, so 10 earlier tasks failed. It fixed this on the second try.

### How much code it wrote

![Lines of code added for tasks 18 and 19 by the small and big model on each codebase](exp04-new-code.jpg)

This is where the big model did better. It built the same two features with about a fifth to a quarter less code. Less code is usually less to read and maintain later, though I have not measured that here.

### Did it tidy up the code?

![Largest file and most complex function before the two tasks, and after each model finished them](exp04-cleanup.jpg)

No. Read each row from left to right: **Before** is the code both models started from, and the other two boxes are what each model left behind. Smaller numbers are better.

- **Largest file:** it grew with both models, on both codebases. The big model added a bit less, but the one big file is still one big file.
- **Most complex function:** on the no guide code it stayed about the same. On the full guide code it got worse with both models.
- **One thing did improve:** the share of duplicated code on the no guide code went down with both models, a little more with the small one. On the full guide code it did not move.

So the bigger model wrote a tighter change, but it did not restructure what was already there.

## What I Take From This

| What could have happened | What happened |
| --- | --- |
| A bigger model makes the full guide code the cheaper one | **Did not happen.** It still cost more. |
| A bigger model narrows the gap | **Not shown.** Too small to tell apart from run-to-run noise. |
| A bigger model cleans up the big file while working in it | **Did not happen.** It stayed one file. |
| A bigger model writes less code for the same feature | **Seen here**, on both codebases, with one run each. |

## What This Does - and Doesn't - Prove

- **One run per setup.** Small differences are ties until repeated runs say otherwise.
- **Only two tasks, late in the build.** This says nothing about how the bigger model would design a system from the start, or how things look many tasks later.
- **One older big model.** It does not speak for other or newer large models.
- **The starting code came from the small model.** The big model inherited both codebases.
- **Costs are list prices.** Sunday off-peak rates applied to logged tokens, not checked against the invoice.

## What's Next

I'm closing this one for `deepseek-v4-pro`. The rule for going further was a flip, and there was none.

A frontier model from another family is the more interesting test. First the runner needs proper support for prompt caching with those providers, otherwise most of the bill would go on paying full price for the same text again and again.

## Inspect It Yourself

The code and raw logs are public. The four runs were first recorded inside the earlier experiment and then moved into their own folder, without running them again or changing any numbers.

- **This experiment:** [`experiments/exp04-b2b-pro-fork-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp04-b2b-pro-fork-py)
- **The starting codebases:** [`experiments/exp02-b2b-compact-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py)
- **Tasks, tests and guide:** [agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites/tree/main/codebase-decay-b2b-retail-py-compact)
- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)

If you have a model or a setup you want tested this way, let me know.
