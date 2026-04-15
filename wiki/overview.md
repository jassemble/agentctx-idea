# Wiki Overview

*Last updated: 2026-04-15*

## State

The wiki has 4 sources ingested — three articles and two GitHub repositories — covering autonomous coding agent architectures, web quality engineering, and spec-driven development. Key themes: loop design, memory persistence, specification quality, autonomy/oversight tension, context engineering, and the encoding of domain expertise as agent-consumable skills.

## Active Topics

1. **Autonomous Coding Agents** — Ralph Wiggum loops, AGENTS.md persistence, QA validation, planner-worker scaling, risk management, machine-verifiable criteria, task explosion
2. **Compound Learning Systems** — Philosophy of compounding improvement, Compound Engineering methodology, memory persistence channels
3. **Autonomy vs. Oversight** — Tension between full agent autonomy (with PR gates) and human-in-the-loop skepticism (Willison)
4. **Spec-Driven Development** — Four-phase gated workflow (Specify, Plan, Tasks, Implement), AI-generated specs, GitHub Spec Kit
5. **Context Engineering** — Managing AI context through summaries, modular prompts, RAG, subagent delegation
6. **Agent Skills Pattern** — Encoding domain expertise as portable, trigger-activated agent instructions
7. **Core Web Vitals** — LCP, INP, CLS optimization with machine-verifiable numeric thresholds
8. **Web Accessibility** — WCAG 2.2 compliance, POUR principles, new criteria in 2.2 vs 2.1
9. **Web Quality Engineering** — Performance budgets, SEO optimization, security best practices as structured agent knowledge
10. **Prompt Engineering** — Curse of instructions, three-tier boundaries, modular prompts

## Recent Ingests

1. [[spec-writing-for-ai-agents]] — Osmani's five-principle framework for writing specs for AI coding agents (2026-04-15)
2. [[self-improving-coding-agents]] — Osmani's comprehensive guide to autonomous coding agent loops (2026-04-15)
3. [[compound-product-repo]] — Carson's open-source three-phase implementation (2026-04-15)
4. [[web-quality-skills-repo]] — Osmani's Agent Skills collection encoding Lighthouse/WCAG/SEO expertise (2026-04-15)

## Entity Pages (10)

- [[addy-osmani]] — Article author, developer advocate at Google, creator of web-quality-skills
- [[ryan-carson]] — Creator of the Ralph loop, Compound Product author
- [[geoffrey-huntley]] — Popularized the Ralph Wiggum technique naming
- [[eric-ma]] — Real-time AGENTS.md feedback and MCP server
- [[simon-willison]] — "Lead by example" testing philosophy, skeptical of full autonomy
- [[cursor]] — AI code editor, experimented with hundreds of concurrent agents
- [[wilson-lin]] — Cursor engineer, planner-worker model
- [[kieran-klaassen]] — Compound Engineering methodology originator
- [[agent-skills-spec]] — Specification for portable, trigger-activated agent skill files
- [[baptiste-studer]] — Developer, "Vague prompts mean wrong results"

## Concept Pages (23)

- [[continuous-coding-loop]] — Core loop architecture
- [[agents-md-pattern]] — Persistent context files
- [[compound-learning]] — Philosophy of compounding improvement
- [[qa-validation-loops]] — Testing as a first-class citizen
- [[planner-worker-model]] — Hierarchical agent orchestration
- [[memory-persistence]] — Four channels of state retention
- [[context-bloat]] — Managing growing context
- [[periodic-refocusing]] — Combating drift in long-running loops
- [[risk-management]] — Safeguards for autonomous agents
- [[compound-pipeline]] — Three-phase architecture
- [[machine-verifiable-criteria]] — Boolean pass/fail acceptance criteria
- [[task-explosion-pattern]] — Granular task decomposition methodology
- [[autonomous-vs-oversight]] — Autonomy vs. human review tension
- [[core-web-vitals]] — LCP, INP, CLS optimization with numeric thresholds
- [[web-accessibility]] — WCAG 2.2 compliance, POUR principles
- [[seo-optimization]] — Technical and on-page SEO, structured data
- [[performance-budget]] — Quantitative resource constraints for web projects
- [[web-security-best-practices]] — HTTPS, CSP, input sanitization, dependency auditing
- [[agent-skills-pattern]] — Encoding domain expertise as portable agent-consumable skills
- [[context-engineering]] — Managing AI context through summaries, modular prompts, RAG
- [[spec-driven-development]] — Four-phase gated workflow for AI coding
- [[curse-of-instructions]] — LLM adherence drops as instruction count grows
- [[three-tier-boundaries]] — Always/Ask/Never constraint system for AI agents

## Source Pages (4)

- [[spec-writing-for-ai-agents]] — Fourth ingest (article, 2 new concepts: spec-driven-development, context-engineering)
- [[self-improving-coding-agents]] — First ingest (article)
- [[compound-product-repo]] — Second ingest (GitHub repository)
- [[web-quality-skills-repo]] — Third ingest (GitHub repository)

## Contradictions Flagged

- [[simon-willison]] vs. [[self-improving-coding-agents]]: Willison advocates human-in-the-loop; article presents autonomous loops as production-ready. Resolution: [[autonomous-vs-oversight]] as a debate page, [[compound-product-repo]] resolves via PR-based oversight.
- [[web-accessibility]] internal tension: Lighthouse Accessibility 100 target vs. reality that automated tools miss significant a11y issues. Manual testing with screen readers remains essential.
- **Vibe coding vs. engineering**: [[spec-writing-for-ai-agents]] identifies AI prototyping without specs as risky, while other sources celebrate open-ended coding. The spec-article frames specs as the bridge between prototyping and engineering.

## Open Questions

- How does machine-verifiability translate outside coding? (Can research questions have boolean evaluation criteria?)
- What happens when the compound pipeline encounters contradictory sources?
- How do we evaluate whether a wiki is actually getting better vs. just getting bigger?
- How do Agent Skills handle ambiguity when trigger phrases overlap across skills?
- Can the agent-skills-pattern generalize to non-web domains (data engineering, DevOps, legal compliance)?
- How do three-tier boundaries scale as the number of constraints grows?
