---
title: "Prompt Engineering Patterns"
category: methodology
created: 2026-04-16
updated: 2026-04-16
tags:
  - "prompt-engineering"
  - "patterns"
  - "debugging"
  - "refactoring"
---

# Prompt Engineering Patterns

**Category**: methodology
**Introduced in**: [[prompt-engineering-playbook-for-programmers]]

## Definition

A systematic catalog of repeatable prompt structures for common software development tasks — debugging, refactoring, and feature implementation — each grounded in seven foundational principles and demonstrated through poor vs. improved prompt comparisons.

## Current Understanding

Seven foundational principles ([[prompt-engineering-playbook-for-programmers]]):
1. **Provide rich context** — assume the AI knows nothing; include language, framework, error messages, code
2. **Be specific about goals** — vague queries lead to vague answers; pinpoint the insight needed
3. **Break down complex tasks** — split work into smaller chunks and iterate
4. **Include input/output examples** — few-shot prompting reduces ambiguity significantly
5. **Leverage roles/personas** — "act as a senior React developer" yields more structured guidance
6. **Iterate and refine** — prompt engineering is interactive, not one-shot; review and correct
7. **Maintain code clarity** — clean code with meaningful names gives the AI stronger cues

### Debugging Patterns (4)

1. **Describe problem with exact error messages** — include language, intended behavior, observed output, code context. Formula: "It's expected to do [X] but instead it's doing [Y] when given [Z]. Where is the bug?"
2. **Step-by-step/line-by-line walkthrough** — ask AI to trace execution and track variable state. "Walk through this function line by line and track the value of total at each step."
3. **Minimal reproducible examples** — extract the smallest snippet that reproduces the issue; removes noise
4. **Focused questions and follow-ups** — "What might be causing this and how can I fix it?" then iterate

### Refactoring Patterns (4)

1. **State refactoring goals explicitly** — "improve readability" vs. "optimize for speed" produce different transforms
2. **Provide code context with version/environment details** — "This is Node.js v14" or "We use ES6 modules"
3. **Encourage explanations alongside code** — "suggest refactored code and explain the improvements you made"
4. **Role-play for higher standards** — "Act as a seasoned TypeScript expert and refactor to align with best practices"

### Feature Implementation Patterns (5)

1. **High-level outline then drill down** — first outline the plan, then implement each piece
2. **Provide reference code** — "Here's an existing UserList component; create a ProductList component that's similar"
3. **Comments/TODOs as inline prompts** — write `// TODO: Validate the request payload` and let AI autocomplete
4. **Examples of expected input/output** — "formatPrice(2.5) should return '$2.50'"
5. **Rewrite prompt with more detail when disappointed** — add constraints, emphasize requirements with "Important:" or "Note:"

## Contradictions & Debates

- The patterns assume a chat-based interaction model; inline tools (Copilot) require different approaches (comment-driven prompting)
- Role-play effectiveness may vary by model — some models lean into personas more than others
- The "iterate and refine" principle assumes conversation persistence; single-shot tools can't benefit

## Related Concepts

- [[prompt-anti-patterns]] — what to avoid
- [[few-shot-prompting]] — the technique of providing input/output examples
- [[rubber-duck-debugging-ai]] — explaining code to AI to surface bugs
- [[context-engineering]] — managing AI context systematically
- [[spec-driven-development]] — specs as the ultimate precise prompt
- [[curse-of-instructions]] — more instructions ≠ better behavior (but *precise* instructions do)

## Sources

- [[prompt-engineering-playbook-for-programmers]] — primary source, defines all patterns with examples
