---
title: "Few-Shot Prompting"
category: methodology
created: 2026-04-16
updated: 2026-04-16
tags:
  - "prompt-engineering"
  - "technique"
---

# Few-Shot Prompting

**Category**: methodology
**Introduced in**: [[prompt-engineering-playbook-for-programmers]]

## Definition

The technique of providing one or more input/output examples in the prompt to demonstrate the desired pattern, reducing ambiguity and guiding the model's response format and logic. Even a single example can significantly improve output quality.

## Current Understanding

Covered in [[prompt-engineering-playbook-for-programmers]] as one of the seven foundational principles ("Include examples of inputs/outputs or expected behavior"). Examples:

- "Given the array [3,1,4], this function should return [1,3,4]" — one example clarifies sorting intent
- "formatPrice(2.5) should return '$2.50'" — constrains the function to produce USD-formatted strings
- A test case with expected output — "For input X, the output should be Y"

The technique works because it gives the model a pattern to follow rather than relying on abstract description alone. It's akin to giving a junior developer a quick test case — it clarifies the requirements in a way that prose cannot.

In coding contexts, few-shot prompting serves as a lightweight alternative to formal specification: instead of describing the function's behavior in natural language, you demonstrate it with concrete examples. This connects to [[spec-driven-development]] — the examples serve as executable specifications.

## Contradictions & Debates

- Few-shot examples can bias the model toward the specific pattern shown, potentially limiting creative or alternative solutions
- The technique's effectiveness depends on the model's ability to generalize from examples — smaller models may overfit to the provided examples

## Related Concepts

- [[prompt-engineering-patterns]] — few-shot prompting is one of the foundational patterns
- [[rubber-duck-debugging-ai]] — related technique of demonstrating expected behavior through explanation
- [[spec-driven-development]] — formal specifications as a more rigorous version of few-shot examples
- [[machine-verifiable-criteria]] — test cases as few-shot examples for verification

## Sources

- [[prompt-engineering-playbook-for-programmers]] — introduces the technique in a coding context
