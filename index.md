# Wiki Index

*Last updated: 2026-04-15*

## Sources

- [[self-improving-coding-agents]] — Comprehensive guide to autonomous coding agent loops (Osmani, 2026-01-31)
- [[compound-product-repo]] — Open-source three-phase autonomous coding pipeline (Carson, 2026-01-15)
- [[web-quality-skills-repo]] — Agent Skills collection for web quality optimization (Osmani, 2026-04-15)
- [[spec-writing-for-ai-agents]] — Five-principle framework for writing specs for AI coding agents (Osmani, 2026-01-19)
- [[the-70-percent-problem]] — Field guide to AI-assisted coding's fundamental limitation and the knowledge paradox (Osmani, 2024-12-05)
- [[agentic-engineering]] — Proposes "agentic engineering" as the professional term for disciplined agent-assisted development (Osmani, 2026-02-04)
- [[agentic-engine-optimization]] — AEO: documentation optimization for AI coding agents, six-layer stack (Osmani, 2026-04-11)
- [[parallel-agent-limit]] — Human cognitive costs of running multiple AI agents in parallel (Osmani, 2026-04-07)
- [[code-agent-orchestra]] — Comprehensive multi-agent orchestration patterns from O'Reilly AI CodeCon (Osmani, 2026-03-26)
- [[stop-using-init-for-agents-md]] — Research showing auto-generated AGENTS.md hurts performance (Osmani, 2026-02-23)
- [[claude-code-swarms]] — Agent teams feature launch, subagents vs. teams comparison (Osmani, 2026-02-05)
- [[5-agent-skill-design-patterns]] — ⭐ Five SKILL.md content design patterns (Saboo & Nigam, 2026-03-17)

## Concepts (54)

### Agent Loop Fundamentals
- [[continuous-coding-loop]] — Ralph Wiggum technique: stateless iteration + fresh context per task
- [[agents-md-pattern]] — Persistent context files for cross-iteration memory
- [[compound-learning]] — Philosophy that recording learnings makes future improvements easier
- [[memory-persistence]] — Four channels: git history, progress logs, task state, agent knowledge
- [[periodic-refocusing]] — Restarting with fresh planning to combat drift in long-running loops
- [[qa-validation-loops]] — Automated testing and validation as first-class citizens in agent loops
- [[risk-management]] — Safeguards for autonomous agents: sandboxing, permission gates, emergency stops
- [[task-explosion-pattern]] — Decompose tasks into 8-15 granular items, one concern each
- [[machine-verifiable-criteria]] — Boolean pass/fail acceptance criteria, no subjective judgments

### Multi-Agent Orchestration
- [[planner-worker-model]] — Scaling through hierarchical agent orchestration (planner, worker, judge)
- [[subagent-pattern]] — Simplest multi-agent pattern: focused delegation with manual coordination
- [[agent-teams]] — Claude Code's true parallel execution with shared task list and peer messaging
- [[orchestration-tiers]] — Three-tier tool landscape: in-process, local orchestrators, cloud async
- [[factory-model]] — Six-step production line: Plan → Spawn → Monitor → Verify → Integrate → Retro
- [[compound-pipeline]] — Three-phase architecture: Analysis → Planning → Execution
- [[quality-gates]] — Plan approval, hooks, and AGENTS.md compound learning as verification
- [[verification-bottleneck]] — Verification is the bottleneck, not generation
- [[conductor-to-orchestrator-shift]] — From single synchronous agent to multi-agent async coordination

### Context Engineering & Documentation
- [[context-engineering]] — Managing AI context through summaries, modular prompts, RAG
- [[context-bloat]] — Managing and pruning context as the knowledge base grows
- [[curse-of-instructions]] — LLM adherence drops as instruction count grows
- [[three-tier-boundaries]] — Always/Ask/Never constraint system for AI agents
- [[ace-framework]] — Agentic Context Engineering: dynamic context outperforms static by 12.3%
- [[agents-md-hierarchy]] — Three-layer AGENTS.md architecture: protocol + persona files + maintenance subagent
- [[pink-elephant-problem]] — Anchoring bias from irrelevant content in AGENTS.md
- [[llms-txt]] — Sitemap for AI agents, analogous to sitemap.xml for search crawlers
- [[token-economics]] — Token count as first-class documentation metric
- [[agentic-engine-optimization]] — Documentation optimization for AI consumers (AEO), six-layer stack

