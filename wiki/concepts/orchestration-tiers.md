---
title: "Orchestration Tiers"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "multi-agent"
  - "tooling"
---

# Orchestration Tiers

**Category**: methodology
**Introduced in**: [[code-agent-orchestra]]

## Definition

The three-tier tool landscape for multi-agent orchestration in 2026: Tier 1 (in-process subagents and teams), Tier 2 (local orchestrators), and Tier 3 (cloud async agents). Each tier suits different scale and oversight needs.

## Current Understanding

From [[code-agent-orchestra]]:

**Tier 1: In-process subagents and teams.** Claude Code subagents and Agent Teams. Single terminal session, no extra tooling needed. Start here.

**Tier 2: Local orchestrators.** Your machine spawns multiple agents in isolated worktrees. You stay in the loop with dashboards, diff review, and merge control. Best for 3-10 agents on known codebases. Tools: Conductor, Vibe Kanban, Gastown, OpenClaw + Antfarm, Claude Squad, Antigravity, Cursor Background Agents.

**Tier 3: Cloud async agents.** Assign a task, close your laptop, return to a pull request. Agents run in cloud VMs. Tools: Claude Code Web, GitHub Copilot Coding Agent, Jules (Google), Codex Web (OpenAI), Cursor Cloud Agents + Glass.

Most developers in 2026 use all three tiers: Tier 1 for interactive work, Tier 2 for parallel sprints, Tier 3 to drain the backlog overnight.

## Contradictions & Debates

- The tier boundaries blur — some tools span multiple tiers (Cursor has both local and cloud agents)
- Tier 3 raises questions about code privacy and security (running on cloud VMs)

## Related Concepts

- [[conductor-to-orchestrator-shift]] — the paradigm that makes all tiers necessary
- [[subagent-pattern]] — Tier 1 implementation
- [[agent-teams]] — Tier 1+ implementation
- [[verification-bottleneck]] — the challenge that scales with tier level
- [[multi-provider-llm-fallback]] — provider abstraction enabling tool-agnostic orchestration

## Sources

- [[code-agent-orchestra]] — defines the three-tier model and catalogs tools
