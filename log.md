# Activity Log

## [2026-04-15] create | LLM Wiki initialized
Created wiki structure with CLAUDE.md schema, index.md, log.md, and all subdirectories. Awaiting first ingest.

## [2026-04-15] ingest | Self-Improving Coding Agents
Processed Addy Osmani's article on autonomous coding agent loops. Created: 1 source page, 7 entity pages (Addy Osmani, Ryan Carson, Geoffrey Huntley, Eric J. Ma, Cursor, Wilson Lin, + overview update), 8 concept pages (continuous coding loop, AGENTS.md pattern, compound learning, QA validation loops, planner-worker model, memory persistence, context bloat, periodic refocusing). Updated: overview.md, synthesis.md, index.md, log.md.

## [2026-04-15] lint | First health check
Full audit of all wiki pages. Findings and fixes:
- **[FIXED]** Missing entity page for Simon Willison — created with web-enriched context. Flagged his skepticism of autonomous agents as a contradiction with the source article's optimistic framing.
- **[FIXED]** Missing entity page for Compound Product — created with web-enriched context on the three-loop architecture.
- **[FIXED]** Filename typo: `context-cloat.md` → `context-bloat.md`. All 8 wikilink references updated across 6 files.
- **[FIXED]** Missing `## Contradictions & Debates` sections in `risk-management.md` and `planner-worker-model.md` — added.
- **[FIXED]** Added Simon Willison contradiction to `qa-validation-loops.md`.
- **[FIXED]** Removed stray `agents-md-pattern.md` from project root.
- **[UPDATED]** Synthesis page: added "Autonomy vs. Oversight Tension" section based on the Willison contradiction.
- **[UPDATED]** Overview: added contradiction section, updated entity/concept counts, added gaps.
- **[UPDATED]** Index: added risk-management concept, simon-willison entity, compound-product entity.

## [2026-04-15] ingest | Compound Product - GitHub Repository
Cloned and processed snarktank/compound-product repository from GitHub. Created: 1 source page (compound-product-repo.md), 1 new entity page (kieran-klaassen), 4 new concept pages (compound-pipeline, machine-verifiable-criteria, task-explosion-pattern, autonomy-vs-oversight). Updated: 3 existing entity pages (ryan-carson enriched with repo details, geoffrey-huntley confirmed as Ralph pattern originator, compound-product enriched with full architecture). Updated: synthesis.md (added three-phase pipeline and machine-verifiability thesis), overview.md (counts, gaps), index.md (all new pages), log.md.

## [2026-04-15] ingest | Web Quality Skills - GitHub Repository
Cloned and processed addyosmani/web-quality-skills repository from GitHub. Created: 1 source page (web-quality-skills-repo.md), 1 new entity page (agent-skills-spec), 6 new concept pages (core-web-vitals, web-accessibility, seo-optimization, performance-budget, web-security-best-practices, agent-skills-pattern). Updated: 1 existing entity page (addy-osmani enriched with web-quality-skills creator role and new timeline entry). Updated: synthesis.md (added "Agent Skills as Compound Knowledge Infrastructure" and "Progressive Disclosure Pattern" sections), overview.md (new topics, entity/concept counts, contradictions, open questions), index.md (all new pages), log.md.

## [2026-04-15] ingest | Spec Writing for AI Agents - Addy Osmani Article
Processed Osmani's article on writing effective specs for AI coding agents. Created: 1 source page (spec-writing-for-ai-agents.md), 4 new concept pages (context-engineering, spec-driven-development, curse-of-instructions, three-tier-boundaries), 1 new entity page (baptiste-studer). Updated: 1 existing concept page (autonomous-vs-oversight expanded with Willison contradiction and vibe coding distinction). Updated: synthesis.md, overview.md, index.md, log.md.

## [2026-04-15] ingest | The 70% Problem - Addy Osmani Article
Processed Osmani's article on AI-assisted coding's fundamental limitation. Created: 1 source page (the-70-percent-problem.md), 3 new concept pages (knowledge-paradox, seventy-percent-problem, demo-quality-trap), 1 new entity page (andrej-karpathy). Updated: 1 existing entity page (simon-willison with 70% problem reference). Updated: synthesis.md, overview.md, index.md, log.md.

