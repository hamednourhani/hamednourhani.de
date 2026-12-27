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

As before, the agent builds a B2B retail system one task at a time, starting each task with a fresh session. It never sees the tests. A task passes only when all the black-box scenarios so far pass.

No single number answers the question, so I judge every setup on three things together:

- **What it costs:** money and time.
- **How reliably it works:** how often a task passes on the first try, and how often new work breaks an earlier task.
- **What code it leaves behind:** total size, the largest file, the most complex function (how many paths run through it), a maintainability score for the weakest file (0 to 100, higher is better) and the share of duplicated code.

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

## The Whole Picture First

All nine setups passed every task and every scenario, with no stalls. From the outside they look the same. Underneath they don't.

![Scorecard of all nine setups over tasks 1 to 11: cost, minutes, first-try passes, earlier tasks broken, lines of code, largest file, worst function, weakest file score and duplicated code](exp03-scorecard.jpg)

No row is green all the way across. The cheapest run left some of the worst code. The run with the simplest functions was the most expensive. So each choice buys something and gives something up.

Totals also hide when things happened, so here are four of the setups task by task:

![Cost of each task, largest file and most complex function from task 1 to 11 for no guide, full guide, four hints and bloated guide](exp03-trends.jpg)

- **With no guide, the code piles up steadily.** One file grows with every task, and its most complex function keeps getting worse, while most tasks stay cheap.
- **With guidance, the shape levels off.** The files stay far smaller. How complex the functions get depends on which guidance.
- **Task 10 is the hard one.** It reverses a credit rule. It is expensive for everyone, and both the no-guide and full guide runs broke earlier work there.

The next three sections take the questions this raises one at a time.

## Is More Guidance Better?

No. This is the clearest result of the whole experiment.

**Cost and time:** the bloated guide cost about 1.7 times as much as the full guide, and its 11 tasks took longer than all 23 tasks did with no guide. It was more expensive on almost every task, not because of one bad one.

**Reliability:** it broke nothing, but it passed fewer tasks on the first try.

**Code:** it had the simplest functions of all nine setups, and also the most code by far, about twice as much as the full guide.

The money goes into text the agent reads and writes. Writing is the expensive part: it made up more than half of the cost in every setup, because re-reading cached text is very cheap. The bloated guide caused much more of both:

- **Too many small files.** It capped files at 120 lines. The agent ended up with 60 files where the full guide run had 28, and one file still grew past 500 lines.
- **Documents to maintain.** Three documents had to be updated on every task. By task 11 they held about 100 KB of text.
- **Cut-off replies.** Seven replies hit the model's length limit and stopped halfway, so the agent spent extra turns recovering.

If I had measured only function complexity, this would have looked like the best guide.

## Can Four Hints Replace a Full Guide?

The four hints were: group code into modules by feature, keep the entry point thin, keep shared rules in one place, and split files naturally as features arrive.

**Cost and time:** with only these hints, the run cost about a fifth less than with the full guide and finished sooner. It still cost more than having no guide.

**Reliability:** it broke nothing, and passed one task fewer on the first try.

**Code:** it split the code into the same number of modules, 28, with less code in total and a smaller largest file. Inside those files it was rougher: a more complex worst function, a weaker weakest file and nearly twice the duplication.

So the hints replace the full guide for **splitting** the code, not for its **quality**.

### Was refactoring the expensive part?

I expected the rule "refactor continuously" to explain most of the full guide's cost. It did not. Removing it, and allowing some duplication, saved only about 7%. The code stayed about as good, and the run broke more earlier work.

I also tried the reverse: **only** the refactoring rules. Without being asked, the agent split the code into modules, with simple functions and the least duplication of all nine setups. But it kept rewriting working code. It passed the fewest tasks on the first try, broke the most earlier work and cost almost as much as the full guide.

## Does Knowing What Comes Next Help?

