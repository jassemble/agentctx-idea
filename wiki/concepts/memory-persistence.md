---
title: "Memory Persistence"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "memory"
  - "persistence"
  - "agent-loops"
---

# Memory Persistence

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The set of mechanisms by which autonomous coding agents retain state, context, and knowledge across loop iterations, preventing forgetfulness without requiring agents to hold all history in a single context window.

## Current Understanding

Four channels of memory between iterations (from Ryan Carson's Ralph loop):

1. **Git Commit History** — Each iteration commits code changes. The next iteration can inspect diffs or `git log` to understand what changed. Commit messages themselves provide context ("Iteration 5: Added navbar component").
2. **Progress Log (progress.txt)** — Plain text file appended each cycle describing what happened — which task was attempted, pass/fail status, error messages, discoveries. Acts as a chronological memory. The agent can be prompted to read it at the start of an iteration.
3. **Task State (prd.json or tasks list)** — JSON file with task statuses (done/pending, pass/fail). Prevents rework and gives a sense of progress. If the agent restarts, it loads this and knows exactly which tasks remain.
4. **Agent's Knowledge (AGENTS.md)** — Long-term semantic memory — accumulated wisdom of past runs. Documented in [[agents-md-pattern]].

**Progress file consolidation pattern (from [[compound-product-repo]]):** The progress.txt file is append-only, with each entry formatted as `## [Date/Time] - [Task ID]` followed by what was implemented, files changed, and critically a **Learnings for future iterations** section capturing patterns discovered, gotchas encountered, and useful context. But the key innovation is the **Codebase Patterns section at the TOP of progress.txt** — a consolidated list of general, reusable patterns distilled from individual iteration learnings (e.g., "Use `sql` template for aggregations", "Always use `IF NOT EXISTS` for migrations"). This is a memory consolidation mechanism: raw per-task learnings accumulate in chronological entries, while the most valuable patterns are promoted to a top-level section that every future iteration reads first. This separates episodic memory (what happened per task) from semantic memory (what the codebase is like), preventing [[context-bloat]] while preserving the most actionable knowledge.

**Plugin-based extensions:** Vector databases (embed diffs/error messages, query for similar past cases), MCP servers (Eric J. Ma's shared memory server), short-term handoffs (Amp's auto-handoff prevents mid-task context loss).

**Important:** Whatever persistence mechanism is used, it only helps if it's injected into the prompt in future runs. Verify that context files are actually loaded into the agent's prompt template.

## Contradictions & Debates

- More persistent memory is not always better — [[context-bloat]] shows that accumulated memory can degrade performance if not pruned.
- [[stop-using-init-for-agents-md]] demonstrates that auto-generated memory (LLM-written AGENTS.md) can hurt performance by adding redundant context.
- The four channels may not be sufficient for complex, multi-repo workflows where agents need cross-project memory.

## Related Concepts

- [[agents-md-pattern]] — the semantic memory channel
- [[compound-learning]] — memory enables learning
- [[context-bloat]] — the challenge of managing context growth

## Sources

- [[self-improving-coding-agents]] — primary source, detailed section on memory channels
- [[compound-product-repo]] — progress file consolidation pattern with top-level Codebase Patterns section