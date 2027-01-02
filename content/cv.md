---
title: "CV"
ShowReadingTime: false
ShowPostNavLinks: false
ShowBreadCrumbs: false
ShowToc: false
comments: false
---

<p><small>Based in Germany · <a href="/cv.pdf" download>Download PDF</a></small></p>

Staff Software Engineer with 10+ years of experience building and operating high-throughput distributed systems at global scale (1M+ daily deliveries across 70+ countries). I specialize in fault-isolation architecture and real-time state consistency for Tier-1 services - owning critical initiatives end-to-end from design to safe rollouts and 24/7 operations. I focus heavily on reliability and how services hold up under stress and fault conditions, using pre-release testing, post-release analysis, and post-mortems to learn from real-world behavior and build systems that roll out safely, fail gracefully, and stay resilient under load.

---

## Experience

### Staff & Senior Software Engineer · Delivery Hero
*Dec 2022 - Present*

- **Fault-isolation architecture:** led design and implementation across the optimization domain (dispatch, routing, algorithm services), reducing failure blast radius and improving resilience for high-traffic services.
- **Technical leadership & governance:** partnered with engineering leadership to guide technical direction, evaluate architectural risks, and address systemic technical debt. Drove cross-domain architecture discussions, authored RFCs, and mentored engineers while spearheading developer tooling and AI adoption.
- **Dispatch service overhaul:** core contributor to the dispatch service rewrite (Kotlin, Quarkus) using optimistic locking with Redis transactions, timeout-based recovery, and horizontal scalability via fleet isolation.
- **State synchronization:** designed idempotent event processing for delivery and courier state, handling out-of-order events with versioning and route adjustment.
- **Conflict resolution:** implemented a 12-step validation pipeline reconciling algorithm-optimized routes with real-time changes (cancellations, offline couriers, locked deliveries).
- **On-call & reliability:** maintained 24/7 availability for Tier-1 services under high traffic (3M+ daily orders), leading incident postmortems, JVM performance diagnostics, and resilience improvements.
- **Observability, load & stress testing:** established comprehensive monitoring (Prometheus, Grafana) and conducted load and stress testing to improve operational dashboards and ensure stability during peak traffic.
- **Container capacity profiling:** supported domain teams with observability visibility and container capacity profiling.

### Senior Software Engineer · SoundCloud
*Aug - Dec 2022*

- Engineered and maintained B2B music ingest and distribution infrastructure for platform media offloading, preparing systems for music vendors to offload productions and albums.
- Managed a data pipeline (Apache Spark, PostgreSQL) processing delivered music for user-facing services.

### Software Engineer II · Delivery Hero
*Mar 2020 - Dec 2022*

- Maintained Tier-1 services (Scala, Akka) supporting high-traffic logistics flows, ensuring 24/7 uptime and participating in on-call rotations.
- Refactored legacy monolithic components into scalable microservices, improving throughput, test coverage, scalability, reliability, and observability.

### Full Stack Engineer · Snapptrip
*Jul 2018 - Feb 2020*

- Led backend microservice development (Scala, Akka) for flight ticketing services, scaling from small orders to thousands per day.
- Implemented back-office systems and automated cancellations/refunds.
- Advocated for clean architecture, CQRS, event sourcing, and TDD methodologies.

### Earlier Roles

- **Remote Scala Developer · Trail Blaze** *(May 2018 - Jan 2019)*
- **Full-stack Developer · Sanjagh** *(Nov 2016 - May 2018)*

---

## Selected Work & Talks

- **Engineering talk (2025):** delivered a 60-minute technical deep-dive on state synchronization, Redis transactions, conflict resolution, and business-continuity patterns.
- **Fault-isolation architecture RFC:** co-authored and implemented an RFC achieving fleet-level isolation for business-critical services.
- **Shadow testing & migration framework:** built validators and a shadow-mode testing framework for a Tier-1 service global migration, enabling safe traffic switching and zero-downtime rollout.

---

## Open Source

- **[agenttrial](https://agenttrial.hamednourhani.de/)** (creator, 2026): an [experiment runner](https://github.com/hamednourhani/agenttrial) for AI workflows that shows whether a change actually helped: freeze the task, change one thing (context, model, language or player) and compare what really happened.
- **[Percuss](https://percuss.hamednourhani.de/)** (creator, 2026): a [service behavior explorer](https://github.com/hamednourhani/percuss) that pushes a running service from the outside and reports what breaks, with steps to replay it.

---

## Tech Stack

- **Languages:** Kotlin, Scala, Java, Python
- **Architecture:** Fault-Isolation Architecture, CQRS, Event Sourcing, Idempotent Event Processing, Real-Time State Sync, Conflict Resolution
- **Cloud / Infra:** AWS (ElastiCache, RDS, SQS/SNS, S3, Route53), Kubernetes, Terraform, Helm, Docker, Spinnaker
- **Data:** Redis, PostgreSQL, DynamoDB, MongoDB
- **Reliability:** Prometheus, Grafana, JVM Profiling (JFR), Distributed Tracing, Load & Stress Testing, 24/7 On-Call Operations
- **Practices:** Architecture RFC Authorship, Deployment Safety, Technical Mentorship, Developer AI Enablement, TDD, Clean Architecture, Shadow Testing

---

## Education

- **Bachelor of Industrial Engineering** - Tehran, Iran · 2002-2006

---

## Community & Contributions

- **Technical writing:** authored blog posts on distributed systems and architecture.
- **Knowledge sharing:** regular system-design and technical deep-dive presentations, including internal conference talks.
- **Mentorship:** onboarded and mentored junior and mid-level engineers on distributed systems, clean architecture, and operational excellence.

---

## Connect

- [Email](mailto:itstarir@gmail.com)
- [LinkedIn](https://www.linkedin.com/in/hamed-nourhani-a5011956/)
- [GitHub](https://github.com/hamednourhani)
- [Daily Notes](/daily/)
