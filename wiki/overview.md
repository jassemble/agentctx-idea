# Wiki Overview

*Last updated: 2026-04-15*

## State

The wiki has 11 sources ingested — seven articles, two GitHub repositories, and supporting research — covering autonomous coding agent architectures, multi-agent orchestration, human cognitive factors, documentation optimization for AI, AGENTS.md best practices, spec-driven development, and the terminology debate around agentic engineering. Key themes: loop design, memory persistence, specification quality, autonomy/oversight tension, context engineering, human cognitive limits, agent skills, AEO, and the 70% problem.

## Active Topics

1. **Autonomous Coding Agents** — Ralph Wiggum loops, AGENTS.md persistence, QA validation, planner-worker scaling, risk management, machine-verifiable criteria, task explosion
2. **Compound Learning Systems** — Philosophy of compounding improvement, Compound Engineering methodology, memory persistence channels, factory model retro step
3. **Autonomy vs. Oversight** — Tension between full agent autonomy and human-in-the-loop skepticism (Willison), quality gates as resolution
4. **Spec-Driven Development** — Four-phase gated workflow (Specify, Plan, Tasks, Implement), AI-generated specs, GitHub Spec Kit
5. **Context Engineering** — Managing AI context through summaries, modular prompts, RAG, subagent delegation, ACE framework, token economics
6. **Agent Skills Pattern** — Encoding domain expertise as portable, trigger-activated agent instructions
7. **Core Web Vitals** — LCP, INP, CLS optimization with machine-verifiable numeric thresholds
8. **Web Quality Engineering** — Performance budgets, SEO optimization, security best practices as structured agent knowledge
9. **Prompt Engineering** — Curse of instructions, three-tier boundaries, modular prompts, pink elephant problem
10. **Multi-Agent Orchestration** — Subagents, agent teams, conductor-to-orchestrator shift, orchestration tiers, quality gates, verification bottleneck
11. **Human Cognitive Factors** — Cognitive load of parallel agents, ambient anxiety tax, comprehension debt, knowledge paradox, 70% problem
12. **Agentic Engineering vs. Vibe Coding** — Terminology distinction, skill atrophy, demo-quality trap
13. **Agentic Engine Optimization (AEO)** — Documentation for AI consumers, llms.txt, token economics, skill.md capability signaling
14. **AGENTS.md Research** — Auto-generated vs. human-authored, pink elephant problem, hierarchy proposal, ACE framework

## Recent Ingests

1. [[the-70-percent-problem]] — Osmani's field guide to AI-assisted coding's fundamental limitation (2024-12-05)
2. [[agentic-engineering]] — Osmani proposes "agentic engineering" as the professional term (2026-02-04)
3. [[claude-code-swarms]] — Agent teams feature launch, subagents vs. teams comparison (2026-02-05)
4. [[stop-using-init-for-agents-md]] — Research showing auto-generated AGENTS.md hurts performance (2026-02-23)
5. [[code-agent-orchestra]] — Comprehensive multi-agent orchestration patterns from O'Reilly talk (2026-03-26)
6. [[parallel-agent-limit]] — Human cognitive costs of running multiple agents in parallel (2026-04-07)
7. [[agentic-engine-optimization]] — AEO: documentation optimization for AI coding agents (2026-04-11)
8. [[spec-writing-for-ai-agents]] — Osmani's five-principle framework for writing specs for AI coding agents (2026-04-15)
9. [[self-improving-coding-agents]] — Osmani's comprehensive guide to autonomous coding agent loops (2026-04-15)
10. [[compound-product-repo]] — Carson's open-source three-phase implementation (2026-04-15)
11. [[web-quality-skills-repo]] — Osmani's Agent Skills collection encoding Lighthouse/WCAG/SEO expertise (2026-04-15)

## Entity Pages (18)

- [[addy-osmani]] — Article author, developer advocate at Google, creator of web-quality-skills, proposed "agentic engineering" and AEO terminology
- [[andrej-karpathy]] — Coined "vibe coding," suggested "agentic engineering," "English as programming language"
- [[ryan-carson]] — Creator of the Ralph loop, Compound Product author
- [[geoffrey-huntley]] — Popularized the Ralph Wiggum technique naming
- [[eric-ma]] — Real-time AGENTS.md feedback and MCP server
- [[simon-willison]] — "Lead by example" testing philosophy, skeptical of full autonomy, proposed "vibe engineering"
- [[cursor]] — AI code editor, experimented with hundreds of concurrent agents
- [[wilson-lin]] — Cursor engineer, planner-worker model
- [[kieran-klaassen]] — Compound Engineering methodology originator
- [[agent-skills-spec]] — Specification for portable, trigger-activated agent skill files
- [[baptiste-studer]] — Developer, "Vague prompts mean wrong results"
- [[steve-yegge]] — Eight levels of AI-assisted coding evolution
- [[lenny-rachitsky]] — Podcaster, hosted Willison conversation on cognitive costs
- [[cisco-devnet]] — Early AGENTS.md adopter, 193K-token API doc case study
- [[lulla-et-al]] — ICSE JAWs 2026 research on AGENTS.md efficiency
- [[eth-zurich-study]] — Gloaguen et al. research on LLM-generated vs. human-authored context files
- [[arize-ai]] — Automated prompt optimization research for CLAUDE.md
- [[compound-engineering-plugin]] — Every's Claude Code plugin for plan → work → review → compound cycle

