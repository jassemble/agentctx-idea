---
title: "Compound Product"
type: institution
created: 2026-04-15
updated: 2026-04-15
tags:
  - "open-source"
  - "autonomous-agents"
  - "agent-loops"
---

# Compound Product

**Type**: institution / open-source project
**First mentioned in**: [[self-improving-coding-agents]]

## Overview

Compound Product is an open-source system (GitHub: snarktank/compound-product) for self-improving AI coding agents. Its core philosophy: *"Each improvement should make future improvements easier."* It implements a multi-phase agent pipeline that goes beyond a single execution loop.

## Architecture

The system chains three types of loops:
1. **Analysis loop** — An AI reads daily reports and identifies what to build next (prioritization)
2. **Planning loop** — Generates a PRD (Product Requirements Document) and breaks it into a structured task list
3. **Execution loop** — The coding agent implements the tasks one by one

This "compound pipeline" means the agent not only codes features but also decides what the highest-priority feature *is*. One agent's output (task list, branch name) becomes another agent's input.

## Key Components

- **/prd skill** — Creates a full PRD with self-clarification (agent asks itself 3-5 questions and answers them from context, no user intervention needed)
- **/tasks skill** — Explodes PRD into 8-15 granular tasks with boolean machine-verifiable acceptance criteria. Enforces: no vague words, investigation separated from implementation, one concern per task
- **auto-compound.sh** — Full pipeline orchestration (report → analysis → branch → PRD → tasks → loop → PR)
- **loop.sh** — Execution loop with configurable max iterations
- **AGENTS.md auto-update** — Agents document discovered patterns for future iterations
- **Memory between iterations** — Four channels: git history, progress.txt, prd.json, AGENTS.md
- **macOS launchd** — Supports scheduling via `com.compound.plist` for nightly autonomous runs
- **agent-browser integration** — Browser-based UI verification for frontend tasks

## Safety Design

- Uses `--dangerously-skip-permissions` / `--dangerously-allow-all` for autonomous operation
- PRs, not direct merges — human oversight preserved at the merge gate
- Dry run mode available for analysis phase testing
- Configurable max iteration limits to prevent runaway execution

## Related Concepts

- [[continuous-coding-loop]] — the execution loop
- [[compound-pipeline]] — the three-phase architecture implementation
- [[compound-learning]] — named after this project's philosophy
- [[task-explosion-pattern]] — the Tasks Skill's core output technique
- [[machine-verifiable-criteria]] — every task criterion must be boolean pass/fail
- [[memory-persistence]] — the four-channel memory system
- [[agents-md-pattern]] — the auto-updating knowledge file
- [[autonomy-vs-oversight]] — PR-based resolution of the tension

## Sources

- [[self-improving-coding-agents]] — described as an advanced multi-loop architecture
- [[compound-product-repo]] — full repo ingest, architecture confirmed and enriched
- Web search (2026-04-15) — initial enrichment
