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

From [[compound-product-repo]]:

**Per-task quality gates via configurable checks.** The compound-product pattern runs quality checks (typecheck, test, lint, build) after *every* task implementation, not just at session end. The checks are defined as a `qualityChecks` array in `compound.config.json` (e.g., `["npm run typecheck", "npm test"]`), making them project-configurable. If any check fails, the agent must fix the issue and retry — skipping is not an option. This creates a tight fix-and-retry cycle: implement → run checks → fail → fix → re-run checks → pass → commit. The pattern ensures that no broken code is ever committed, and that quality enforcement scales across autonomous loop iterations without human intervention.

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
- [[compound-config-pattern]] — per-task quality checks are configured via `qualityChecks` array
- [[skill-pattern-reviewer]] — the Reviewer design pattern implements quality gates at the skill level

## Sources

- [[code-agent-orchestra]] — defines the three-gate system
- [[claude-code-swarms]] — describes plan approval and delegate mode
- [[compound-product-repo]] — per-task configurable quality checks with fix-and-retry enforcement
