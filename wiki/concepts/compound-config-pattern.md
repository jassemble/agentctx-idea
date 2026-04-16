---
title: "Compound Config Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "configuration"
  - "parameterization"
  - "autonomous-coding"
  - "tool-agnostic"
---

# Compound Config Pattern

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

A configuration-driven architecture in which the entire autonomous coding pipeline is parameterized through a single JSON file (`compound.config.json`). The config file declaratively specifies the AI tool to use, directory paths, quality check commands, iteration limits, and branch naming conventions — making the pipeline adaptable to different projects, languages, and AI coding agents without modifying any scripts.

## Current Understanding

The `compound.config.json` file contains the following fields:

- **`tool`** — Which AI coding agent to invoke (`"amp"` or `"claude"`). This single field switches the pipeline between Amp CLI and Claude Code, including their respective permission flags (`--dangerously-allow-all` for Amp, `--dangerously-skip-permissions` for Claude Code).
- **`reportsDir`** — Path to the directory containing daily report markdown files that the analysis phase reads from.
- **`outputDir`** — Path where pipeline artifacts (`prd.json`, `progress.txt`) are written.
- **`qualityChecks`** — An array of shell commands (e.g., `["npm run typecheck", "npm test"]`) that must all pass before a task is considered complete. This array is language- and framework-agnostic; projects can specify `cargo check`, `go build`, or any other validation command.
- **`maxIterations`** — Upper bound on execution loop iterations, functioning as a safety valve against runaway autonomous execution.
- **`branchPrefix`** — Prefix for git branches created by the pipeline (default: `"compound/"`).
- **`analyzeCommand`** — (Optional) Overrides the default `analyze-report.sh` with a custom analysis script, enabling teams to plug in their own report-to-priority logic.

The pattern's core insight is that a single config file turns an opinionated pipeline into a portable framework. The same scripts work for a TypeScript frontend project with `npm test` checks and a Rust backend with `cargo check` — only the config differs. This also means the config file becomes the primary customization surface: rather than forking or modifying pipeline scripts, teams adapt the pipeline by editing one JSON file.

The config is read by both `auto-compound.sh` (the orchestrator) and `loop.sh` (the execution loop), ensuring consistent behavior across all phases. The `AGENTS.md` installation guide explicitly lists config customization as a post-install step, reinforcing that the config is the intended extension point.

## Contradictions & Debates

> _None identified yet._

## Related Concepts

- [[compound-pipeline]] — The multi-phase pipeline that this config parameterizes
- [[compound-product-repo]] — The open-source project implementing this pattern
- [[quality-gates]] — The `qualityChecks` array is the config-level expression of quality gates

## Sources

- [[compound-product-repo]] — Primary source; config schema defined in README and AGENTS.md
