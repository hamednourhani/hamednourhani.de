---
title: "Welcome to the Arena: can agenttrial host a game?"
date: 2027-01-01T08:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing"]
---

> **This is not a benchmark and not a ranking of models.** It is a game I built to challenge the design of [`agenttrial`](https://github.com/hamednourhani/agenttrial), and to have fun. Each pair of models played **one** match of six puzzles. Read the scores as the story of those ten matches, nothing more.

I asked five small models to invent puzzles that would trap each other. The trap caught its own author almost as often: 25 puzzles beat the rival, and 21 times the rival solved a puzzle that its author's own copy could not.

## One More Challenge for the Promise

In [Beyond build-and-gate: a judge stage and a question bench](/daily/2026/12/31-beyond-build-and-gate/), I tested the promise behind `agenttrial`: the tool is only a runner. It runs the stages a **blueprint** lists, keeps every record, and writes one report. A judge and a question bench both fit without touching the tool.

Those were still polite shapes. So I asked for something stranger: **two players** instead of one, a loop that goes on until the match is over, code written by a model that has to be run safely, a referee, and a judge. In short, a game.

## Welcome to the Arena

Two models step in. In every round **both write a puzzle**, and each tries to solve the other's. The catch is that a puzzle also has to be solvable by its own author.

### Step 1: one round

The author writes two things: the puzzle text, and a Python program that computes the answer. The program is the truth. Then two solvers get **only the text**, with no way to run code: the rival, and a **fresh copy of the author** that never saw the program.

![One round: author, program, rival, fresh copy, referee, points](one-round.jpg)

The fresh copy is the key idea. Without it, the best strategy would be a puzzle nobody can solve.

### Step 2: the score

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

The solver sees none of this, only the puzzle. The full prompts are on the [run page](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed#the-prompts).

### Step 4: six rounds, six puzzles

![Six puzzles: string rewriting, tiny computer, robot grid, card piles, waiting line, bank ledger](six-puzzles.jpg)

A tiny made-up example of the waiting line, cut to 3 steps:

> The line, front first, is Ann (30), Bo (20), Cy (40). Each step the front person goes to the back; from step 3 they go to second place instead. Add up the ages at the front and the back after each step.

The answer is (20 + 30) + (40 + 20) + (30 + 20) = **160**. The real ones have 15 people, ten rules and 100 steps.

### Step 5: fair play

- **The blueprint says who sees what, and the runner enforces it.** Every stage runs in a container with only its listed folders. The solving stages never get the programs or the answers.
- **Model-written code runs in a sandbox**, in a stage with no network and no API key.
- **A judge audits the winners.** If a puzzle scored for its author, the judge checks that the program really does what the text says. A mismatch costs 2 points.

## My First Arena Was All Draws

The arena did not start this way. In my trial runs (not published), authors wrote multiple-choice questions and marked the right options themselves. I mostly got draws: 4-4, 5-5, 6-6, 15-15, because nearly every answer was right. Asking for several correct options helped only a little: still 18-18 and 24-24, and the right answers crowded into the first letters. In one game, option A was among the correct ones in 16 of 16 questions.

Three changes broke the deadlock: **the program became the answer key**, **a fresh copy of the author had to solve the puzzle too**, and **long step-by-step puzzles replaced quiz questions**, with a penalty for one that was too easy.

## The Results

Five small models, every pair once, ten matches, 120 puzzles:

| Player | Model |
| --- | --- |
| DeepSeek | `deepseek-flash` |
| Haiku | `claude-haiku-5.5` |
| Kimi | `kimi-k3.2-flash` |
| MiniMax | `minimax-m3.1-flash` |
| Luna | `gpt-6-luna` |

![League table of the ten matches](leaderboard.jpg)

![Head to head results of all ten matches](head-to-head.jpg)

No upsets in these games: every player beat all the players listed below it. Scores can go below zero, because a puzzle that is too easy costs a point.

### Match of the day: Haiku vs Kimi

| Round | Puzzle | What happened | Haiku | Kimi |
| ---: | --- | --- | ---: | ---: |
| 1 | string rewriting | Haiku's puzzle was too easy, Kimi's too hard | -1 | 0 |
| 2 | tiny computer | Both puzzles were too easy | -2 | -1 |
| 3 | robot grid | Each was beaten at its own puzzle | 1 | 2 |
| 4 | card piles | Haiku solved Kimi's puzzle, Kimi's copy did not | 3 | 2 |
| 5 | waiting line | Kimi solved Haiku's puzzle, Haiku's copy did not | 3 | 5 |
| 6 | bank ledger | Haiku won both puzzles | **9** | **5** |

The two score columns are running totals. Kimi led 5 to 3 going into the last round. Then Haiku solved Kimi's ledger, which Kimi's own copy got wrong, and set one that Kimi could not solve. Six points in one round.

### Who set traps, and who escaped them

| Player | Puzzles that beat a rival (of 24) | Rivals' puzzles solved |
| --- | ---: | ---: |
| DeepSeek | 10 | 21 of 24 |
| Haiku | 6 | 15 of 23 |
| Kimi | 3 | 12 of 22 |
| MiniMax | 4 | 7 of 24 |
| Luna | 2 | 8 of 24 |

### Best traps: the rival fell, the author's copy did not

| Author | Rival | Puzzle | Answer | Rival said | Rival's output tokens |
| --- | --- | --- | ---: | ---: | ---: |
| DeepSeek | MiniMax | waiting line | 6136 | 5832 | 42,864 |
| DeepSeek | Luna | card piles | 1563 | 1495 | 35,486 |
| DeepSeek | Haiku | waiting line | 20684 | 20966 | 29,772 |

The first trap was "The Self-Resetting Waiting Line": 15 people with an age, a height and a badge, and ten rules per step. Two of them:

```text
4. If C=2, reverse the order of R.
5. If F=1, move the first person of R to the back of R; if F=0, do nothing.
```

MiniMax used 42,864 output tokens and answered 5832. The program, and DeepSeek's own copy, said 6136.

### Best upsets: beaten at its own puzzle

| Solver | Author | Puzzle | Answer | Author's copy said | Solver's output tokens |
| --- | --- | --- | ---: | ---: | ---: |
| DeepSeek | Luna | waiting line | 20091 | 20203 | 56,078 |
| Kimi | Haiku | waiting line | 8718 | 8691 | 42,732 |
| DeepSeek | Luna | robot grid | 1458 | 1913 | 38,839 |

### Which puzzles separated the players?

![Outcome of the 120 puzzles by kind](puzzle-kinds.jpg)

- **Bank ledger** decided the most: 11 of 20 went to one side.
- **Waiting line** was the hardest: in 12 of 20 nobody got it.
- **String rewriting and the tiny computer** were the easiest: both solvers got 12 of 20.

### Interesting moments

- **A slow burn.** In Kimi against MiniMax, neither had a positive point after five rounds. Both scored 3 in the last one, and Kimi won 1 to -1.
- **No cheating.** The judge checked 25 scoring puzzles and found every program matched its text.
- **Thinking until the room runs out.** MiniMax failed to write a puzzle three times, each time after using all 64,000 output tokens.
- **Not always about money.** Haiku came second and was also the cheapest player: $0.49 for its four matches, against $1.31 for DeepSeek.
- **The whole tournament cost $4.23**, judges included, at list prices applied to logged tokens.

## Under the Hood: the Blueprint

The game is the fun part. This is what `agenttrial` actually ran. Three words first:

- A **blueprint** is the recipe of an experiment: which steps run, in which order, and what each step is allowed to see. `agenttrial` calls a step a **stage**.
- A **suite** is the content that goes into the recipe. Here: six kinds of puzzle and the points.
- An **arm** is one setup to run. Here: one match between two models.

The recipe for this game is [`arena-duel`](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/arena/arena-duel), and the puzzles and points come from the suite [`arena-duel-quiz-mixed-v1`](https://github.com/hamednourhani/agenttrial-suites/tree/main/arena-duel-quiz-mixed-v1). Two models play, I call them A and B, and a third model is the judge. A match has six rounds, one for each kind of puzzle.

![The arena blueprint: six stages inside a loop, then a judge audit and the final result](arena-stages.jpg)

**Every round runs six stages, in this order:**

1. `ask_first`: A writes a puzzle, plus a program that computes its answer.
2. `answer_second`: B solves it. A fresh copy of A, which never saw the program, solves it too.
3. `ask_second`: now B writes a puzzle and its program.
4. `answer_first`: A solves it, and so does a fresh copy of B.
5. `keys`: both programs run, to get the correct answers.
6. `referee`: compares the answers and gives the points.

In the next round, A and B swap who writes first.

**After the last round, two more stages run once:**

7. `audit`: the judge checks that the programs behind the scoring puzzles match their text.
8. `final`: adds up the points and names the winner.

Stages 1 to 4 and stage 7 call a model. Stages 5, 6 and 8 are plain programs, with no model and no network.

`agenttrial` does not know what any of these stages mean. It only runs them in the order of the blueprint. As long as the `referee` reports that the match is not over, it starts the six stages again.

## Did the Promise Hold?

| What I wanted to know | What happened |
| --- | --- |
| Can the runner host two players and a match? | **Yes.** The match is one loop in a blueprint. |
| Can a referee, not the tool, decide when it ends? | **Yes.** It only reports a status. |
| Can model-written code run without network or keys? | **Yes**, as one more stage. |
| Did I have to change the tool? | **No.** |

The hard part was never the runner. It was the **game design**: finding rules where a draw is not the natural result.

## What This Does - and Doesn't - Prove

- **One match per pair.** With six puzzles, one lucky slip can flip a result. Kimi beat MiniMax by 1 to -1.
- **A puzzle is only as hard as its author made it**, so two matches never ask the same questions.
- **Token and time limits shape the result.** Each call had 64,000 tokens and 5 minutes.
- **One rule text was off:** the authors were told a puzzle nobody solves costs a point, but it scored 0. Every match had the same text.
- **Prices changed during the tournament** for two models, so compare costs loosely.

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
- **Runs:** [`exp22-arena-duel-mixed`](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp22-arena-duel-mixed), with every game round by round
- **Runner:** [agenttrial](https://github.com/hamednourhani/agenttrial)

Who would you send into the arena? A new puzzle, a different rule or another pair of models: tell me in the comments.
