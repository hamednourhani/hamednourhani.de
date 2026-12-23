---
title: "Building the testbed for codebase decay"
date: 2026-12-23
draft: false
tags: ["ai-agents", "architecture", "experiment", "testing"]
---

## Moving From Theory to a Real Test

In [The game didn't change, new players joined](/daily/2026/12/20-the-game-didnt-change-new-players-joined/), I argued that the fundamentals of software engineering haven't gone away just because an AI is writing the code. Fast code generation is great, but messy boundaries, spaghetti logic, and codebase drift still catch up with you eventually.

If you work on a complex system, you already know how growing clutter slows things down. I'm not here to argue that - I just want to back it up with real numbers. That means tracking whether a messier codebase actually leads to more failed tests, higher token spend, and slower runs for AI coding agents. To see that clearly, I needed a controlled, repeatable experiment backed by solid metrics.

## The Problem Space

To properly exercise the test scenarios and assertions, I needed a domain that naturally supports complexity as the system grows - one with real state transitions, cross-component interactions, and invariants that have to hold over time. A trivial app wouldn't reproduce the friction I wanted to measure. At the same time, the scope had to be tight enough to slice cleanly so I could run the experiment repeatedly without blowing up execution time or token costs.

I picked a B2B retail inventory and fulfillment slice because it naturally creates the kind of pressure this experiment needs - without turning into a full ERP.

- **Shared, stateful entities:** Inventory isn't just a single number. Stock moves through allocations, reservations, transfers, holds, and adjustments, so later tasks have to respect rules introduced by earlier ones.
- **Cross-boundary invariants:** Operations tie together catalogs, warehouses, orders, and shipments. A shortcut in one module tends to show up as a contradiction somewhere else.
- **Room for layer-by-layer growth:** Basic CRUD is too shallow to expose structural drift. A retail slice can start with core models and state rules, then absorb queries, multi-step transactions, cancellations, and reconciliation.
- **Bounded cost per run:** Full enterprise systems sprawl endlessly. Slicing a focused set of flows keeps each run fast and repeatable enough to compare paths without burning the budget on scaffolding.

```mermaid
classDiagram
    class CatalogSKU {
        +skuId
        +productRules
    }
    class Warehouse {
        +warehouseId
        +location
    }
    class InventoryStock {
        +available
        +allocated
        +reserved
        +inTransit
        +quarantined
    }
    class Order {
        +orderId
        +status
    }
    class Allocation {
        +allocationId
        +quantity
        +status
    }
    class Shipment {
        +shipmentId
        +status
    }
    class Reconciliation {
        +auditId
        +discrepancies
    }

    CatalogSKU "1" --> "*" InventoryStock : defines
    Warehouse "1" --> "*" InventoryStock : holds
    Order "1" --> "*" Allocation : requests
    InventoryStock "1" --> "*" Allocation : backs
    Allocation "1" --> "0..1" Shipment : fulfills
    Reconciliation ..> InventoryStock : audits
    Reconciliation ..> Shipment : audits
```

The core components in this slice cover:

- **Catalog / SKU:** Defines the products and their rules so inventory and orders share a single reference.
- **Warehouse:** Tracks where stock is physically held across locations.
- **InventoryStock:** Holds the mutable stock state - available, allocated, reserved, in-transit, and quarantined - so quantities stay consistent through every transition.
- **Order:** Represents incoming demand and drives stock requests down the line.
- **Allocation:** Links orders to specific warehouse stock, enforcing availability and reservation rules.
- **Shipment:** Records fulfillment and movement once allocated stock leaves the warehouse.
- **Reconciliation:** Audits inventory and shipment records to catch drift, mismatches, or leftover holds.

From there, I pick specific scenarios and shared flows as needed to bring out the real complexity of the system. That keeps the first smoke test small and focused. Once it works, I freeze that setup so future rounds can test different ideas and improvements against the same baseline.

## The Harness

I skipped heavy automation platforms and multi-agent frameworks. Instead, I built [agent-decay-harness](https://github.com/hamednourhani/agent-decay-harness) as a lightweight CLI runner using standard LangChain components and plain shell tools. It feeds one task at a time into an existing coding agent inside a locked-down environment.

### The Execution Loop

Each task runs through six stages:

| Stage | What Happens | Why It's Set Up This Way |
| :--- | :--- | :--- |
| **1. Fresh worktree** | Checkout from baseline tag | Clean slate; no leftovers from earlier runs. |
| **2. Single task** | Inject one requirement | Agent sees only existing code and the current task - no roadmap. |
| **3. Unattended run** | Agent edits and runs commands | No chat hints or babysitting that skew time, tokens, or MTTR. |
| **4. Deterministic gate** | Compile + black-box acceptance tests | No AI code review or LLM-as-a-judge. Checks real requirements. |
| **5. Retry on failure** | Feed test errors back to agent | Tracks the real friction of fixing mistakes as code gets messy. |
| **6. Snapshot & log** | Append to `run-log.jsonl` | Locks in immutable metrics for that stage. |

```mermaid
flowchart LR
    S1["1. Fresh Worktree"] --> S2["2. Single Task Injection"]
    S2 --> S3["3. Unattended Agent Run"]
    S3 --> S4["4. Deterministic Compile & Black-Box Gate"]
    S4 -->|"Fail: feed test errors back"| S3
    S4 -->|"Pass"| S6["6. Append Snapshot to run-log.jsonl"]
```

Once a stage finishes, its metrics - wall-clock time, retry count, token spend, test output, and filesystem snapshot - are written to an append-only log (`run-log.jsonl`). Later steps or harness updates never overwrite earlier records, giving me an immutable audit trail and a clean baseline for future comparisons. Run snapshots and logs are stored in [agent-decay-runs](https://github.com/hamednourhani/agent-decay-runs), keeping the execution history reproducible and easy to diff across runs.

### Layer-by-Layer Task Progression

Tasks are split into layered increments - starting with core domain primitives and state machines, moving to in-memory storage and queries, then multi-party transactions, and finally edge cases like cancellations and reconciliation. You can browse the task definitions for `exp01-b2b-py` in [the tasks directory](https://github.com/hamednourhani/agent-decay-harness/tree/main/experiments/exp01-b2b-py/tasks). They are injected one at a time with zero roadmap visibility, so every new layer adds coupling and forces the agent to live with the structure it already wrote.

### Isolation and Sandboxing

Using branches inside a single workspace isn't enough - coding agents routinely grep parent directories and follow sibling imports. To keep runs strictly isolated, every run spins up a fresh git worktree from a locked baseline commit:

- The agent process is locked to that working directory (`cwd`).
- File and shell wrappers block `..` path traversal and symlink escapes, aborting the run immediately if the agent tries to break out.
- Planning notes, future task prompts, and grading tests live completely outside the agent's filesystem.

```mermaid
flowchart LR
    subgraph Control["External Control Workspace (Hidden from Agent)"]
        Specs["Specs & Planning Notes"]
        Queue["Task Queue"]
        Tests["Black-Box Grading Tests"]
    end

    subgraph Sandbox["Isolated Git Worktree (Strict cwd Binding)"]
        Agent["Coding Agent"]
        Guards["File & Shell Wrappers (No .. / Symlink Escapes)"]
        Repo["Locked Baseline Snapshot"]
        Agent --> Guards --> Repo
    end

    Queue -->|"Inject 1 task at a time"| Agent
    Repo -->|"Evaluated outside sandbox"| Tests
```

### Black-Box Confidence at the Edge

As AI-generated increments pile up, a codebase quickly outgrows what any single engineer can hold in their head. Rather than reading every line, teams push confidence outward to the edges - relying on deterministic acceptance tests, end-to-end suites, rollout guardrails, or LLM-as-a-judge checks. From the outside, that feels safe: if the gate stays green, the feature ships. The catch is that two codebases can look identical at the gate while diverging sharply underneath.

In this harness, I lean directly into that blind spot. Each task is graded solely by external black-box acceptance tests - ignoring agent-written unit tests and skipping mid-run architectural feedback. By keeping pass/fail strictly at the boundary, I let internal structure evolve or decay undisturbed, then track where that hidden divergence surfaces in token cost, retries, churn, and recovery effort (MTTR).

```mermaid
flowchart TB
    subgraph Clean["Path A: Clean Modular Structure"]
        C1["Clear Module Boundaries"]
        C2["Flat Token & Retry Cost"]
        C1 --- C2
    end

    subgraph Tangled["Path B: Internal Structural Decay"]
        T1["Tangled Cross-Module Dependencies"]
        T2["Rising Churn, Retries & MTTR"]
        T1 --- T2
    end

    Gate["External Black-Box Acceptance Gate (Identical Pass/Fail Surface)"]

    Clean -->|"PASS"| Gate
    Tangled -->|"PASS"| Gate
```

### What I'm Measuring

When two systems pass the same edge checks, binary pass/fail stops telling you what's actually diverging - you have to measure the areas where equal-on-the-surface systems separate underneath. Building on that gap, I collect four sets of metrics across every task:

- **Direct cost:** Input, output, and reasoning tokens, wall-clock time, and retry count per task.
- **Functional integrity:** Pass/fail results against the external black-box acceptance tests and domain invariants.
- **Structural decay:** File churn in older modules, coupling, module sprawl, and complexity spikes.
- **Recovery effort (MTTR):** The time, steps, and tokens required to fix regressions when a previously passing test breaks.

## Simplifications & Trade-Offs

To isolate architectural decay cleanly and keep runs repeatable, I intentionally simplified several real-world factors:

### A Controlled Experiment, Not Every Real Team

Real engineering teams sit across a wide spectrum - from detailed upfront specs and clear roadmaps to fast-moving sprints with little visibility into next month. This setup doesn't try to mirror every workflow. It isolates one specific condition: what happens when an agent builds software feature-by-feature without knowing what comes next? Hiding the roadmap prevents pre-designed abstractions and exposes the real cost of refactoring as requirements evolve.

### Single-Process, In-Memory Only

The target application runs inside a single Python process with in-memory state - no databases, no networking, no async queues, and no distributed services. That deliberately leaves out real-world production failure modes like network latency, connection timeouts, deadlocks, and eventual consistency. Distributed infrastructure adds flakiness, slows down iteration, and burns budget on environment setup. Keeping v1 in-memory makes runs fast, cheap, and deterministic so I can isolate code comprehension and structural decay first; multi-process and distributed stress tests can come later.

## What's Next

Next, I'll run the first end-to-end smoke test to verify the harness, freeze the task list and scenarios as a fixed baseline, and run the comparative Python experiment (`exp01-b2b-py`). The actual tasks, run data, and divergence results will follow in the next post.
