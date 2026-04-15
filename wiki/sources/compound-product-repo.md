---
title: "Compound Product - GitHub Repository"
source: "https://github.com/snarktank/compound-product"
author:
  - "[[Ryan Carson]]"
published: 2026-01-15
ingested: 2026-04-15
type: repository
tags:
  - "autonomous-coding"
  - "agent-loops"
  - "open-source"
  - "compound-learning"
  - "self-improving-agents"
---

# Compound Product - GitHub Repository

**Type**: repository
**Date**: 2026-01-15 (estimated)
**Ingested**: 2026-04-15
**Path**: `raw/repos/compound-product/`

## Summary

Compound Product is an open-source system (MIT licensed) that reads daily reports, identifies the #1 actionable priority, and autonomously implements it — creating a pull request ready for review. It builds on [[Kieran Klaassen]]'s Compound Engineering methodology, [[Geoffrey Huntley]]'s Ralph pattern, and Ryan Carson's implementation.

The system delivers a three-phase pipeline: **Analysis** (LLM reads reports, picks priority), **Planning** (AI creates PRD, explodes into granular tasks via skills), **Execution** (loop implements tasks one-by-one with quality gates). After the loop finishes, a PR is created. You wake up to code ready for review.

## Key Claims

- Three-phase architecture (Analysis → Planning → Execution) is more robust than a single loop because each phase has a clear responsibility and output format
- Machine-verifiable acceptance criteria are critical — boolean pass/fail, not subjective judgments
- Task explosion (8-15 granular tasks per PRD) is essential; vague tasks cause agent failure
- Investigation tasks must be separate from implementation tasks — never combine "find the problem" with "fix the problem"
- Quality checks (typecheck, tests, lint) run after every task implementation; failures trigger fix-and-retry cycles
- Agents must update AGENTS.md and progress.txt with discovered patterns for compound learning
- `--dangerously-skip-permissions` / `--dangerously-allow-all` flags are necessary for autonomous operation but require careful risk management
- PRs, not direct merges, preserve human oversight as the safety gate
- macOS launchd scheduling enables nightly autonomous runs

## Entities Mentioned

- [[ryan-carson]] — repository author, implementation
- [[kieran-klaassen]] — Compound Engineering methodology originator
- [[geoffrey-huntley]] — Ralph pattern originator

## Concepts

- [[compound-pipeline]] — three-phase architecture
- [[machine-verifiable-criteria]] — boolean pass/fail acceptance criteria
- [[task-explosion-pattern]] — granular task decomposition methodology
- [[continuous-coding-loop]] — execution loop implementation
- [[memory-persistence]] — four-channel memory between iterations
- [[agents-md-pattern]] — pattern discovery and storage
- [[risk-management]] --dangеrously-flags and PR-based oversight
- [[compound-learning]] — each improvement makes future improvements easier

## Notes & Context

This repo is the concrete implementation referenced in the Osmani article. It validates many of the article's claims while adding significant detail around task granularity, the PRD skill system, and browser-based verification using agent-browser. The tasks SKILL.md is an exceptional reference for how to write agent-executable specifications — every criterion must be boolean, every task must do one thing, and investigation must be separated from implementation.

The repository also surfaces an important tension: it uses `--dangerously-skip-permissions` for autonomous operation while simultaneously insisting on human review via PRs. This maps to the [[autonomy-vs-oversight]] tension identified in the lint pass — the repo resolves it by giving the agent full execution rights but no merge rights.
