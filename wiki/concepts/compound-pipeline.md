---
title: "Compound Pipeline"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "architecture"
  - "multi-phase"
  - "autonomous-coding"
---

# Compound Pipeline

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

A three-phase pipeline architecture for autonomous AI coding agents: **Analysis** (picking what to build), **Planning** (specifying how to build it), and **Execution** (implementing it incrementally). Each phase produces a structured output that becomes the next phase's input. One orchestration script (`auto-compound.sh`) runs the full pipeline from daily report to pull request.

## Current Understanding

The pipeline phases:

**Phase 1: Analysis** — Reads daily reports (metrics, errors, user feedback), uses LLM to identify the single highest-priority actionable item. Output: `analysis.json` with `priority_item`, `description`, `rationale`, `acceptance_criteria`, `branch_name`.

**Phase 2: Planning** — Creates a feature branch, then uses two AI skills: (a) **PRD Skill** creates a full Product Requirements Document with self-clarification (the agent asks itself 3-5 questions and answers them), (b) **Tasks Skill** explodes the PRD into 8-15 granular tasks with boolean acceptance criteria in `prd.json`.

**Phase 3: Execution Loop** — The execution loop picks tasks one-by-one from `prd.json`, implements them, runs quality checks, commits if passing, updates `prd.json` to mark the task as `passes: true`, and repeats until all tasks complete or max iterations are reached.

This architecture is more robust than a single loop because each phase has a clear responsibility and output format. The analysis phase doesn't need to know how to code; the planning phase doesn't need to know what the current metrics look like.

The pipeline creates PRs, not direct merges — preserving human oversight as the safety gate.

## Contradictions & Debates

> _None identified yet._

## Related Concepts

- [[continuous-coding-loop]] — Phase 3 is the continuous coding loop
- [[machine-verifiable-criteria]] — the Tasks Skill's core innovation
- [[compound-learning]] — named after this project's philosophy
- [[compound-product]] — the open-source project that implements this pipeline
- [[task-explosion-pattern]] — the technique used in Phase 2
- [[self-clarification-pattern]] — the PRD Skill's 5-question framework used in Phase 2
- [[agent-browser-testing]] — UI verification used in Phase 3 for frontend tasks
- [[compound-config-pattern]] — configuration that parameterizes the pipeline
- [[multi-provider-llm-fallback]] — provider abstraction used in Phase 1 analysis
- [[skill-pattern-pipeline]] — the named design pattern for encoding pipelines in SKILL.md files

## Sources

- [[compound-product-repo]] — primary source, full pipeline implementation