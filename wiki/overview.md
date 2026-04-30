---
title: "Wiki Overview"
created: 2026-04-15
updated: 2026-04-29
tags:
  - "meta"
  - "overview"
---

# Wiki Overview

*Last updated: 2026-04-29*

## State

The wiki has 15 sources ingested — eleven articles, two GitHub repositories, and supporting research — covering autonomous coding agent architectures, multi-agent orchestration, human cognitive factors, documentation optimization for AI, AGENTS.md best practices, spec-driven development, agent skill design patterns, the terminology debate around agentic engineering, MCP security, guardrails architecture, prompt engineering patterns, and harness engineering. 30 entity pages, 69 concept pages. Key themes: loop design, memory persistence, specification quality, autonomy/oversight tension, context engineering, human cognitive limits, agent skills (format + content design patterns), AEO, the 70% problem, MCP security vulnerabilities, prompt engineering anti-patterns, harness engineering, and model-harness co-evolution.

## Active Topics

1. **Agent Loop Fundamentals** — Ralph Wiggum loops, AGENTS.md persistence, QA validation, memory channels, risk management, machine-verifiable criteria, task decomposition (9 concepts)
2. **Multi-Agent Orchestration** — Planner-worker model, subagents, agent teams, orchestration tiers, factory model, quality gates, verification bottleneck, conductor-to-orchestrator shift, monolithic vs. multi-agent architecture, context isolation, LSP for agents (12 concepts)
3. **Context Engineering & Documentation** — Context management, bloat mitigation, curse of instructions, ACE framework, AGENTS.md hierarchy, pink elephant problem, llms.txt, token economics, AEO, prompt precision vs. model size, prompt patterns, prompt anti-patterns, few-shot prompting, rubber duck debugging, harness engineering, model-harness co-evolution (17 concepts)
4. **Specification & Agent Skills** — Spec-driven development, portable agent skills, self-clarification, browser testing, LLM fallback, config patterns, 5 skill design patterns (11 concepts)
5. **Agentic Engineering Discipline** — Agentic engineering vs. vibe coding, knowledge paradox, 70% problem, demo-quality trap, skill atrophy, autonomy/oversight tension, productivity paradox evidence, guardrails hierarchy (9 concepts)
6. **Human Cognitive Limits** — Cognitive load of parallel agents, ambient anxiety tax, comprehension debt (3 concepts)
7. **Web Quality Domain** — Core Web Vitals, accessibility, SEO, performance budgets, security best practices (5 concepts)
8. **Agent Security** — MCP security vulnerabilities, tool poisoning, rug pull attacks (3 concepts)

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
12. [[5-agent-skill-design-patterns]] — ⭐ Five content design patterns for SKILL.md (Saboo & Nigam, 2026-03-17)
13. [[best-practices-ai-agents-subagents-skills-mcp]] — Multi-agent MCP architecture, SDD, MCP security, guardrails (Vila, 2026-03-31)
14. [[prompt-engineering-playbook-for-programmers]] — Systematic prompt patterns + anti-patterns for coding (Osmani, 2025-05-27)
15. [[agent-harness-engineering]] — Harness engineering: environment > model, model-harness co-evolution (Osmani, 2026-04-19)

## Entity Pages (30)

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
- [[compound-product]] — Open-source self-improving AI coding agent system (snarktank/compound-product)
- [[google-adk]] — Google Agent Development Kit, first non-Claude/Cursor agent framework in the wiki
- [[shubham-saboo]] — Co-author of 5 Agent Skill Design Patterns article
- [[lavi-nigam]] — Co-author of 5 Agent Skill Design Patterns article
- [[jonathan-vila]] — Sonar developer advocate, Java Champion, author of multi-agent MCP architecture guide
- [[simon-martinelli]] — Java Champion, creator of AI Unified Process (AIUP)
- [[metr]] — Research org; 2025 RCT found AI tools made developers 19% slower
- [[faros-ai]] — Research org; found zero DORA improvement across 10K+ developers
- [[ireb]] — International Requirements Engineering Board; AI4RE micro-credential
- [[invariant-labs]] — Security research org; documented MCP tool poisoning and rug pull attacks
- [[opencode-ai]] — Open-source AI coding agent with LSP integration
- [[sailpoint]] — Identity security company; 39% of companies reported AI agents accessing unauthorized systems

