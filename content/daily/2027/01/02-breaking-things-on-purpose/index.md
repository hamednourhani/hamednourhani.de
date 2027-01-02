---
title: "Percuss alpha: breaking things on purpose, from the outside"
date: 2027-01-02T11:00:00+01:00
draft: false
tags: ["testing", "reliability", "ai-agents", "architecture", "percuss"]
---

> [Percuss](https://github.com/hamednourhani/percuss) is an early alpha, and this is my first daily note about building it: why I started, what it does today and where I want to take it. If you try it, use a throwaway service on your own machine.

A service can work with its neighbors for years and still have an input, a sequence of calls or a level of load that takes it down. Nobody has tried it yet. I like to go looking for it on purpose.

## Why I Break Things on Purpose

I have long been interested in understanding a service by its behaviour. Start at the surface, the API it offers. Send it requests, change their size, order and rate, watch how it answers, and push until the inside starts to show on the outside: where it slows down, where the bottleneck is, where it falls over.

This was my focus and part of my work at Delivery Hero, on services where reliability mattered every day. For a while I have been thinking about a tool for this kind of work, with AI to facilitate it: to suggest where to look and how to dig deeper, while plain code decides what is really broken.

So I am building one, to learn by building it and to understand how it works, not only to steer an AI that writes it.

## What Percuss Does Today

You give it three things: the API schema (OpenAPI), a short file that says what counts as broken, and a command that resets the service. It needs no source code.

![Percuss gets a schema, limits and a reset command, sends valid requests to a closed box and reports findings](outside-the-box.jpg)

- **Rules** read the schema and look for likely weak spots. An AI model can propose more tests, but it is optional.
- **Plain code** sends the requests, judges the answers and sends a suspect again to confirm it.
- Every confirmed finding comes with a **file that replays it**.

Today it speaks HTTP only, against a service on your own machine.

## Keeping It Blind

A testing tool that has seen the answers is easy to fool yourself with. So I kept the test target outside, in its own repository: [percuss-targets](https://github.com/hamednourhani/percuss-targets), a small parcel service with 13 faults planted in it. While developing the tool, its code and its faults stayed out of reach.

The only way back was a narrow feedback loop: after a run, an evaluator who knew the answers passed back how many faults were found and, at most, the general kind of thing that was missing. Each miss had to be solved as something the tool should be able to do on any service, not as a shortcut for this one.

![The blind feedback loop: the tool never reads the target, and only counts and general hints come back; from 7 to 13 faults](blind-loop.jpg)

The first blind run found **7 of 13** with no false alarms. After five rounds of that loop, a run with AI found all 13 (18 findings, 5 of them duplicates, none false). The story of those runs is on the [13 Faults](https://percuss.hamednourhani.de/13-faults/) page.

## What This Does - and Doesn't - Prove

- It shows that testing only from the outside can reach faults such as a deadlock, a slow leak or an error that needs three calls in the right order.
- **13 of 13 is not a blind score.** The tool was tuned on that target. The blind number is 7.
- It is one target. It says nothing yet about how Percuss does on your service.
- It finds *what* breaks, not *why*. It reads no logs or metrics, and has no authentication support yet.

## Where I Want to Take It

The goal is a tool that helps me understand how a service behaves, not only whether it passes. Next I want it to speak more than HTTP (gRPC, GraphQL, message queues), to connect what it finds with the system's metrics, logs and traces, and to turn that into insight about what to improve. I also want to try it on services that have no clear contract.

These are plans, not features.

## Have a Look

- **Source:** [percuss](https://github.com/hamednourhani/percuss)
- **Package:** [percuss on PyPI](https://pypi.org/project/percuss/)
- **Target service:** [percuss-targets](https://github.com/hamednourhani/percuss-targets) (spoilers inside)
- **Homepage:** [percuss.hamednourhani.de](https://percuss.hamednourhani.de)

How do you find the limits of your services today? Tell me in the comments.
