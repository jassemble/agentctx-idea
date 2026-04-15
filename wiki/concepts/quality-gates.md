---
title: "Quality Gates"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "verification"
  - "multi-agent"
---

# Quality Gates

**Category**: methodology
**Introduced in**: [[code-agent-orchestra]]

## Definition

Verification mechanisms that make agent output trustworthy: plan approval catches bad architecture before code exists, hooks enforce automated checks on every lifecycle event, and AGENTS.md compounds learning across sessions. Three gates that transform agent output from "impressive but untrustworthy" to "verified and safe."

## Current Understanding

From [[code-agent-orchestra]]:

**Plan approval.** Require teammates to write a plan before coding. The lead reviews and approves or rejects. Cheaper to fix a bad plan than bad code. Flow: teammate writes plan → lead review → approve/reject → implement.

**Hooks.** Automated checks on lifecycle events. A `TeammateIdle` hook verifies all tests pass before allowing an agent to stop. A `TaskCompleted` hook runs lint and tests before marking a task as done. If the hook fails, the agent keeps working.

**AGENTS.md for compound learning.** Captures patterns, gotchas, and style preferences. Every agent reads it at session start; every session adds to it.

Additional reliability patterns from [[code-agent-orchestra]]:
- Loop guardrails with forced reflection (MAX_ITERATIONS=8)
- Dedicated @reviewer teammate (1 per 3-4 builders, read-only, auto-triggers on TaskCompleted)
- Token budgeting and kill criteria (kill after 3+ stuck iterations)

## Contradictions & Debates

- [[verification-bottleneck]] — verification is the hard part, not generation; quality gates address but don't eliminate this
- The overhead of quality gates must be weighed against the cost of undetected errors
- [[parallel-agent-limit]] — the human can only effectively maintain quality gates across 3-4 threads

## Related Concepts

- [[verification-bottleneck]] — the problem quality gates address
- [[qa-validation-loops]] — the testing foundation quality gates build on
- [[compound-learning]] — the AGENTS.md component
- [[autonomous-vs-oversight]] — quality gates are the practical implementation of oversight

## Sources

- [[code-agent-orchestra]] — defines the three-gate system
- [[claude-code-swarms]] — describes plan approval and delegate mode
