---
title: "Ryan Carson"
type: person
created: 2026-04-15
updated: 2026-04-15
tags:
  - "developer"
  - "autonomous-agents"
  - "ralph-loop"
---

# Ryan Carson

**Type**: person
**First mentioned in**: [[self-improving-coding-agents]]

## Overview

Ryan Carson is a developer and builder-in-residence known for creating the Ralph loop — a bash-based autonomous coding agent loop that picks tasks, writes code, runs tests, and commits changes iteratively. He's associated with "Compound Product", an open-source system for self-improving coding agents that runs analysis, planning, and execution loops.

Carson's key contribution is the practical, production-ready pattern of running autonomous AI agents in loops that can "ship code while you sleep." His implementations include `/prd` and `/tasks` skills for converting product requirements into executable task lists. He envisions founders running 10+ agent loops per night across different feature branches.

## Timeline

- **2026-01-15**: Published Compound Product on GitHub (snarktank/compound-product) — the open-source implementation of the three-phase pipeline
- **2026-04-15**: Updated from [[compound-product-repo]] — confirmed as repository author and implementer

## Updated 2026-04-15

After ingesting the Compound Product repo, Carson's contributions are now better understood:
- He implements the three-phase pipeline (Analysis → Planning → Execution) with concrete scripts
- The Tasks Skill under his system is obsessive about machine-verifiable criteria — no vague words allowed
- His loop uses `--dangerously-skip-permissions` for autonomous operation but mandates PRs for human review
- Supports macOS launchd scheduling for nightly autonomous runs

## Related Concepts

- [[compound-pipeline]] — the three-phase architecture he implemented
- [[task-explosion-pattern]] — his Tasks Skill's core innovation

## Sources

- [[self-improving-coding-agents]] — key figure behind the Ralph loop pattern
- [[compound-product-repo]] — repository author and implementer
