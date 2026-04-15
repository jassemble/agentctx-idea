---
title: "Periodic Refocusing"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-loops"
  - "drift-prevention"
  - "autonomous-coding"
---

# Periodic Refocusing

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The practice of pausing a long-running autonomous agent loop, re-scanning the codebase, re-validating remaining tasks, and restarting with a fresh plan to combat drift and tunnel vision.

## Current Understanding

Long-running loops can drift over time — small misunderstandings compound and the agent may lose sight of the broader goal. The technique: after a certain number of tasks (or a time threshold), stop the agent, review the intermediate product, update the task list if needed, and then continue with a refreshed context.

Carson's team notes needing "periodic fresh starts to combat drift and tunnel vision" in very long agent runs. This is analogous to how a human developer might step back after working on a feature for a while to re-examine whether they're still building the right thing.

## Contradictions & Debates

- Refocusing has a cost — it resets context, potentially losing nuanced understanding built up over the session. The [[continuous-coding-loop]] avoids this by resetting every iteration, but that's a more extreme approach.
- There's no clear guidance on when to refocus vs. push through — it's a judgment call that depends on the agent's observed drift and the task's complexity.
- [[cognitive-load-of-parallel-agents]] suggests that human operators also need periodic refocusing when managing multiple agent threads.

## Related Concepts

- [[continuous-coding-loop]] — the loop being refocused
- [[qa-validation-loops]] — validation failures may indicate drift
- [[context-bloat]] — refocusing often includes context summarization

## Sources

- [[self-improving-coding-agents]] — primary source, mentioned under hallucinations and divergence