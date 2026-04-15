---
title: "Stop Using /init for AGENTS.md"
type: article
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agents-md"
  - "context-engineering"
  - "research"
---

# Stop Using /init for AGENTS.md

**Type**: article
**Date**: 2026-02-23
**Ingested**: 2026-04-15
**Path**: `raw/articles/Stop Using init for AGENTS.md`

## Summary

Osmani argues that auto-generated AGENTS.md files (via `/init`) hurt agent performance and inflate costs by 20%+ because they duplicate information agents can already discover by reading the repo. He cites two 2026 research papers: Lulla et al. (ICSE JAWs) found human-authored AGENTS.md reduced runtime 28.64% and token consumption 16.58%; ETH Zurich found LLM-generated files reduced task success 2-3% while increasing cost 20%+, but developer-written files improved success ~4% (also at higher cost). The key insight: auto-generated content isn't useless — it's redundant. The ETH Zurich study showed LLM-generated files improved performance 2.7% when all other documentation was stripped. Osmani also identifies the "pink elephant problem" (anchoring bias from irrelevant context), advocates for a three-layer architecture (protocol file + focused persona files + maintenance subagent), and treats AGENTS.md as a "living list of codebase smells you haven't fixed yet" rather than permanent configuration.

## Key Claims

- [ ] Auto-generated AGENTS.md files hurt agent performance (~2-3% success decrease) and inflate costs 20%+
- [ ] Human-authored AGENTS.md reduces runtime 28.64% and token consumption 16.58% (Lulla et al.)
- [ ] Auto-generated content is redundant, not useless — it helps when no other documentation exists
- [ ] The "pink elephant problem": mentioning tRPC biases the agent toward it even if only used in legacy code
- [ ] What earns a line: non-discoverable, operationally significant, impossible to guess by convention
- [ ] AGENTS.md should be a living document of friction you haven't fixed yet — add lines, fix the underlying issue, delete the line
- [ ] The ACE framework (Agentic Context Engineering) outperformed static approaches by 12.3%
- [ ] Arize AI's automated prompt optimization improved accuracy 5.19% (cross-repo) and 10.87% (in-repo)
- [ ] A monolithic AGENTS.md is structurally insufficient — need hierarchy at directory/module level
- [ ] Documentation rots: real-world AGENTS.md files untouched for months perform worse than fresh ones

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`
- [[lulla-et-al]] → `wiki/entities/lulla-et-al.md`
- [[eth-zurich-study]] → `wiki/entities/eth-zurich-study.md`
- [[arize-ai]] → `wiki/entities/arize-ai.md`

## Concepts

- [[agents-md-pattern]] → `wiki/concepts/agents-md-pattern.md`
- [[context-engineering]] → `wiki/concepts/context-engineering.md`
- [[pink-elephant-problem]] → `wiki/concepts/pink-elephant-problem.md`
- [[ace-framework]] → `wiki/concepts/ace-framework.md`
- [[agents-md-hierarchy]] → `wiki/concepts/agents-md-hierarchy.md`
- [[curse-of-instructions]] → `wiki/concepts/curse-of-instructions.md`

## Notes & Context

This is the most research-grounded source in the wiki on AGENTS.md effectiveness, providing empirical data for what was previously anecdotal. The "pink elephant problem" connects to [[curse-of-instructions]] and [[context-bloat]] — every line in AGENTS.md competes with the actual task for attention. The ACE framework's 12.3% improvement over static approaches validates the [[context-engineering]] thesis that context must be dynamic, not monolithic. The article's "living list of smells" reframing connects to [[compound-learning]] — AGENTS.md isn't permanent knowledge, it's a diagnostic that should shrink as the codebase improves.
