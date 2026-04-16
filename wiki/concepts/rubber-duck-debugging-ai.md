---
title: "Rubber Duck Debugging with AI"
category: methodology
created: 2026-04-16
updated: 2026-04-16
tags:
  - "debugging"
  - "prompt-engineering"
  - "technique"
---

# Rubber Duck Debugging with AI

**Category**: methodology
**Introduced in**: [[prompt-engineering-playbook-for-programmers]]

## Definition

The practice of explaining code to an AI assistant as a debugging technique — the act of writing a clear explanation often clarifies the developer's own understanding, and the AI can then verify or critique the explanation to surface the actual bug. An evolution of classic rubber duck debugging where the duck talks back.

## Current Understanding

Covered in [[prompt-engineering-playbook-for-programmers]] as a debugging tactic. Two variants:

1. **Explain-to-debug**: "I will explain what this function is doing: [your explanation]. Given that, is my reasoning correct and does it reveal where the bug is?" The AI catches flaws in the explanation that point to the actual bug.

2. **Step-by-step walkthrough**: "Walk through this function line by line and track the value of total at each step. It's not accumulating correctly — where does the logic go wrong?" The AI simulates the debugging process a human might do with prints or a debugger, revealing subtle issues like variables not resetting or incorrect conditional logic.

The technique leverages the AI as an active rubber duck that not only listens but responds. The key insight: explaining code to the AI forces the developer to articulate their mental model, which often surfaces the contradiction between what they think the code does and what it actually does.

This connects to [[lsp-for-agents]] at the tooling level — LSP provides structural feedback (type errors, undefined variables), while rubber duck debugging provides logical feedback (incorrect assumptions, missing state tracking).

## Contradictions & Debates

- The technique requires the developer to already have a partial mental model of the code — it's less effective for completely unfamiliar code
- Risk of the AI confirming incorrect explanations rather than challenging them

## Related Concepts

- [[prompt-engineering-patterns]] — rubber duck debugging is one of the debugging patterns
- [[few-shot-prompting]] — related technique using examples rather than explanations
- [[lsp-for-agents]] — structural feedback from language toolchains
- [[qa-validation-loops]] — testing as a first-class debugging tool

## Sources

- [[prompt-engineering-playbook-for-programmers]] — introduces the technique with examples
