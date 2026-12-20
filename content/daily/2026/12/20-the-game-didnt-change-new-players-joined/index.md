---
title: "The game didn't change, new players joined"
date: 2026-12-20
draft: false
tags: ["ai-agents", "architecture", "reliability", "experiment"]
---

A lot of companies think adopting AI coding agents means they can move faster while needing fewer engineers to review, maintain, and look after the system - as long as they plug in automated workflows with LLM-as-judge and automated tests.

Yes, today a single person or a company really can build a full end-to-end product with recent frontier models, a good dev cycle, and solid guardrails. That part is real.

But no two AI-generated products end up the same, even if they behave the same on the surface. It depends heavily on the dev cycle, the guides and guardrails, the model itself (and how well it's trained on coding), and the engineering rules and architecture we give the LLM to follow. So two similar products can look identical in behavior while being completely different in how easy they are to extend, maintain, and change later - even for an agentic workflow.

### The Same Old Rules Apply

![Side-by-side comparison of a well-structured system with clear boundaries versus an entangled spaghetti system](system-structure-comparison.jpg)
*Same behavior on the surface - very different cost to extend and operate over time.*

Code grows like a tree and eventually turns into a graph. When a codebase grows fast without clear structure - modularity, cohesion, decoupling, abstraction layers - LLMs can still ship features that pass tests and hard constraints for a while. It looks fine on paper, at least until you start looking at other metrics like performance and failure rate.

By default, LLM agents follow the code that's already there and focus on the task in front of them. Without guardrails, they don't just maintain the existing mess - they can push the code further toward less extensible, less cohesive, and more tightly coupled designs, repeating those same patterns round after round. If your gates only check *functionality* without **fitness functions** checking structural quality (and tracking follow-ups into the next rounds), the drift compounds quietly.

As the codebase and context grow, the cost of development goes up even with agents:
* more tokens spent just to understand the mess,
* harder for models to trace how components connect,
* redundant or missing tests to actually gate changes,
* higher risk of subtle mismatches and sudden failures.

On messy, existing systems with tangled integrations and unclear boundaries, this gets even harder because a lot of real context lives only in engineers' heads and was never documented. Sure, depending on the model and context, agents might suggest refactoring. But doing big architectural changes alongside day-to-day features and fixes is risky and needs even more testing. Without a human domain expert in the loop, keeping those systems running safely isn't realistic - unless you surround them with heavy gates (automated tests, staging, canary rollouts) **and** actually fix the structure and boundaries inside the code.

### Safety Nets vs. Mechanics

Post-hoc gates like test coverage, staging, and canary definitely help catch issues, especially in latency-sensitive or high-traffic systems. But they are after-the-fact safety nets. They don't replace catching problems *by design* in the heart of the code - the simple idea of a type-safe language catching mistakes at compile time, or clean layers and boundaries preventing whole classes of failures from happening in the first place.

### Where the Real Cost Shows Up

At the end of the day, the question is simple: **when there is no domain expert in the loop, how confident are you pushing a change to production under real traffic - no matter the scale?**

The real cost isn't just writing the code. It shows up in two places:
* **the rising long-run cost of developing** inside a tangled, legacy codebase, and
* **the operational cost of failing in prod** - paying for compensations, rolling back, fixing, and repeating that loop.

### Next Step

Next, I want to design and run a small experiment to test these assumptions, collect actual metrics, and see how much difference structure, guides, and guardrails really make over time.

If you have already tested something like this, have a different take, or want to suggest what metrics to track, I'd love to hear from you - feel free to reach out and share your experience.
