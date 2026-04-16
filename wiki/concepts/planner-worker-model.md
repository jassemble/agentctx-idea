---
title: "Planner-Worker Model"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "multi-agent"
  - "scaling"
  - "orchestration"
---

# Planner-Worker Model

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

A hierarchical approach to scaling autonomous agents where different agent types have specialized roles: planner agents make high-level decisions and decompose work; worker agents implement specific tasks; judge agents assess completion.

## Current Understanding

Developed from experiments at Cursor running hundreds of agents concurrently on the same codebase. Early approaches using shared file locks failed — agents got stuck waiting or became overly risk-averse, only making tiny safe changes and avoiding hard parts.

The planner-worker hierarchy solved these issues:
- **Planner agents** act like project managers: read the entire codebase, decide what needs to be done, and spawn tasks (even recursively creating sub-tasks)
- **Worker agents** implement tasks without worrying about the broader picture
- **Judge agents** assess whether the goal is met at the end of each iteration

This approach enabled scaling to hundreds of agents working together on building a web browser, producing over a million lines of code across 1,000+ files in a week (Cursor experiment).

For most practical use cases today, scaling means letting one capable agent loop run longer (overnight or multiple days) rather than spinning up swarms that are hard to manage.

## Contradictions & Debates

- Free-for-all agent systems (no hierarchy) tend toward risk-averse behavior — no single agent feels responsible for hard tasks, leading to tiny safe changes that don't move the needle.
- File-lock coordination between parallel agents proved fragile in Cursor's early experiments. The planner-worker model solves this by removing the need for agents to coordinate with each other directly.
- It's unclear how well the planner-worker model scales beyond the hundreds-of-agents experiment. At very large scale, the planner itself may become a bottleneck.

## Related Concepts

- [[continuous-coding-loop]] — the loop each tier participates in
- [[qa-validation-loops]] — judge agents are essentially QA
- [[cursor]] — ran experiments with hundreds of agents in planner-worker-judge hierarchy

## Sources

- [[self-improving-coding-agents]] — described via Cursor's engineering blog (Wilson Lin)