### Specification & Agent Skills
- [[spec-driven-development]] — Four-phase gated workflow: Specify -> Plan -> Tasks -> Implement
- [[agent-skills-pattern]] — Encoding domain expertise as portable agent-consumable skills
- [[self-clarification-pattern]] — PRD skill's 5-question self-clarification framework (no user input needed)
- [[agent-browser-testing]] — Agent-browser integration for headless UI verification in autonomous loops
- [[multi-provider-llm-fallback]] — Automatic LLM provider detection and fallback ordering across providers
- [[compound-config-pattern]] — Configuration-driven pipeline parameterization via compound.config.json
- [[skill-pattern-tool-wrapper]] — On-demand library/API context injection via skill references/
- [[skill-pattern-generator]] — Consistent structured output with templates and style guides
- [[skill-pattern-reviewer]] — Modular rubric-based code review with severity classification
- [[skill-pattern-inversion]] — Agent interviews user before acting, explicit gating instructions
- [[skill-pattern-pipeline]] — Strict multi-step workflow with hard checkpoints and approval gates

### Agentic Engineering Discipline
- [[agentic-engineering]] — Disciplined agent-assisted development with human oversight (vs. vibe coding)
- [[vibe-coding]] — Prompt-accept-don't-review style of AI programming
- [[knowledge-paradox]] — AI helps experienced developers more than beginners
- [[seventy-percent-problem]] — Non-engineers hit a wall at ~70% completion with AI coding
- [[demo-quality-trap]] — Impressive AI demos that collapse under real-world use
- [[skill-atrophy]] — Risk of losing engineering fundamentals by over-relying on AI
- [[autonomous-vs-oversight]] — Tension between agent autonomy and human review gates

### Human Cognitive Limits
- [[cognitive-load-of-parallel-agents]] — Three-fold human cost: context switching, judgment calls, trust calibration
- [[ambient-anxiety-tax]] — Background vigilance cost of running multiple agents in parallel
- [[comprehension-debt]] — Knowledge gap when agents generate faster than humans understand

### Web Quality Domain
- [[core-web-vitals]] — LCP, INP, CLS optimization with numeric thresholds
- [[web-accessibility]] — WCAG 2.2 compliance, POUR principles, new 2.2 criteria
- [[seo-optimization]] — Technical and on-page SEO, structured data (JSON-LD)
- [[performance-budget]] — Quantitative resource constraints for web projects
- [[web-security-best-practices]] — HTTPS, CSP, input sanitization, dependency auditing

## Entities

- [[addy-osmani]] — Article author, developer advocate at Google, proposed "agentic engineering" and AEO terminology
- [[andrej-karpathy]] — Coined "vibe coding," suggested "agentic engineering," "English as programming language"
- [[ryan-carson]] — Creator of the Ralph loop, builder-in-residence, Compound Product author
- [[geoffrey-huntley]] — Popularized the Ralph Wiggum technique naming, Ralph pattern originator
- [[eric-ma]] — Real-time AGENTS.md feedback and MCP server
- [[simon-willison]] — "Lead by example" testing philosophy, skeptical of full autonomy, proposed "vibe engineering"
- [[cursor]] — AI code editor, experimented with hundreds of concurrent agents
- [[wilson-lin]] — Cursor engineer, described planner-worker swarm model
- [[kieran-klaassen]] — Compound Engineering methodology originator
- [[agent-skills-spec]] — Specification for portable, trigger-activated agent skill files
- [[baptiste-studer]] — Developer known for "Vague prompts mean wrong results" principle
- [[steve-yegge]] — Outlined eight levels of AI-assisted coding evolution
- [[lenny-rachitsky]] — Podcaster, hosted Willison conversation on cognitive costs of parallel agents
- [[cisco-devnet]] — Early AGENTS.md adopter, 193K-token API doc case study
- [[lulla-et-al]] — ICSE JAWs 2026 research: human-authored AGENTS.md reduces runtime 28.64%
- [[eth-zurich-study]] — Gloaguen et al.: LLM-generated context files reduce success ~3%, increase cost 20%+
- [[arize-ai]] — Automated prompt optimization: +5.19% accuracy cross-repo, +10.87% in-repo
- [[compound-engineering-plugin]] — Every's Claude Code plugin for plan → work → review → compound cycle
- [[compound-product]] — Open-source self-improving AI coding agent system (snarktank/compound-product)
- [[google-adk]] — Google Agent Development Kit, first non-Claude/Cursor agent framework
- [[shubham-saboo]] — Co-author of 5 Agent Skill Design Patterns article
- [[lavi-nigam]] — Co-author of 5 Agent Skill Design Patterns article

## Questions / Analyses

> _Empty — awaiting first query._

## Comparisons

> _Empty — awaiting first comparison._

## Overview & Synthesis

- [[overview]] — Current state of the wiki (12 sources, 22 entities, 54 concepts)
- [[synthesis]] — Evolving thesis: compound learning, context engineering, human cognitive limits, AEO, agentic engineering vs. vibe coding, skill design pattern composition
