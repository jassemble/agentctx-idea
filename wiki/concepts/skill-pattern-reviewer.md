---
title: "Skill Pattern: Reviewer"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "quality-gates"
---

# Skill Pattern: Reviewer

**Category**: methodology
**Introduced in**: [[5-agent-skill-design-patterns]]

## Definition

The Reviewer pattern separates *what to check* from *how to check it* in an [[agent-skills-pattern]] skill. Rather than embedding every code smell or security rule into a system prompt, the pattern stores a modular rubric in `references/review-checklist.md`. The agent loads this checklist, methodically scores submissions, and groups findings by severity (error, warning, info).

The key insight is **rubric swappability**: swap a Python style checklist for an OWASP security checklist and you get a completely different specialized audit using the exact same skill infrastructure.

## How It Works

1. Load review criteria from `references/review-checklist.md`
2. Read and understand the submitted code's purpose before critiquing
3. Apply each rule from the checklist, noting violations with:
   - Line number or approximate location
   - Severity classification (error/warning/info)
   - Explanation of *why* it's a problem
   - Specific fix with corrected code
4. Produce structured review: Summary → Findings (by severity) → Score → Top 3 Recommendations

## Current Understanding

The Reviewer pattern formalizes what [[quality-gates]] describes at the pipeline level: automated verification steps that catch issues before human review. The Reviewer is the skill-level implementation of a quality gate — modular, swappable, and severity-aware.

The web quality skills in [[web-quality-skills-repo]] are implicitly Reviewer-shaped: each skill checks code against a domain-specific rubric (Lighthouse audits, WCAG criteria, SEO rules) and reports findings. The [[verification-bottleneck]] — that verification is the bottleneck, not generation — makes the Reviewer pattern especially valuable: it automates the verification step that human reviewers can't scale.

## Contradictions & Debates

- **Checklist completeness vs. context**: A rubric can only catch what it explicitly lists. Novel code smells or domain-specific issues may slip through if the checklist doesn't cover them. This is the same tension noted in [[machine-verifiable-criteria]] — not everything can be reduced to boolean checks.

## Related Concepts

- [[agent-skills-pattern]] — parent pattern; Reviewer is one of five content design strategies
- [[quality-gates]] — Reviewer is the skill-level implementation of quality gates
- [[verification-bottleneck]] — Reviewer automates the verification step that constrains throughput
- [[machine-verifiable-criteria]] — rubric items are machine-verifiable boolean checks
- [[skill-pattern-pipeline]] — composable: Pipeline can include Reviewer as a final quality step

## Sources

- [[5-agent-skill-design-patterns]] — introduces as Pattern 3, separates what-to-check from how-to-check
