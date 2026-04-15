---
title: "Factory Model"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "process"
  - "multi-agent"
---

# Factory Model

**Category**: methodology
**Introduced in**: [[code-agent-orchestra]]

## Definition

A six-step production line for agentic software development: Plan → Spawn → Monitor → Verify → Integrate → Retro. You're no longer just writing code; you're building the factory that builds your software.

## Current Understanding

From [[code-agent-orchestra]], the factory model treats agentic development as a manufacturing process with quality control, process documentation, precisely specified inputs, and reliability requirements:

1. **Plan** — Write specs with acceptance criteria. Your spec is the leverage.
2. **Spawn** — Create your team and assign agents.
3. **Monitor** — Watch progress and resolve blockers every 5-10 minutes. Don't hover.
4. **Verify** — Run tests, review code. Verification is the bottleneck, not generation.
5. **Integrate** — Merge branches, resolve conflicts.
6. **Retro** — Update AGENTS.md with new patterns. Compound learning.

Practical tips: set WIP limits (3-5 agents), define kill criteria (3+ stuck iterations = reassign), async check-ins every 5-10 minutes, one file per owner.

The model extends the [[compound-pipeline]]'s three phases (Analysis → Planning → Execution) with monitoring, verification, and retrospective learning.

## Contradictions & Debates

- The "factory" metaphor may overemphasize uniformity — software development still requires creative judgment
- [[parallel-agent-limit]] suggests the "monitor" step has cognitive costs not addressed by the model

## Related Concepts

- [[compound-pipeline]] — the three-phase subset
- [[quality-gates]] — the verification mechanisms within the factory
- [[verification-bottleneck]] — step 4 is the hardest
- [[compound-learning]] — step 6 is the compounding mechanism

## Sources

- [[code-agent-orchestra]] — defines the six-step model
