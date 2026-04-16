---
title: "Prompt Anti-Patterns"
category: phenomenon
created: 2026-04-16
updated: 2026-04-16
tags:
  - "prompt-engineering"
  - "anti-patterns"
  - "failure-modes"
---

# Prompt Anti-Patterns

**Category**: phenomenon
**Introduced in**: [[prompt-engineering-playbook-for-programmers]]

## Definition

A taxonomy of seven common prompt failures that lead to poor AI responses, each with identifiable symptoms and specific fixes. These are the conversational equivalents of code smells — recognizable patterns that reliably produce bad outcomes.

## Current Understanding

### The Seven Anti-Patterns

1. **The Vague Prompt** — "It doesn't work, please fix it." Forces the AI to guess context; yields generic advice. Fix: add context and specifics. Test: "Could this question apply to dozens of different scenarios?" If yes, it's too vague.

2. **The Overloaded Prompt** — Asking the AI to do too many things at once ("Fix these 5 bugs and add these 3 features"). Produces jumbled or incomplete results. Fix: split tasks; do one thing at a time. If your prompt has multiple "and" in instructions, break it up.

3. **Missing the Question** — Dumping code without specifying what you need ("Here's my code."). AI makes incorrect assumptions about intent. Fix: always include a clear ask — "Identify any bugs," "Explain what this does," "Complete the TODOs."

4. **Vague Success Criteria** — "Make this function faster." Faster by what metric? "Make this code cleaner." Cleaner is subjective. Fix: quantify or qualify the improvement — "optimize to linear time (current version is quadratic)" or "remove global variables and use a class."

5. **Ignoring AI Clarifications** — When the AI asks "Are you using functional or class components?" and you ignore it, you miss an opportunity to improve the prompt. Fix: answer clarifying questions; refine your prompt to include those details.

6. **Inconsistent Style** — Switching between first-person and third-person, mixing pseudocode with actual code. Fix: maintain consistent style within a single prompt; use Markdown formatting to delineate code from prose.

7. **Vague References** — "Refactor the above code" when conversation is long. AI may pick the wrong snippet. Fix: quote the code again or specifically name the function.

### Tactical Rewrite Approach

When a prompt fails: (1) identify what was missing or incorrect in the AI's response, (2) add or emphasize that requirement with "Important:" or "Note:", (3) break down the request further if needed, (4) consider starting a fresh session if the thread is stuck.

## Contradictions & Debates

- Some anti-patterns have exceptions — a deliberately vague prompt can be useful for brainstorming or exploring what the model knows
- The "start fresh" advice conflicts with the value of conversation context for iterative refinement

## Related Concepts

- [[prompt-engineering-patterns]] — what to do instead
- [[curse-of-instructions]] — the overloaded prompt is essentially the curse of instructions in prompt form
- [[machine-verifiable-criteria]] — the fix for vague success criteria
- [[context-engineering]] — the systematic approach that prevents most anti-patterns
- [[seventy-percent-problem]] — vague prompts are a contributor to the 70% wall

## Sources

- [[prompt-engineering-playbook-for-programmers]] — primary source, defines all seven anti-patterns with fixes
