---
title: "The Code Agent Orchestra"
type: article
created: 2026-04-15
updated: 2026-04-15
tags:
  - "multi-agent"
  - "orchestration"
  - "agent-teams"
  - "quality-gates"
---

# The Code Agent Orchestra

**Type**: article
**Date**: 2026-03-26
**Ingested**: 2026-04-15
**Path**: `raw/articles/The Code Agent Orchestra - what makes multi-agent coding work.md`

## Summary

Osmani's O'Reilly AI CodeCon talk writeup covers the full landscape of multi-agent coding patterns, from subagents through Agent Teams to cloud-scale orchestration. The article introduces Steve Yegge's eight levels of AI-assisted coding, the conductor-to-orchestrator shift, and three core patterns: **Pattern 1 (Subagents)** — focused delegation with manual dependency management; **Pattern 2 (Agent Teams)** — true parallel execution with shared task lists, peer messaging, and file locking; **Pattern 3 (Orchestration at scale)** — three tiers of tooling (in-process, local orchestrators, cloud async agents). The article includes detailed quality gate patterns (plan approval, hooks, compound learning via AGENTS.md), the Ralph Loop, hierarchical subagents, and a six-step "factory model" production line. It catalogs the 2026 tool landscape including Conductor, Claude Code Web, GitHub Copilot Coding Agent, Jules, Codex Web, Cursor Glass, and Vibe Kanban.

## Key Claims

- [ ] Three to five teammates is the sweet spot for Agent Teams; token costs scale linearly
- [ ] The conductor model (one agent, synchronous) → orchestrator model (multiple agents, asynchronous)
- [ ] Subagents solve context isolation and specialization but lack coordination primitives
- [ ] Agent Teams add shared task lists with dependency tracking and peer-to-peer messaging
- [ ] Hierarchical subagents (teams of teams) prevent context fragmentation at the orchestrator level
- [ ] Loop guardrails with forced reflection cut stuck agents substantially
- [ ] A dedicated @reviewer teammate (1 per 3-4 builders) acts as built-in CI
- [ ] The bottleneck has shifted from generation to verification
- [ ] Human-curated AGENTS.md > LLM-generated AGENTS.md (research shows AI-written rules reduce success ~3%)
- [ ] The factory model: Plan → Spawn → Monitor → Verify → Integrate → Retro
- [ ] Multi-model routing (cheaper models for planning, expensive for implementation) cuts costs

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`
- [[steve-yegge]] → `wiki/entities/steve-yegge.md`
- [[geoffrey-huntley]] → `wiki/entities/geoffrey-huntley.md`
- [[ryan-carson]] → `wiki/entities/ryan-carson.md`
- [[simon-willison]] → `wiki/entities/simon-willison.md`
- Conductor (Melty Labs) — referenced as a Tier 2 local orchestrator tool; no separate entity page

## Concepts

- [[conductor-to-orchestrator-shift]] → `wiki/concepts/conductor-to-orchestrator-shift.md`
- [[subagent-pattern]] → `wiki/concepts/subagent-pattern.md`
- [[agent-teams]] → `wiki/concepts/agent-teams.md`
- [[orchestration-tiers]] → `wiki/concepts/orchestration-tiers.md`
- [[quality-gates]] → `wiki/concepts/quality-gates.md`
- [[factory-model]] → `wiki/concepts/factory-model.md`
- [[verification-bottleneck]] → `wiki/concepts/verification-bottleneck.md`
- [[agents-md-pattern]] → `wiki/concepts/agents-md-pattern.md`
- [[planner-worker-model]] → `wiki/concepts/planner-worker-model.md`

## Notes & Context

This is the most comprehensive source on multi-agent orchestration and serves as the wiki's central reference for the technical side of agent coordination. It complements [[parallel-agent-limit]] (human costs) and [[claude-code-swarms]] (a specific implementation). The conductor-to-orchestrator shift is the paradigm change underlying all multi-agent work. The verification bottleneck connects to [[autonomous-vs-oversight]] and [[qa-validation-loops]]. The factory model is a higher-level process wrapper around the [[compound-pipeline]]'s three phases.
