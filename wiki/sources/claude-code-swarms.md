---
title: "Claude Code Swarms"
type: article
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-teams"
  - "claude-code"
  - "multi-agent"
---

# Claude Code Swarms

**Type**: article
**Date**: 2026-02-05
**Ingested**: 2026-04-15
**Path**: `raw/articles/Claude Code Swarms.md`

## Summary

Osmani covers the launch of Claude Code's agent teams feature (swarms), which enables a lead agent to spawn multiple teammates that work in parallel with structured communication. The article contrasts agent teams with subagents: subagents report to a single parent and can't communicate with each other; agent teams share a task list, message peers directly, and self-claim work. Key controls include plan approval (teammates propose before implementing), delegate mode (lead restricted to coordination only), and display modes (in-process or tmux split panes). Osmani catalogs practical patterns: competing debugging hypotheses, parallel code review with different lenses, cross-layer feature work, and research/exploration. He also covers the Compound Engineering Plugin from Every for structured workflows. Caveats: the lead sometimes implements instead of delegating, no session resumption for in-process teammates, task status lag, one team per session, token costs scale with teammates, and permissions propagate from the lead.

## Key Claims

- [ ] Agent teams ≠ subagents: teammates communicate peer-to-peer, share a task list, and self-claim work
- [ ] LLMs perform worse as context expands — not just token limits, but attention degradation
- [ ] Multi-agent patterns work best when tasks are properly scoped; "Build me an app" burns tokens
- [ ] 3-5 teammates is the practical sweet spot; more adds coordination overhead
- [ ] Competing debugging hypotheses: multiple investigators with adversarial debates converge faster
- [ ] Plan approval for risky work: teammate works read-only until lead approves approach
- [ ] Delegate mode prevents the lead from implementing instead of coordinating
- [ ] Token costs scale linearly with team size; each teammate is a separate Claude instance
- [ ] File ownership matters: two teammates editing the same file leads to overwrites
- [ ] The Compound Engineering Plugin adds plan → work → review → compound cycle

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`
- [[compound-engineering-plugin]] → `wiki/entities/compound-engineering-plugin.md`

## Concepts

- [[agent-teams]] → `wiki/concepts/agent-teams.md`
- [[subagent-pattern]] → `wiki/concepts/subagent-pattern.md`
- [[conductor-to-orchestrator-shift]] → `wiki/concepts/conductor-to-orchestrator-shift.md`
- [[context-bloat]] → `wiki/concepts/context-bloat.md`
- [[agents-md-pattern]] → `wiki/concepts/agents-md-pattern.md`

## Notes & Context

This is the concrete implementation companion to [[code-agent-orchestra]] — where the Orchestra article covers the abstract patterns, this article shows how they're realized in Claude Code's agent teams feature. The "LLMs perform worse as context expands" claim connects to [[context-bloat]] and [[curse-of-instructions]]. The file ownership principle connects to [[orchestration-tiers]] and the factory model. The Compound Engineering Plugin reference connects to [[compound-learning]] and the [[compound-pipeline]].