## Concept Pages (38)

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
- [[knowledge-paradox]] — AI helps experienced developers more than beginners
- [[seventy-percent-problem]] — Non-engineers hit a wall at 70% completion
- [[demo-quality-trap]] — Impressive demos that collapse under real use
- [[agentic-engineering]] — Disciplined agent-assisted development with human oversight
- [[vibe-coding]] — Prompt-accept-don't-review style of AI programming
- [[skill-atrophy]] — Risk of losing fundamentals by over-relying on AI
- [[agentic-engine-optimization]] — Documentation optimization for AI consumers (AEO)
- [[llms-txt]] — Sitemap for AI agents
- [[token-economics]] — Token count as first-class documentation metric
- [[cognitive-load-of-parallel-agents]] — Three-fold human cost of parallel agents
- [[ambient-anxiety-tax]] — Background vigilance cost of parallel agents
- [[comprehension-debt]] — Knowledge gap from agents generating faster than humans understand
- [[conductor-to-orchestrator-shift]] — From single synchronous agent to multi-agent async coordination
- [[subagent-pattern]] — Simplest multi-agent pattern: focused delegation
- [[agent-teams]] — Claude Code's true parallel execution with coordination
- [[orchestration-tiers]] — Three-tier tool landscape (in-process, local, cloud)
- [[quality-gates]] — Plan approval, hooks, and compound learning as verification
- [[factory-model]] — Six-step production line for agentic development
- [[verification-bottleneck]] — Verification is the bottleneck, not generation
- [[pink-elephant-problem]] — Anchoring bias from irrelevant AGENTS.md content
- [[ace-framework]] — Agentic Context Engineering: dynamic context outperforms static by 12.3%
- [[agents-md-hierarchy]] — Three-layer AGENTS.md architecture proposal

## Source Pages (11)

- [[the-70-percent-problem]] — Osmani's field guide to the 70% problem and knowledge paradox (2024-12-05)
- [[agentic-engineering]] — Proposes "agentic engineering" terminology (2026-02-04)
- [[claude-code-swarms]] — Agent teams feature launch (2026-02-05)
- [[stop-using-init-for-agents-md]] — Research on AGENTS.md effectiveness (2026-02-23)
- [[code-agent-orchestra]] — Multi-agent orchestration patterns (2026-03-26)
- [[parallel-agent-limit]] — Human cognitive costs of parallel agents (2026-04-07)
- [[agentic-engine-optimization]] — AEO for documentation (2026-04-11)
- [[spec-writing-for-ai-agents]] — Five-principle spec framework (2026-04-15)
- [[self-improving-coding-agents]] — Comprehensive autonomous agent loop guide (2026-04-15)
- [[compound-product-repo]] — Three-phase pipeline implementation (2026-04-15)
- [[web-quality-skills-repo]] — Agent Skills for web quality (2026-04-15)

## Contradictions Flagged

- [[simon-willison]] vs. [[self-improving-coding-agents]]: Willison advocates human-in-the-loop; article presents autonomous loops as production-ready. Resolution: [[autonomous-vs-oversight]] as a debate page, [[compound-product-repo]] resolves via PR-based oversight.
- [[web-accessibility]] internal tension: Lighthouse Accessibility 100 target vs. reality that automated tools miss significant a11y issues. Manual testing with screen readers remains essential.
- **Vibe coding vs. engineering**: [[spec-writing-for-ai-agents]] identifies AI prototyping without specs as risky, while other sources celebrate open-ended coding. [[agentic-engineering]] formalizes the distinction with terminology.
- **AGENTS.md paradox**: [[stop-using-init-for-agents-md]] shows LLM-generated AGENTS.md hurts performance (ETH Zurich: -2-3% success, +20% cost) while human-authored helps (~4% improvement). [[lulla-et-al]] shows human-authored files reduce runtime 28.64%. The resolution: content matters more than presence.
- **Osmani's dual stance**: [[the-70-percent-problem]] warns about AI limitations and the knowledge paradox, while other sources ([[code-agent-orchestra]], [[claude-code-swarms]]) celebrate multi-agent capabilities. [[agentic-engineering]] resolves: celebrate the capability, but with discipline and oversight.

## Open Questions

- How does machine-verifiability translate outside coding? (Can research questions have boolean evaluation criteria?)
- What happens when the compound pipeline encounters contradictory sources?
- How do we evaluate whether a wiki is actually getting better vs. just getting bigger?
- How do Agent Skills handle ambiguity when trigger phrases overlap across skills?
- Can the agent-skills-pattern generalize to non-web domains (data engineering, DevOps, legal compliance)?
- How do three-tier boundaries scale as the number of constraints grows?
- Will the AGENTS.md hierarchy proposal be adopted by major coding agents?
- How will the verification bottleneck evolve as automated testing improves?
- Does the knowledge paradox diminish as AI tools become better teachers?
