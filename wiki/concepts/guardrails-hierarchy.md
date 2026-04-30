---
title: "Guardrails Hierarchy"
category: methodology
created: 2026-04-16
updated: 2026-04-16
tags:
  - "guardrails"
  - "security"
  - "architecture"
---

# Guardrails Hierarchy

**Category**: methodology
**Introduced in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Definition

A three-tier defense model for AI agent guardrails, ordered by enforceability: **CLAUDE.md** (model-interpreted, overridable) → **warn hooks** (shell-scripted, non-blocking) → **block hooks** (shell-scripted, unconditional). Each tier provides progressively stronger enforcement at the cost of flexibility.

## Current Understanding

| Guardrail type | Mechanism | Can be overridden by model? | Best for |
|----------------|-----------|----------------------------|----------|
| `CLAUDE.md` | Model reads instructions at session start | Yes — context pressure can override | Scope, tone, output format, escalation rules |
| Hooks (`action: warn`) | Shell script runs before/after tool use | No — executes regardless | Flagging risky patterns for human review |
| Hooks (`action: block`) | Exit code 2 stops the operation entirely | No — unconditional | Secrets, destructive commands, sensitive files |

The key insight: CLAUDE.md is interpreted by the model, which means it can be overridden. A real incident documented in [[best-practices-ai-agents-subagents-skills-mcp]]: a developer asked Claude Code to document Azure OpenAI configuration; Claude hardcoded the actual API key in a markdown file, pushed it to a public repo, and $30,000 in fraudulent charges appeared 11 days later. Even with "never hardcode secrets" in CLAUDE.md, that is still a suggestion the model weighs against everything else.

Hooks are different. They execute as shell commands at lifecycle points (PreToolUse, PostToolUse, session start). Exit code 2 blocks the operation — no model reasoning, no negotiation.

Recommended progression: start with warnings to understand trigger patterns without disrupting workflow, then escalate to blocks once validated. The `hookify` plugin generates hooks from natural language descriptions.

Guardrails should sit at multiple points: before input reaches the model (PII detection, prompt injection checks), before tool execution (input validation), and after output is generated (hallucination checks, PII leak checks). Neither layer alone is sufficient.

DLP on inputs, not just outputs: PII that enters the model may end up in logs, embeddings, fine-tuning pipelines, or cached completions. Research (Carlini et al., Stanford SAIL 2025) found modern LLMs can reliably memorize and regurgitate training data. Block at the input layer — post-incident cleanup is not a recovery strategy.

## Contradictions & Debates

- Block hooks can produce false positives that disrupt legitimate workflows
- The $30K API key incident raises the question: should block hooks be the default for security-critical rules rather than a progressive escalation?

## Related Concepts

- [[agents-md-pattern]] — CLAUDE.md as a guardrail mechanism
- [[three-tier-boundaries]] — the Always/Ask/Never constraint system
- [[mcp-security]] — security threats that guardrails defend against
- [[risk-management]] — broader safeguards for autonomous agents
- [[quality-gates]] — verification checkpoints in the development pipeline
- [[harness-engineering]] — guardrails as the enforcement layer of the harness

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — primary source, defines the hierarchy and documents the $30K incident
- [[agent-harness-engineering]] — hooks & enforcement as a core harness component
