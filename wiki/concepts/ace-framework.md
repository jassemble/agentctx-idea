---
title: "ACE Framework"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "context-engineering"
  - "research"
---

# ACE Framework

**Category**: methodology
**Introduced in**: [[stop-using-init-for-agents-md]]

## Definition

The Agentic Context Engineering framework (ICLR 2026) treats context as an evolving playbook that adapts through a generator/reflector/curator pipeline, rather than a static file. Outperformed static approaches on agent benchmarks by 12.3%.

## Current Understanding

Referenced in [[stop-using-init-for-agents-md]] as empirical evidence that dynamic, adaptive context outperforms monolithic static files. The three-stage pipeline:
1. **Generator** — creates initial context for a task
2. **Reflector** — evaluates context effectiveness and identifies gaps
3. **Curator** — refines and maintains the context over time

This validates the [[context-engineering]] thesis that context must be dynamic, not monolithic. The 12.3% improvement over static approaches suggests significant gains from treating context as a first-class, adaptive system rather than a configuration file.

The framework also connects to the [[agents-md-hierarchy]] proposal — both argue for selective, task-scoped context loading rather than one-size-fits-all files.

## Contradictions & Debates

- The framework is research-stage; production implementations are still emerging
- The 12.3% improvement is on benchmarks; real-world gains may differ

## Related Concepts

- [[context-engineering]] — the broader discipline ACE operationalizes
- [[agents-md-hierarchy]] — the practical architecture that applies ACE principles
- [[curse-of-instructions]] — the problem ACE addresses
- [[pink-elephant-problem]] — the anchoring effect ACE avoids through dynamic context

## Sources

- [[stop-using-init-for-agents-md]] — references the ICLR 2026 paper