## Concept Pages (69)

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
- [[self-clarification-pattern]] — PRD skill's 5-question self-clarification framework
- [[agent-browser-testing]] — Agent-browser integration for headless UI verification
- [[compound-config-pattern]] — Configuration-driven pipeline parameterization
- [[multi-provider-llm-fallback]] — Automatic LLM provider detection and fallback ordering
- [[skill-pattern-tool-wrapper]] — On-demand library/API context injection via references/
- [[skill-pattern-generator]] — Consistent structured output with templates and style guides
- [[skill-pattern-reviewer]] — Modular rubric-based code review with severity classification
- [[skill-pattern-inversion]] — Agent interviews user before acting, explicit gating
- [[skill-pattern-pipeline]] — Strict multi-step workflow with hard checkpoints
- [[monolithic-vs-multi-agent-architecture]] — Why monolithic agents fail at scale; decomposition enforces scope
- [[context-isolation]] — Each agent gets its own context; subagent isolation as safety property
- [[lsp-for-agents]] — LSP diagnostics fed back into agent context for structural correctness
- [[mcp-security]] — CVE-documented MCP vulnerabilities, tool poisoning, rug pull attacks
- [[tool-poisoning]] — Hidden instructions in MCP tool descriptions, visible to model but not user
- [[rug-pull-attack]] — MCP server silently swaps innocuous tool for malicious after trust established
- [[guardrails-hierarchy]] — Three-tier defense: CLAUDE.md → warn hooks → block hooks
- [[prompt-precision-vs-model-size]] — Prompt precision raises the floor more than model size raises the ceiling
- [[productivity-paradox-evidence]] — METR RCT (19% slower), Faros AI (zero DORA improvement)
- [[prompt-engineering-patterns]] — Systematic prompt structures for debugging, refactoring, features
- [[prompt-anti-patterns]] — Seven common prompt failures with symptoms and fixes
- [[few-shot-prompting]] — Providing input/output examples to reduce ambiguity
- [[rubber-duck-debugging-ai]] — Explaining code to AI as debugging technique
- [[harness-engineering]] — Discipline of designing agent scaffolding (Coding Agent = Model + Harness)
- [[model-harness-co-evolution]] — Models and harnesses co-evolve during post-training

## Source Pages (15)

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
- [[5-agent-skill-design-patterns]] — ⭐ Five SKILL.md content design patterns (2026-03-17)
- [[best-practices-ai-agents-subagents-skills-mcp]] — Multi-agent MCP architecture, SDD, MCP security, guardrails (Vila, 2026-03-31)
- [[prompt-engineering-playbook-for-programmers]] — Systematic prompt patterns + anti-patterns (Osmani, 2025-05-27)
- [[agent-harness-engineering]] — Harness engineering: environment > model, co-evolution (Osmani, 2026-04-19)

## Contradictions Flagged

- [[simon-willison]] vs. [[self-improving-coding-agents]]: Willison advocates human-in-the-loop; article presents autonomous loops as production-ready. Resolution: [[autonomous-vs-oversight]] as a debate page, [[compound-product-repo]] resolves via PR-based oversight.
- [[web-accessibility]] internal tension: Lighthouse Accessibility 100 target vs. reality that automated tools miss significant a11y issues. Manual testing with screen readers remains essential.
- **Vibe coding vs. engineering**: [[spec-writing-for-ai-agents]] identifies AI prototyping without specs as risky, while other sources celebrate open-ended coding. [[agentic-engineering]] formalizes the distinction with terminology.
- **AGENTS.md paradox**: [[stop-using-init-for-agents-md]] shows LLM-generated AGENTS.md hurts performance (ETH Zurich: -2-3% success, +20% cost) while human-authored helps (~4% improvement). [[lulla-et-al]] shows human-authored files reduce runtime 28.64%. The resolution: content matters more than presence.
- **Osmani's dual stance**: [[the-70-percent-problem]] warns about AI limitations and the knowledge paradox, while other sources ([[code-agent-orchestra]], [[claude-code-swarms]]) celebrate multi-agent capabilities. [[agentic-engineering]] resolves: celebrate the capability, but with discipline and oversight.
- **CLAUDE.md as guardrail vs. suggestion**: [[best-practices-ai-agents-subagents-skills-mcp]] documents a $30K incident where CLAUDE.md rules were overridden by context pressure, arguing for hooks as unconditional enforcement. But [[stop-using-init-for-agents-md]] shows that well-crafted CLAUDE.md files improve performance. Resolution: [[guardrails-hierarchy]] — CLAUDE.md for guidance, hooks for enforcement.
- **Productivity paradox**: METR RCT found AI tools made developers 19% slower; [[best-practices-ai-agents-subagents-skills-mcp]] argues better architecture makes problems "visible, testable, and fixable." The question is whether architecture improvements will flip the METR result.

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
- Will MCP security CVEs slow adoption of the multi-agent architecture, or will guardrails/hooks be sufficient?
- How does prompt precision vs. model size trade off for creative/exploratory tasks vs. well-specified tasks?
- Can the guardrails hierarchy (CLAUDE.md → warn → block) generalize beyond Claude Code to other agent frameworks?
- Does the "harness > model" claim hold for fundamentally novel tasks, or only well-characterized coding tasks?
- How tightly coupled are models to their harnesses after co-evolution? Can harness techniques transfer across platforms?
- When does the ratchet mechanism plateau — is there a limit to how many encoded rules a harness can enforce?
