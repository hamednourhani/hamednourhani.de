---
title: "Rebuilding the Testbed, again: a small runner, any workflow"
date: 2026-12-30T09:00:00+01:00
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing", "agenttrial"]
---

## Where We Left Off

In [Rebuilding the testbed](/daily/2026/12/25-from-decay-harness-to-agenttrial/), I split my experiment into a runner, suites and results, and built the runner as a small core around five contracts: agent, workspace, smoke check, gate and metrics.

That made each part swappable. It did not make the **shape** swappable. The pipeline itself was still in the code: the agent runs, the smoke check follows, the gate decides, the metrics are collected. What if I want a reviewer before the gate? Two loops instead of one? An experiment with no coding agent in it at all? Each of those meant changing the tool.

So for [agenttrial](https://github.com/hamednourhani/agenttrial) 1.0 I changed the question. Instead of asking which parts should be pluggable, I asked: **how little can the runner know and still run a fair experiment?**

The rule I held on to: keep options open by design, and make things easy through ready-made setups and docs, never through more options in the core.

## The Experiment Became Data

In 1.0 the runner has no pipeline of its own. It reads a **flow**: a list of **stages**, with loops around them. A stage is a black box. It can be a coding agent, a script, a Java test run or a model asked for an opinion. It can be written in any language.

The old fixed steps did not disappear. The agent, the smoke check, the gate and the metrics are now stages that somebody else can copy, change or throw away.

![Before, a fixed pipeline inside the tool. Now, a flow file that lists stages and loops, each stage a separate program](fixed-pipeline-to-flow.jpg)

## A Generic Runner That Is Blind

Blind does not mean passive. The runner does all the work around an experiment: it decides which stage runs next, moves forward when a stage passes and back to the start of the loop when it does not, counts tries, keeps the state of the run so it can stop and resume, finishes it, and collects whatever numbers the stages report.

What it never does is look inside. Every stage gets the same simple interface: here are your folders and your task, do your work, tell me whether you passed. Behind that interface the stage can be anything.

![The runner calls a stage through one interface and gets back pass or fail; what happens inside the stage is unknown to it](runner-and-stage.jpg)

One example shows how far this goes: rename every stage, and nothing the runner does changes. Automated tests [hold that line](https://github.com/hamednourhani/agenttrial/blob/main/docs/adr/0023-the-runner-is-blind-to-stages.md). Every small thing the core learns ("this one is the gate", "this one costs money") would turn into an assumption the next experiment has to work around.

## Blueprints: the Specification of an Experiment

A runner that knows nothing needs to be told everything, and writing that from scratch for every experiment would be worse than the old fixed pipeline. This is what the **blueprint** is for, and it is the main new idea in the architecture.

A blueprint is the specification of one kind of experiment, written against the runner's generic interface. It says:

- **which stages exist** and what each one runs
- **in which order**, with which loops and inner loops
- **what each stage may read and write**, and where
- **which runtime** each stage runs in

Take "develop a program task by task and gate it". The [ready blueprints](https://github.com/hamednourhani/agenttrial-blueprints/tree/main/blueprints/longitudinal/go-dev-one-gate) for it, in Python, Go, Java and TypeScript, all share one flow with a loop inside a loop:

![For each task, the agent and the smoke check repeat in an inner loop, then the gate runs, in an outer loop; metrics run once](nested-loop.jpg)

A build failure goes back to the agent quickly and does not use up one of the task's tries. A gate failure sends feedback back and starts the next try.

### Boundaries That Are Enforced

A stage does not choose its own access. The blueprint's flow grants it, folder by folder, and that decides who can see and change what. The agent writes code and reads feedback, but the hidden checks are simply not on its list.

![A table of what the agent, smoke check, gate and metrics stages may read and write](who-sees-what.jpg)

Containers turn that list into a real boundary. Only the listed folders are mounted, and the network is off unless a stage asks for it. They also give each stage its own runtime, defined in the blueprint: the Java build gets a Java image, and the agent gets its own. You see the access plan and confirm it before anything starts.

## Four Repositories, One Question Each

The split between runner and specification shows up in the repositories:

- **[agenttrial](https://github.com/hamednourhani/agenttrial)** is the tool. *How is a flow run and recorded?*
- **[agenttrial-blueprints](https://github.com/hamednourhani/agenttrial-blueprints)** holds the specifications. *Which stages run, in what order, and with what access?*
- **[agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)** holds the content: tasks, a public brief and hidden checks. *What has to be solved?*
- **[agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)** is the public record. *What happened?*

![Suites name a blueprint, the tool runs the pair and writes the record into the runs repository](four-repositories.jpg)

A suite names one blueprint. The blueprint says which folders it needs and the suite supplies them. A suite author writes tasks and checks, and never a flow.

Before anything runs, you **build** the experiment, once. The tool checks that the suite and the blueprint fit, takes a snapshot of both into the experiment's own folder, and builds the container images of the stages. From then on, every arm runs against that frozen experiment, never against the live repositories.

## Set Up Once, Run Many Times

This is where the blueprint pays off. It is written and proven once, and then reused. The Python blueprint already serves three different suites. What you want to compare goes into an **arm**, a folder saying what differs: a model, a guide, a setting. Every arm can run more than once.

![One blueprint serves several suites, each experiment has several arms, and each arm has several runs](set-up-once.jpg)

Repeating only means something if nothing moved in between. That is why the experiment is frozen at build time, and each arm is frozen too when it first runs. Improving a suite or a blueprint later does not touch an experiment that already exists.

The published runs carry that frozen copy with them. [This Java experiment](https://github.com/hamednourhani/agenttrial-runs/tree/main/experiments/exp07-b2b-compact-java/snapshot), for example, holds the exact tasks, checks, flow, stages and Dockerfiles it ran with.

Each blueprint also has a free `stub` arm in its example suite. It replays fixed answers, so you can prove that your machine and images work before paying for a model call.

## What This Opens Up

In [the v0.2 post](/daily/2026/12/25-from-decay-harness-to-agenttrial/), other coding agents and other languages were on the "planned" list, each waiting for an adapter inside the tool. Now they are outside it.

![The blind runner in the middle; solid boxes ship today, dashed boxes are stages and environments you can add](plug-in-points.jpg)

Say you want an **LLM as a judge**. You describe it as one more stage and add it to the flow. Placed after the loops, it records its opinion while the hidden checks stay the only gate, and an arm can switch it off, so you can run the same experiment with and without it.

The same applies to **another agentic client**: the agent stage is just a program, so it can be one that drives your CLI agent. Another language or another kind of check is another program. A remote machine would be a new kind of environment.

To be clear: these are things you can add, not things you can download. No judge stage and no third-party agent stage ships yet, and the ready blueprints cover those four languages only. You still have to write the program and prove it works.

## Current Boundaries

- Only the container environment isolates a stage. A stage on the host can reach anything you can, and the plan warns you.
- Container images are not pinned by digest, so a rebuild much later can differ.
- Hiding secrets and local paths in the records is best effort, not a guarantee.

## Inspect It Yourself

- **Quick start (free, about 5 minutes):** [docs/start/quickstart.md](https://github.com/hamednourhani/agenttrial/blob/main/docs/start/quickstart.md)
- **Architecture:** [docs/architecture.md](https://github.com/hamednourhani/agenttrial/blob/main/docs/architecture.md)
- **Package (PyPI):** [pypi.org/project/agenttrial](https://pypi.org/project/agenttrial/)
- **Tool:** [agenttrial](https://github.com/hamednourhani/agenttrial)
- **Blueprints:** [agenttrial-blueprints](https://github.com/hamednourhani/agenttrial-blueprints)
- **Suites:** [agenttrial-suites](https://github.com/hamednourhani/agenttrial-suites)
- **Published runs:** [agenttrial-runs](https://github.com/hamednourhani/agenttrial-runs)

If there is a stage you wish you could put into your own workflow and measure, I'd love to hear about it.