## [2026-04-15] ingest | Agentic Engineering - Addy Osmani Article
Processed Osmani's article proposing "agentic engineering" terminology. Created: 1 source page (agentic-engineering.md), 3 new concept pages (agentic-engineering, vibe-coding, skill-atrophy). Updated: 2 existing entity pages (andrej-karpathy with agentic engineering coinage, simon-willison with vibe engineering proposal). Updated: synthesis.md, overview.md, index.md, log.md.

## [2026-04-15] ingest | Agentic Engine Optimization (AEO) - Addy Osmani Article
Processed Osmani's article on documentation optimization for AI agents. Created: 1 source page (agentic-engine-optimization.md), 3 new concept pages (agentic-engine-optimization, llms-txt, token-economics), 1 new entity page (cisco-devnet). Updated: synthesis.md (added AEO section and three-layer context architecture), overview.md, index.md, log.md.

## [2026-04-15] ingest | Your Parallel Agent Limit - Addy Osmani Article
Processed Osmani's article on human cognitive costs of parallel agents. Created: 1 source page (parallel-agent-limit.md), 3 new concept pages (cognitive-load-of-parallel-agents, ambient-anxiety-tax, comprehension-debt), 1 new entity page (lenny-rachitsky). Updated: synthesis.md (added "Human Factor" section), overview.md, index.md, log.md.

## [2026-04-15] ingest | The Code Agent Orchestra - Addy Osmani Article
Processed Osmani's O'Reilly AI CodeCon talk writeup on multi-agent orchestration. Created: 1 source page (code-agent-orchestra.md), 7 new concept pages (conductor-to-orchestrator-shift, subagent-pattern, agent-teams, orchestration-tiers, quality-gates, factory-model, verification-bottleneck), 2 new entity pages (steve-yegge, conductor-tool placeholder). Updated: synthesis.md (factory model extension, verification bottleneck), overview.md, index.md, log.md.

## [2026-04-15] ingest | Stop Using /init for AGENTS.md - Addy Osmani Article
Processed Osmani's research-grounded article on AGENTS.md effectiveness. Created: 1 source page (stop-using-init-for-agents-md.md), 3 new concept pages (pink-elephant-problem, ace-framework, agents-md-hierarchy), 3 new entity pages (lulla-et-al, eth-zurich-study, arize-ai). Updated: 3 existing concept pages (agents-md-pattern, context-engineering, context-bloat with new sources and cross-references). Updated: synthesis.md (expanded context engineering with empirical evidence), overview.md, index.md, log.md.

## [2026-04-15] ingest | Claude Code Swarms - Addy Osmani Article
Processed Osmani's article on Claude Code agent teams. Created: 1 source page (claude-code-swarms.md), 1 new entity page (compound-engineering-plugin). Updated: existing concept pages (agent-teams, subagent-pattern, conductor-to-orchestrator-shift with cross-references). Updated: synthesis.md, overview.md, index.md, log.md.

## [2026-04-15] lint | Post-batch health check
Full audit after 7 new ingests (11 sources total). Findings and fixes:
- **[FIXED]** Stale typo: "context cloat" remained in agents-md-pattern.md (from first lint's incomplete fix). Corrected to "context bloat".
- **[FIXED]** Broken wikilink: `[[conductor-tool]]` in code-agent-orchestra.md pointed to non-existent page. Replaced with inline reference.
- **[FIXED]** Broken wikilink: `[[trust-calibration]]` in ambient-anxiety-tax.md pointed to non-existent page. Replaced with link to cognitive-load-of-parallel-agents.
- **[FIXED]** Broken wikilink: `[[agentic-engineering-source]]` in the-70-percent-problem.md. Corrected to `[[agentic-engineering]]`.
- **[FIXED]** Broken wikilink: `[[spec-driving-development]]` in curse-of-instructions.md. Corrected to `[[spec-driven-development]]`.
- **[FIXED]** Orphan page: compound-product entity had no inbound links. Added cross-reference from compound-pipeline concept page.
- **[OK]** No duplicate concept pages (the agentic-engineering and agentic-engine-optimization name collisions between sources/ and concepts/ are intentional).
- **[OK]** All 11 raw sources have corresponding wiki/source pages.
- **[OK]** No remaining broken wikilinks.
- **[OK]** No remaining orphan pages.