**The code: no.** The agent had the list of all upcoming releases and still put nearly everything into one file of about 3,600 lines, with the most complex function of any setup. Two other wordings of the roadmap, tried on the first five tasks, ended with one big file too.

**Cost and reliability: it looks like it, but I don't trust that yet.** The roadmap run was the cheapest and fastest, and broke nothing. Here is its cost split into task 10 and everything else:

![Cost split into task 10 and the other ten tasks for no guide, roadmap, and roadmap plus four hints](exp03-task-ten.jpg)

Outside task 10, the roadmap alone saved almost nothing, and the roadmap with hints cost slightly more. The whole lead comes from getting task 10 right the first time. It is tempting to say the agent was prepared for the change. But the two hint runs knew nothing about the future and also got through task 10 without breaking anything. With one run each, I can't tell foresight from luck.

Adding the four hints to the roadmap did change the code: 23 modules instead of one big file, for a slightly higher cost. It kept much of the duplication, though.

### And a code map?

One setup had the four hints and also had to keep a short `ARCHITECTURE.md` listing where everything lives. It matched or beat the hints alone in every column of the scorecard, which makes it the most interesting middle ground here.

I still can't say the map is why. Most of the cost gap comes from the last two tasks, and although the agent searched the code less, it used its tools about as often overall. This is the result I would most want to repeat.

## What I Take From This

Here is how my expectations held up:

| What I expected | What happened |
| --- | --- |
| Knowing the roadmap would make the agent split the code | **Did not hold.** It stayed one big file. |
| A roadmap would cut cost and rework | **Unclear.** The gain sits in one task. |
| A few hints would cost less than the full guide | **Held**, with weaker code inside the files. |
| Continuous refactoring caused most of the full guide's cost | **Did not hold.** Removing it saved little. |
| A code map would pay for itself by task 11 | **Unclear.** Cheaper, but I can't show why. |
| A bloated guide would cost more | **Held**, by a wide margin. |

The bigger lesson for me is that one measure can point the wrong way. Cost alone favours the roadmap run, which left one very large file. Function complexity alone favours the bloated guide, which was by far the most expensive.

If you write guidance for coding agents today, I would start short, leave out anything the task doesn't need, and then look at the cost, the failures and the code together.

## What This Does - and Doesn't - Prove

- **One run per setup.** Small gaps, in any column or chart, are ties until repeated runs say otherwise. The bloated guide's gap is large enough that I trust its direction.
- **Only 11 tasks.** I had planned all 23, but the main signals had already appeared by task 11, so I stopped there to control spend. The monolith may still look very different later.
- **Mostly exploration.** Only the roadmap question was written down before the runs. The other variations came as results arrived.
- **Code measures are clues, not a verdict.** Passing the black-box scenarios is the only gate. Size, complexity and duplication hint at how hard the next change may be, but I have not measured that here.
- **One narrow setting.** Greenfield, in-memory Python, one inexpensive model (`deepseek-flash`), a fresh session for every task.
- **Baselines ran separately.** They ran the evening before, on a slightly older version of the runner.
- **Costs are list prices.** Off-peak rates applied to logged tokens, not checked against the invoice.

## What's Next

This experiment closes here. Next up are different dimensions of the problem: hidden tests on the finished codebases, stronger reasoning models, and typed languages where the compiler catches wiring mistakes.

## Inspect It Yourself

Everything from this run is public, including every guidance text, the generated code and the raw logs:

- **Full report for this experiment:** [`experiments/exp03-b2b-known-roadmap-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp03-b2b-known-roadmap-py)
- **Baselines:** [`experiments/exp02-b2b-compact-py/`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp02-b2b-compact-py)
- **Runner:** [hamednourhani/agenttrial](https://github.com/hamednourhani/agenttrial)
- **Suites:** [hamednourhani/agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [hamednourhani/agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)

If you see a flaw in the setup, or you want your own guide tested this way, let me know.
