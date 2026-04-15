---
title: "Agent Teams"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "multi-agent"
  - "coordination"
---

# Agent Teams

**Category**: methodology
**Introduced in**: [[claude-code-swarms]]

## Definition

Claude Code's experimental feature for true parallel execution: a team lead spawns teammates that are full, independent Claude Code instances with their own context windows, sharing a task list with dependency tracking and communicating via peer-to-peer messaging. Unlike subagents, teammates can talk to each other, self-claim work, and coordinate independently.

## Current Understanding

Detailed in [[claude-code-swarms]] and [[code-agent-orchestra]]. The architecture has three layers:
1. **Team Lead** — creates the team, spawns teammates, coordinates work
2. **Shared Task List** — tasks with statuses (pending, in_progress, completed, blocked), dependency tracking, file locking
3. **Teammates** — independent Claude Code instances in tmux or in-process panes

Key controls: plan approval (teammates propose before implementing), delegate mode (lead restricted to coordination), display modes (in-process or tmux split panes). Three to five teammates is the sweet spot; token costs scale linearly.

Practical patterns that work: competing debugging hypotheses, parallel code review with different lenses, cross-layer feature work, research and exploration.

Caveats: the lead sometimes implements instead of delegating, no session resumption for in-process teammates, task status can lag, one team per session, permissions propagate from the lead.

## Contradictions & Debates

- Higher token cost vs. subagents — justified only when coordination is needed
- [[parallel-agent-limit]] warns about the cognitive cost of managing multiple agents
- The "activity != value" warning: impressive metrics don't mean the output is correct

## Related Concepts

- [[subagent-pattern]] — the simpler alternative without coordination
- [[conductor-to-orchestrator-shift]] — the paradigm shift agent teams enable
- [[quality-gates]] — the verification layer that makes agent teams trustworthy
- [[cognitive-load-of-parallel-agents]] — the human cost

## Sources

- [[claude-code-swarms]] — detailed feature description and patterns
- [[code-agent-orchestra]] — Pattern 2 with demos
