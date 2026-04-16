---
title: "Agent-Browser Testing"
category: tool
created: 2026-04-15
updated: 2026-04-15
tags:
  - "browser-automation"
  - "ui-verification"
  - "autonomous-coding"
  - "testing"
---

# Agent-Browser Testing

**Category**: tool
**Introduced in**: [[compound-product-repo]]

## Definition

A browser automation interface that enables autonomous coding agents to verify frontend changes by interacting with a running application in a headless browser. The agent issues structured commands — `open`, `snapshot`, `click`, `fill`, `screenshot`, `wait`, `console` — to navigate pages, manipulate UI elements, and assert visual and functional correctness, all without human intervention.

## Current Understanding

Agent-browser testing addresses the [[verification-bottleneck]] for UI work: code changes that affect what users see cannot be validated by type checkers or unit tests alone. The pattern slots into the broader [[qa-validation-loops]] methodology as the final verification layer for any task that touches the frontend.

**The core requirement**: In the compound-product execution loop, a frontend task is explicitly NOT considered complete until browser verification passes. This is a hard gate, not a suggestion. The agent MUST use browser automation to navigate to the relevant page, verify the UI changes work as expected, and optionally capture a screenshot.

**The command set** provides a minimal but sufficient surface for agent-driven interaction:

| Command | Purpose |
|---------|---------|
| `open <url>` | Navigate to a URL |
| `snapshot -i` | Get interactive elements with reference IDs |
| `click @ref` | Click an element by its ref |
| `fill @ref "value"` | Fill an input field |
| `screenshot <path>` | Save a screenshot to disk |
| `wait --load networkidle` | Wait for the page to settle |
| `console` | Check browser console for errors |

**Acceptance criteria patterns** follow a predictable grammar: `"agent-browser: <command> - <expected result>"`. This makes each criterion [[machine-verifiable-criteria|machine-verifiable]] — the agent can parse the command, execute it, and compare the actual result to the stated expectation as a boolean pass/fail check.

**A typical browser verification sequence** chains these commands: open a page, snapshot interactive elements to discover refs, fill form fields, click submit, wait for network activity to settle, take a screenshot, and check the console for errors. Each step produces an observable, testable outcome.

## Contradictions & Debates

- The compound-product CLAUDE.md states the browser verification requirement broadly ("use browser automation to navigate") without mandating the specific `agent-browser` tool, while the SKILL.md for task generation explicitly requires all browser-based criteria to use agent-browser commands. In practice the two are aligned, but the looser framing in the execution instructions could lead an agent to attempt ad-hoc browser verification approaches.
- Browser testing is inherently more fragile than static checks like `npm run typecheck`. Element refs change across renders, pages may not load deterministically, and network conditions vary. This creates tension with the [[machine-verifiable-criteria]] principle that every criterion should be a clean boolean — browser assertions often require tolerance for timing and layout variance.
- [[simon-willison]]'s skepticism of fully autonomous loops (noted in [[qa-validation-loops]]) applies doubly here: UI verification is subjective territory where an agent might pass its own checks while missing visual regressions obvious to a human reviewer.

## Related Concepts

- [[qa-validation-loops]] — agent-browser testing is the UI-specific layer in the validation pyramid
- [[machine-verifiable-criteria]] — browser commands are structured to produce boolean pass/fail outcomes
- [[verification-bottleneck]] — browser testing exists because static analysis cannot verify visual correctness
- [[continuous-coding-loop]] — browser verification is the final gate before a frontend task can be marked complete

## Sources

- [[compound-product-repo]] — SKILL.md defines the command set, acceptance criteria patterns, and the requirement that all browser criteria use agent-browser; CLAUDE.md (scripts) mandates browser verification for any UI-changing task
