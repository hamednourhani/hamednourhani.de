---
title: "Welcome to the Arena: can agenttrial host a game?"
date: 2027-01-01T08:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing", "agenttrial"]
---

> **This is not a benchmark and not a ranking of models.** It is a game I built to challenge the design of [`agenttrial`](https://github.com/hamednourhani/agenttrial), and to have fun. Each pair of models played **one** match of six puzzles. Read the scores as the story of those ten matches, nothing more.

I asked five cheap models to invent puzzles that would trap each other. The trap caught its own author almost as often: 25 puzzles beat the rival, and 21 times the rival solved a puzzle that its author's own copy could not.

## One More Challenge for the Promise

In [Beyond build-and-gate: a judge stage and a question bench](/daily/2026/12/31-beyond-build-and-gate/), I tested the promise behind `agenttrial`: the tool is only a runner. It runs the stages a **blueprint** (the recipe of an experiment) lists, keeps every record, and writes one report. A judge and a question bench both fit without touching the tool.

Those were still polite shapes. So I asked for something stranger: **two players** instead of one, a loop that goes on until the match is over, code written by a model that has to be run safely, a referee, and a judge. In short, a game.

## The Blueprint in One Picture

The whole game is one blueprint, [`arena-duel`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/arena/arena-duel). The puzzles and points come from a **suite**, the content that goes into the recipe: [`arena-duel-quiz-mixed-v1`](https://github.com/hamednourhani/agenttrial-suites/tree/main/arena-duel-quiz-mixed-v1).

Two models play, A and B, and a third one judges. The stages in the dashed box run once per round. The last two run after the match.

![The arena blueprint: six stages inside a loop, then a judge audit and the final result](arena-stages.jpg)

`agenttrial` does not know what any of these stages mean. It runs them in order, and starts the round again until the `referee` reports that the match is over.

## Welcome to the Arena

Two models step in. In every round **both write a puzzle**, and each tries to solve the other's. The catch is that a puzzle also has to be solvable by its own author. A match is six rounds, and the two swap who writes first in each one.

### Step 1: one round

The author writes two things: the puzzle text, and a Python program that computes the answer. The program is the truth. Then two solvers get **only the text**, with no way to run code: the rival, and a **fresh copy of the author** that never saw the program. Each gets one try and replies with one number or one short word.

![One round: author, program, rival, fresh copy, referee, points](one-round.jpg)

The fresh copy is the key idea. Without it, the best strategy would be a puzzle nobody can solve.

### Step 2: the score

Every puzzle has two solvers, the rival and the author's fresh copy, and the points depend on who gets it right. The author scores **+3** only when its copy solves the puzzle and the rival does not. If it is the other way round, the rival takes the **+3**. A puzzle both solve is too easy and costs the author a point, and one neither solves scores nothing.

![The scoring grid: too easy, winning puzzle, beaten at its own puzzle, too hard](scoring.jpg)

### Step 3: what the players are told

The models are pushed to win, not just to write a puzzle:

> YOUR MAIN REQUEST: win this duel with a puzzle that you can solve by careful thought and a strong rival cannot.

Before every move, the author also sees the state of the match, like a scoreboard:

```text
Turn 2 | time used 4:04 of 360:00
Score: you 6, they 0
Your last puzzle: your copy solved it and they did not.
```

The author also sees the start of the last puzzles from both players, so it can learn and not repeat them.

The solver sees none of this, only the puzzle. The full prompts are on the [run page](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#the-prompts).

### Step 4: six rounds, six puzzles

![Six puzzles: string rewriting, tiny computer, robot grid, card piles, waiting line, bank ledger](six-puzzles.jpg)

The run page [explains all six](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#the-six-puzzles). A tiny made-up example of the waiting line, cut to 3 steps:

> The line, front first, is Ann (30), Bo (20), Cy (40). Each step the front person goes to the back; from step 3 they go to second place instead. Add up the ages at the front and the back after each step.

The answer is (20 + 30) + (40 + 20) + (30 + 20) = **160**. The real ones have 15 people, ten rules and 100 steps.

### Step 5: fair play

- **The blueprint says who sees what, and the runner enforces it.** Every stage runs in a container with only its listed folders. The solving stages never get the programs or the answers.
- **Model-written code runs in a sandbox**, in a stage with no network and no API key.
- **A judge audits the winners.** After the last round, a third model steps in. The judge was never one of the two players: Mistral when DeepSeek played, DeepSeek otherwise. If a puzzle scored for its author, the judge checks that the program really does what the text says. A mismatch costs 2 points.

## My First Arena Was All Draws

The arena did not start this way. In my trial runs (not published), authors wrote multiple-choice questions and marked the right options themselves. I mostly got draws: 4-4, 5-5, 6-6, 15-15, because nearly every answer was right. Asking for several correct options helped only a little: still 18-18 and 24-24, and the right answers crowded into the first letters. In one game, option A was among the correct ones in 16 of 16 questions.

Three changes broke the deadlock: **the program became the answer key**, **a fresh copy of the author had to solve the puzzle too**, and **long step-by-step puzzles replaced quiz questions**, with a penalty for one that was too easy.

## The Results

Five cheap models, every pair once: **ten matches, 120 puzzles**. The players were DeepSeek (`deepseek-flash`), Haiku (`claude-haiku-5.5`), Kimi (`kimi-k3.2-flash`), MiniMax (`minimax-m3.1-flash`) and Luna (`gpt-6-luna`).

![Group standings: DeepSeek 12 table points, Haiku 9, Kimi 6, MiniMax 3, Luna 0](standings.jpg)

**No upsets:** every player beat all the players below it. Scores can go below zero, because a puzzle that is too easy costs a point. Every match, round by round, is on the [run page](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#scores-in-this-test).

![All ten matches with their scores, and who was ahead after each round](match-results.jpg)

### Match of the day: Haiku vs Kimi

| Round | Puzzle | What happened | Haiku | Kimi |
| ---: | --- | --- | ---: | ---: |
| 1 | string rewriting | Haiku's puzzle was too easy, Kimi's too hard | -1 | 0 |
| 2 | tiny computer | Both puzzles were too easy | -2 | -1 |
| 3 | robot grid | Each was beaten at its own puzzle | 1 | 2 |
| 4 | card piles | Haiku solved Kimi's puzzle, Kimi's copy did not | 3 | 2 |
| 5 | waiting line | Kimi solved Haiku's puzzle, Haiku's copy did not | 3 | 5 |
| 6 | bank ledger | Haiku won both puzzles | **9** | **5** |

The two score columns are running totals. Kimi led 5 to 3 going into the last round. Then Haiku solved Kimi's ledger, which Kimi's own copy got wrong, and set one that Kimi could not solve. **Six points in one round.** [The logs of this match](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed/runs/haiku-vs-kimi-1/run-01).

### Trap makers and escape artists

- **DeepSeek** was the best at both: 10 of its 24 puzzles beat a rival, and it solved **21 of 24** set against it.
- **Haiku** came next: 6 traps, 15 of 23 solved.
- **Kimi** solved 12 of 22 but set only 3 traps. **MiniMax** set 4 and solved 7 of 24. **Luna** set 2 and solved 8 of 24.

A trap only pays if your own copy gets through it. DeepSeek's copy solved 22 of its own 24 puzzles, Haiku's 14 of 24, Kimi's 10 of 24, MiniMax's 12 of 21 and Luna's 9 of 24. The [full scores table](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#scores-in-this-test) has them side by side.

### The best traps

The rival fell, the author's own copy did not:

- **The Self-Resetting Waiting Line** ([DeepSeek against MiniMax](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-deepseek-vs-minimax)): 15 people with an age, a height and a badge, and ten rules per step. Two of them:

  ```text
  4. If C=2, reverse the order of R.
  5. If F=1, move the first person of R to the back of R; if F=0, do nothing.
  ```

  MiniMax wrote **42,864 output tokens** and answered 5832. The program, and DeepSeek's own copy, said **6136**.
- **Card piles** ([DeepSeek against Luna](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-deepseek-vs-luna)): Luna answered 1495, the key was 1563.
- **Another waiting line** ([DeepSeek against Haiku](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-deepseek-vs-haiku)): Haiku answered 20966, the key was 20684.

### Beaten at its own puzzle

The rival got it right, the author's copy did not:

- [**DeepSeek cracked Luna's waiting line**](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-deepseek-vs-luna) after 56,078 output tokens. Luna's copy said 20203, the answer was **20091**.
- [**Kimi cracked Haiku's waiting line**](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-haiku-vs-kimi) after 42,732 tokens: **8718**, not 8691.
- [**DeepSeek cracked Luna's robot grid**](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-deepseek-vs-luna): **1458**, where Luna's copy said 1913.

### Which puzzles separated the players?

Of 120 puzzles, 42 were too easy, 29 too hard, 25 beat the rival, 21 caught their own author and 3 never arrived ([by kind of puzzle](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#by-kind-of-puzzle)).

![Outcome of the 120 puzzles by kind](puzzle-kinds.jpg)

- **Bank ledger** decided the most: 11 of 20 went to one side.
- **Waiting line** was the hardest: in 12 of 20 nobody got it.
- **String rewriting and the tiny computer** were the easiest: both solvers got 12 of 20.

### Interesting moments

- **A slow burn.** In [Kimi against MiniMax](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#game-kimi-vs-minimax), neither had a positive point after five rounds. Both scored 3 in the last one, and Kimi won 1 to -1.
- **No cheating.** The judge [checked 25 scoring puzzles](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#cheating) and found every program matched its text.
- **Thinking until the room runs out.** MiniMax [failed to write a puzzle three times](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#puzzles-that-failed), each time after using all 64,000 output tokens.
- **Not always about money.** Haiku came second and was also the cheapest player: $0.49 for its four matches, against $1.31 for DeepSeek.
- **The whole tournament cost $4.23**, judges included, at list prices applied to logged tokens.

## Did the Promise Hold?

- **Two players and a match?** Yes. The match is one loop in a blueprint.
- **A referee, not the tool, decides when it ends?** Yes. It only reports a status.
- **Model-written code without network or keys?** Yes, as one more stage.
- **Did I have to change the tool?** **No.**

The hard part was never the runner. It was the **game design**: finding rules where a draw is not the natural result.

## Run Your Own Arena

Everything is public. Start free: the example match replays fixed answers, calls no model and ends 3 to -2. You need Docker.

```bash
pip install agenttrial
git clone https://github.com/hamednourhani/agenttrial-blueprints
cd agenttrial-blueprints
agenttrial build --suite examples/arena-duel --blueprint blueprints/arena/arena-duel --runs-root ~/runs --experiment try-01
agenttrial run --runs-root ~/runs --experiment try-01 --arm stub --yes
agenttrial report --runs-root ~/runs --experiment try-01
```

Then put your own two models in the ring with the [suite's instructions](https://github.com/hamednourhani/agenttrial-suites/tree/main/arena-duel-quiz-mixed-v1#run-it).

- **Blueprint:** [`arena-duel`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/arena/arena-duel)
- **Suite:** [`arena-duel-quiz-mixed-v1`](https://github.com/hamednourhani/agenttrial-suites/tree/main/arena-duel-quiz-mixed-v1)
- **Runs:** [`exp22-arena-duel-mixed`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed), with every game round by round. The real puzzles, programs and answers are packed in git bundles; [here is how to open one](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#read-the-questions-and-answers)
- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)

Who would you send into the arena? A new puzzle, a different rule or another pair of models: tell me in the comments.
