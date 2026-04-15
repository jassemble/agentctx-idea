---
title: "ETH Zurich Study (Gloaguen et al.)"
type: publication
created: 2026-04-15
updated: 2026-04-15
tags:
  - "research"
  - "agents-md"
---

# ETH Zurich Study (Gloaguen et al.)

**Type**: publication
**First mentioned in**: [[stop-using-init-for-agents-md]]

## Overview

A study out of ETH Zurich (Gloaguen et al.) that tested four agents across SWE-bench and a custom benchmark of repos with developer-authored context files. Key finding: LLM-generated context files reduced task success by 2-3% while increasing cost by over 20%. Developer-written files improved success by ~4% but also increased cost up to 19%. Crucially, when all documentation was stripped from repos, LLM-generated context files improved performance by 2.7% — proving the content isn't useless, just redundant. 100% of Sonnet 4.5's auto-generated files and 99% of GPT-5.2's contained codebase overviews.

## Timeline

- **2026-02-23**: First encountered in [[stop-using-init-for-agents-md]] — cited for the redundancy finding and cost analysis

## Related Concepts

- [[agents-md-pattern]] — their research is the most cited empirical evidence on AGENTS.md
- [[agents-md-hierarchy]] — their findings on redundancy support hierarchical, selective context loading
- [[pink-elephant-problem]] — their work validates that redundant context degrades performance

## Sources

- [[stop-using-init-for-agents-md]] — primary citation
- [[code-agent-orchestra]] — referenced for the "human-curated AGENTS.md only" pro-tip
