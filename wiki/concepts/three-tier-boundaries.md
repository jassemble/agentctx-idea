---
title: "Three-Tier Boundaries"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "prompt-engineering"
  - "ai-safety"
  - "constraint-system"
---

# Three-Tier Boundaries

**Category**: methodology
**Introduced in**: [[spec-writing-for-ai-agents]]

## Definition

A constraint system for AI agent behavior organized into three categories: **Always** (non-negotiable practices the agent must follow unconditionally), **Ask First** (actions requiring human approval before execution), and **Never** (hard boundaries the agent must not cross). This tiered approach is more effective than flat lists of do's and don'ts because it provides structural context that helps the model categorize and prioritize constraints.

## Current Understanding

Based on analysis of 2,500+ agent configuration files from GitHub, the three-tier boundary pattern emerged as a common and effective practice:

**Always:**
- Write tests for new functionality
- Use TypeScript types
- Follow existing code style
- Never commit secrets

**Ask First:**
- Change database schema
- Add new external dependencies
- Modify authentication logic
- Restructure project architecture

**Never:**
- Commit secrets or credentials
- Delete production data
- Bypass authentication
- Modify security-critical code without review

The single most common helpful constraint was "Never commit secrets" — appearing in the most effective AGENTS.md files.

## Why Three Tiers Work Better Than Flat Lists

1. **Cognitive grouping**: The categories give the model a structural signal for urgency — "Never" items are hard constraints, "Always" items are defaults, "Ask" items are decision points requiring escalation
2. **Parseable**: Agents can more reliably classify new situations into one of three buckets than navigate an arbitrary list of rules
3. **Scalable**: New constraints can be added to the appropriate tier without reorganizing existing ones
4. **Maps to [[curse-of-instructions]]**: By categorizing constraints, the total cognitive load per tier is lower than an undifferentiated list of the same length

## Relationship to Other Patterns

- Three-tier boundaries are a structured instance of [[three-tier-boundaries]] applied directly to [[machine-verifiable-criteria]] — the tiered format is itself machine-verifiable
- "Never" items are the most machine-verifiable: "did the agent commit any secrets?" "does the diff include credential files?"
- "Always" items connect to [[machine-verifiable-criteria]]: "does every new function have tests?" "are there type annotations?"

## Contradictions & Debates

- **Where to draw the line?**: The boundary between "Ask First" and "Never" is context-dependent. What one team delegates as "Always" (e.g., adding dependencies), another may gate as "Ask First." There is no universal mapping — the tiers must be tuned per team and project phase.
- **Compliance vs. creativity**: Over-categorizing into "Always" can stifle agent problem-solving. The [[risk-management]] literature suggests finding the minimum set of hard constraints needed, then letting the agent optimize within those boundaries.

## Related Concepts

- [[curse-of-instructions]] — categorization reduces per-instruction degradation
- [[machine-verifiable-criteria]] — tier boundaries should be mechanically checkable
- [[risk-management]] — three-tier boundaries are a concrete risk management technique
- [[spec-writing-for-ai-agents]] — the study that identified this as a common effective practice
- [[autonomous-vs-oversight]] — three-tier boundaries are a practical answer to the autonomy vs. oversight question

## Sources

- [[spec-writing-for-ai-agents]] — analysis of 2,500+ GitHub agent configs identified three-tier boundaries as a common effective practice
