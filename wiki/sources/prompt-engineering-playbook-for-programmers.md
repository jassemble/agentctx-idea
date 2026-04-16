---
title: "The Prompt Engineering Playbook for Programmers"
created: 2026-04-16
updated: 2026-04-16
tags:
  - "source"
  - "prompt-engineering"
  - "debugging"
  - "refactoring"
  - "anti-patterns"
---

# The Prompt Engineering Playbook for Programmers

**Type**: article
**Date**: 2025-05-27
**Ingested**: 2026-04-16
**Path**: `raw/articles/The Prompt Engineering Playbook for Programmers.md`

## Summary

Addy Osmani presents a systematic playbook for prompt engineering in software development contexts, covering three primary use cases — debugging, refactoring, and feature implementation — plus a taxonomy of seven anti-patterns. The article is the operational counterpart to his more conceptual pieces ([[the-70-percent-problem]], [[agentic-engineering]]): where those argued *why* prompt quality matters, this shows *how* to achieve it.

The article establishes seven foundational principles: provide rich context, be specific about goals, break down complex tasks, include input/output examples (few-shot prompting), leverage roles/personas, iterate and refine, and maintain code clarity. Each principle is demonstrated through side-by-side poor vs. improved prompt comparisons with simulated AI responses, making the concrete quality difference visible.

For debugging, four patterns are presented: clearly describe the problem with exact error messages, use step-by-step/line-by-line walkthroughs for tricky bugs, provide minimal reproducible examples, and ask focused questions with follow-ups. The article introduces "rubber duck debugging with AI" — explaining code to the AI to surface bugs through the act of explanation.

For refactoring, four patterns: state refactoring goals explicitly, provide necessary code context with version/environment details, encourage explanations alongside code, and use role-play to set a high standard. The key insight: "refactor this code" is too open-ended — you must define what "better" means.

For feature implementation, five patterns: start with high-level instructions then drill down, provide relevant context or reference code, use comments/TODOs as inline prompts, provide examples of expected input/output, and rewrite the prompt with more detail when results disappoint. The article advocates incremental development through iterative prompting.

The anti-pattern taxonomy — vague prompt, overloaded prompt, missing question, vague success criteria, ignoring AI clarifications, inconsistent style, vague references — codifies common failure modes with fixes for each.

## Key Claims

- [ ] Prompt quality is the primary determinant of AI output quality for coding tasks
- [ ] Rich context (language, framework, error messages, code snippets) transforms generic advice into targeted solutions
- [ ] Few-shot prompting (showing input/output examples) significantly reduces ambiguity
- [ ] Role-play prompts ("act as a senior React developer") yield more structured and expert-level guidance
- [ ] Iterative refinement outperforms one-shot prompting — treat AI as a partner you coach, not a one-shot generator
- [ ] "Refactor this code" without specifying what "better" means leads to unintended behavioral changes
- [ ] Breaking complex tasks into incremental prompts mirrors iterative development and produces better results
- [ ] Minimal reproducible examples help both the AI focus and the developer clarify the problem
- [ ] Rubber duck debugging with AI: explaining code to the AI can surface bugs through the act of explanation
- [ ] Vague success criteria ("make this faster") lead to micro-optimizations on things that don't matter
- [ ] Documentation-driven development: write the docstring/usage example first, then have AI implement to match
- [ ] Seven anti-patterns account for most prompt engineering failures

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`

## Concepts

- [[prompt-engineering-patterns]] → `wiki/concepts/prompt-engineering-patterns.md`
- [[prompt-anti-patterns]] → `wiki/concepts/prompt-anti-patterns.md`
- [[few-shot-prompting]] → `wiki/concepts/few-shot-prompting.md`
- [[rubber-duck-debugging-ai]] → `wiki/concepts/rubber-duck-debugging-ai.md`
- [[context-engineering]] → `wiki/concepts/context-engineering.md`
- [[spec-driven-development]] → `wiki/concepts/spec-driven-development.md`
- [[curse-of-instructions]] → `wiki/concepts/curse-of-instructions.md`
- [[seventy-percent-problem]] → `wiki/concepts/seventy-percent-problem.md`

## Notes & Context

This source is the operational "how-to" companion to Osmani's more conceptual articles already in the wiki. Where [[the-70-percent-problem]] identifies the fundamental limitation and [[agentic-engineering]] proposes the professional discipline, this playbook provides the concrete techniques for effective AI interaction.

The prompt patterns directly operationalize principles from [[context-engineering]] and [[spec-driven-development]]: providing rich context is context engineering in practice; stating explicit goals and success criteria is spec-driven development at the prompt level.

The anti-pattern taxonomy connects to [[curse-of-instructions]] — the "overloaded prompt" anti-pattern is essentially the curse of instructions in prompt form. The "vague success criteria" anti-pattern connects to [[machine-verifiable-criteria]] — if you can't state what success looks like, the AI can't verify its own output.

Few-shot prompting is a new concept for the wiki. It's a well-known technique in prompt engineering literature but hasn't appeared in previous sources in the context of coding-specific workflows.

The documentation-driven development pattern (write docstring first, have AI implement to match) is a variant of [[spec-driven-development]] at the function level — write the spec (docstring), then generate the implementation.
