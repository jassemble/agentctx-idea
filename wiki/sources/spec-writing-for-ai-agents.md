---
title: "How to Write a Good Spec for AI Agents"
source: "https://addyo.substack.com/p/how-to-write-a-good-spec-for-ai-agents"
author:
  - "[[addy-osmani]]"
published: 2026-01-19
ingested: 2026-04-15
type: article
tags:
  - "spec-writing"
  - "ai-agents"
  - "prompt-engineering"
  - "spec-driven-development"
  - "context-engineering"
---

# How to Write a Good Spec for AI Agents

**Type**: article
**Date**: 2026-01-19
**Ingested**: 2026-04-15
**Path**: `raw/articles/How to write a good spec for AI agents.md`

## Summary

This article by Addy Osmani presents a five-principle framework for writing effective specifications for AI coding agents. The core thesis: specs should guide agents clearly without overwhelming them, and should evolve with the project through continuous iteration. The article draws on analysis of 2,500+ agent configuration files from GitHub, practical experience with Claude Code, Gemini CLI, and Cursor/parallel agents, and citations from Simon Willison, Anthropic engineers, and the GitHub Blog.

The five principles are: (1) start with high-level vision and have the AI draft the details, (2) structure the spec like a PRD/SRS with six core areas, (3) divide work into modular prompts rather than one large prompt, (4) build in self-checks, constraints, and human expertise via three-tier boundaries, (5) treat spec-writing as a continuous test-feedback-refine loop.

A significant portion covers spec-driven development (GitHub Spec Kit), the "curse of instructions" research finding, LLM-as-a-Judge patterns, conformance testing, and the tension between vibe coding and production engineering with AI.

## Key Claims

- LLMs experience "attention budget" degradation as context grows — 10 bullet points of rules causes the model to obey only the first few
- The most effective specs cover six core areas: commands, testing, project structure, code style, git workflow, boundaries (derived from 2,500+ GitHub agent files)
- Spec-driven development has four gated phases: Specify → Plan → Tasks → Implement. Don't proceed to coding until the spec is validated
- The "curse of instructions" is empirically validated — more instructions cause proportionally worse adherence per instruction
- Three-tier boundaries (Always / Ask first / Never) are more effective than flat lists of constraints
- "Never commit secrets" was the single most common helpful constraint in the GitHub study
- Spec files should be treated as "living, executable artifacts" committed to the repo, updating them as the project evolves
- Vibe coding is distinct from AI-assisted engineering — shipping AI prototype code to production without specs and tests is risky

## Entities Mentioned

- [[addy-osmani]] — author
- [[simon-willison]] — cited for "digital intern" metaphor, parallel coding agents, "house of cards" warning
- [[baptiste-studer]] — cited: "Vague prompts mean wrong results"

## Concepts

- [[spec-driven-development]] — four-phase gated workflow (Specify, Plan, Tasks, Implement)
- [[context-engineering]] — managing AI context through summaries, modular prompts, RAG
- [[curse-of-instructions]] — performance degradation when too many instructions are given simultaneously
- [[three-tier-boundaries]] — Always / Ask first / Never constraint system
- [[machine-verifiable-criteria]] — conformance tests, spec-derived test suites
- [[autonomous-vs-oversight]] — human review as the quality gate, "agent-as-digital-intern"

## Notes & Context

This source is chronologically the earliest (Jan 2026) but conceptually complements both prior ingests. It bridges the gap between [[continuous-coding-loop]] and [[compound-product-repo]] by explaining *how* to write the specs that the loop executes. The "curse of instructions" pattern explains *why* the [[task-explosion-pattern]] works — small, focused tasks avoid instruction overload. The three-tier boundaries map directly to the risk management patterns cataloged in [[risk-management]]. The Spec Kit workflow resembles the [[compound-pipeline]] but at the spec level rather than the code level.

The article also provides a concrete answer to one of the wiki's [[compound-learning]] questions: spec files themselves are "living documentation" that compounds — updating the spec as decisions are made means the next project or team inherits better specs.
