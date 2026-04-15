---
title: "QA Validation Loops"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "testing"
  - "validation"
  - "autonomous-coding"
---

# QA Validation Loops

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The practice of incorporating automated tests, type checking, linting, and other quality gates as first-class citizens in autonomous coding agent loops — the agent's work isn't considered complete until validation passes.

## Current Understanding

The validation pyramid:
- **Unit and Integration Tests:** The agent runs the test suite after implementing each task. If tests fail, the loop knows the task isn't done. Best practice: write tests before coding (TDD style) or ensure every user story has associated test criteria.
- **Type Checking and Linting:** Static analysis (tsc, MyPy, ESLint, Flake8) catches errors quickly. Run as part of the loop's quality checks before committing. Halts the loop on red flags.
- **CI in the Loop:** Some setups tie into CI pipelines (GitHub Actions) or simulate locally. The loop halts on failure.
- **AI Self-Evaluation (optional):** For UI changes or areas without automated tests, the agent can use a headless browser (dev-browser skill) to verify presence/behavior of elements.

**Key insight from Simon Willison:** The best way to get agents to write good tests is to lead by example — maintain clean tests in the codebase, and the agent will naturally mimic those patterns. LLM-based coders follow the style they see. Also actively tell the agent to reference known good examples: *"Use the testing style from [some file]."*

## Contradictions & Debates

- Many developers prefer to write or at least review tests themselves rather than trust agents to create tests from scratch. But even then, running tests in the loop remains essential.
- [[simon-willison]] is skeptical of fully autonomous agent loops, advocating instead for human-in-the-loop workflows where LLM output is treated as "someone else's code" that must be reviewed. This challenges the framing in [[self-improving-coding-agents]] that presents autonomous loops as production-ready.

## Related Concepts

- [[continuous-coding-loop]] — validation is step 3 of the cycle
- [[planner-worker-model]] — judge agents assess project completeness
- [[periodic-refocusing]] — validation failures may indicate task misalignment

## Sources

- [[self-improving-coding-agents]] — primary source, dedicated section on QA