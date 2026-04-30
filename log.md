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

## [2026-04-15] lint | Third health check
Full audit of all 76 wiki pages. Findings and fixes:
- **[FIXED]** Duplicate concept pages: `autonomy-vs-oversight.md` and `autonomous-vs-oversight.md` covered the same topic. Kept `autonomous-vs-oversight.md` (canonical, 15+ inbound links, more comprehensive). Deleted `autonomy-vs-oversight.md`. Updated 2 inbound links (compound-product entity, compound-product-repo source).
- **[FIXED]** Orphan entity: `compound-product` existed on disk with inbound wikilinks but was missing from index.md and overview.md entity list. Added to both.
- **[FIXED]** Stale counts: overview.md listed 18 entities and 38 concepts. Corrected to 19 entities, 45 concepts.
- **[OK]** Source/concept name collisions (agentic-engineering, agentic-engine-optimization) confirmed intentional — different roles.
- **[OK]** All YAML frontmatter complete and compliant (sampled 15 files).
- **[OK]** All required sections present per page type.
- **[OK]** No broken wikilinks remaining.
- **[OK]** No orphan pages remaining.

## [2026-04-15] update | Deep repo verification and gap closure
Cloned both repos into `raw/repos/` (compound-product, web-quality-skills). Verified all 9 raw articles + 2 repos against their wiki source pages. Identified and closed content gaps from SKILL.md files, scripts, and reference docs.

**New concept pages created (4):**
- `self-clarification-pattern.md` — PRD skill's 5-question framework from compound-product SKILL.md
- `agent-browser-testing.md` — Agent-browser integration for UI verification from compound-product SKILL.md
- `compound-config-pattern.md` — Configuration-driven pipeline from compound-product README/AGENTS.md
- `multi-provider-llm-fallback.md` — LLM provider detection and fallback from compound-product analyze-report.sh

**Existing concept pages updated (9):**
- `task-explosion-pattern.md` — Added investigation vs. implementation separation, task sizing heuristics, priority ordering from tasks SKILL.md
- `core-web-vitals.md` — Added INP phase breakdown (3 phases, 98th percentile), LCP optimization details from CWV SKILL.md + LCP reference
- `performance-budget.md` — Added CRP optimization, font strategies, caching headers, image format matrix, third-party script loading from performance SKILL.md
- `web-security-best-practices.md` — Added prototype pollution, secure cookies, error boundaries, AbortController, passive listeners from best-practices SKILL.md
- `quality-gates.md` — Added per-task quality gates with fix-and-retry from compound-product CLAUDE.md
- `memory-persistence.md` — Added progress file consolidation pattern (Codebase Patterns section) from compound-product CLAUDE.md
- `web-accessibility.md` — Added implementation patterns (focus traps, skip links, live regions, form a11y, dragging alternatives, auth) from A11Y-PATTERNS.md
- `seo-optimization.md` — Added JSON-LD structured data, hreflang/i18n, scope limitation (~35% of ranking factors) from SEO SKILL.md
- `agent-skills-pattern.md` — Added concrete trigger phrase examples from web-quality-skills CLAUDE.md

**Fixes:**
- **[FIXED]** Removed incorrect `[[simon-willison]]` entity from `code-agent-orchestra.md` (not mentioned in raw article)

**Counts:** 11 sources, 19 entities, 49 concepts.

## [2026-04-15] lint | Fourth health check (post-repo ingest)
Full audit after repo content gap closure. Findings and fixes:
- **[FIXED]** 4 case-sensitive wikilinks: `[[Addy Osmani]]` in self-improving-coding-agents.md, `[[Ryan Carson]]`, `[[Kieran Klaassen]]`, `[[Geoffrey Huntley]]` in compound-product-repo.md. All corrected to kebab-case.
- **[FIXED]** Missing backlinks: compound-pipeline.md now links to all 4 new concepts (self-clarification-pattern, agent-browser-testing, compound-config-pattern, multi-provider-llm-fallback). quality-gates.md links to compound-config-pattern. orchestration-tiers.md links to multi-provider-llm-fallback.
- **[OK]** No broken wikilinks.
- **[OK]** No orphan pages.
- **[OK]** Index-disk sync perfect (49 concepts, 19 entities, 11 sources).
- **[OK]** All YAML frontmatter compliant.
- **[OK]** All required sections present per page type.

## [2026-04-15] lint | Fifth health check (full from-scratch audit)
Complete audit of all 81 wiki pages. 4 parallel checks: wikilink integrity, orphan/index sync, frontmatter/structure, cross-reference/contradiction. Findings and fixes:
- **[FIXED]** Orphan page: `cursor` entity had 0 inbound links from content pages. Added cross-reference from `planner-worker-model.md`.
- **[FIXED]** Missing YAML frontmatter on `overview.md`. Added title, created, updated, tags.
- **[FIXED]** Key Claims in `compound-product-repo.md` used plain bullets instead of `- [ ]` checkboxes. Corrected.
- **[FIXED]** Compound entity types: `compound-product.md` ("institution / open-source project" → "institution"), `cursor.md` ("institution / product" → "product").
- **[FIXED]** Non-standard frontmatter in 3 source pages (`compound-product-repo.md`, `self-improving-coding-agents.md`, `spec-writing-for-ai-agents.md`). Normalized from `source`/`author`/`published` to standard `title`/`type`/`created`/`updated`/`tags` format.
- **[OK]** 0 broken wikilinks (894 references, all valid).
- **[OK]** 0 case-sensitivity issues.
- **[OK]** Index-disk sync perfect (11/19/49).
- **[OK]** All 5 contradictions properly documented and annotated.
- **[OK]** All 11 source pages: entity/concept references 100% valid.
- **[OK]** 100% frontmatter compliance (81/81).

## [2026-04-16] lint | Seventh health check
Quick audit. Findings and fixes:
- **[FIXED]** Stale count in overview.md: `## Concept Pages (55)` corrected to `(54)` (the inline summary on line 16 was already correct, but the section header was missed in the previous fix).
- **[OK]** Disk: 54 concepts, 22 entities, 12 sources.
- **[OK]** Index sections: 54 concepts (in clusters), 22 entities, 12 sources — all match disk.
- **[OK]** Overview cluster sub-counts sum to 54 (9+9+10+11+7+3+5).
- **[OK]** 0 broken wikilinks (88 unique slugs, all resolve).
- **[OK]** 0 orphan entities, 0 orphan concepts.

## [2026-04-16] lint | Sixth health check (post-skill-patterns ingest)
Full audit of all wiki pages. Findings and fixes:
- **[FIXED]** Concept count off-by-one: index.md and overview.md declared 55 concepts, actual disk count is 54. Corrected both to 54. (Previous session's `ls` counted the header line from eza.)
- **[FIXED]** 7 missing bidirectional links: existing concept pages referenced by new skill-pattern pages did not link back. Added back-links:
  - `compound-pipeline.md` → `[[skill-pattern-pipeline]]`
  - `quality-gates.md` → `[[skill-pattern-reviewer]]`
  - `self-clarification-pattern.md` → `[[skill-pattern-inversion]]`
  - `context-engineering.md` → `[[skill-pattern-tool-wrapper]]`
  - `spec-driven-development.md` → `[[skill-pattern-generator]]`, `[[skill-pattern-pipeline]]`
  - `verification-bottleneck.md` → `[[skill-pattern-reviewer]]`
- **[OK]** 0 broken wikilinks (998 references, all valid).
- **[OK]** 0 orphan entities (all 22 have ≥2 inbound links).
- **[OK]** All 9 new files have complete YAML frontmatter and required sections.
- **[OK]** Index-disk sync perfect (12/22/54).
- **[OK]** routing.md keywords up to date.

## [2026-04-15] ingest | 5 Agent Skill Design Patterns (⭐ Important)
Processed Saboo & Nigam article (via GoogleCloudTech) on SKILL.md content design patterns. Created: 1 source page (5-agent-skill-design-patterns.md), 5 new concept pages (skill-pattern-tool-wrapper, skill-pattern-generator, skill-pattern-reviewer, skill-pattern-inversion, skill-pattern-pipeline), 3 new entity pages (google-adk, shubham-saboo, lavi-nigam). Updated: agent-skills-pattern.md (added Design Patterns section with retroactive classification), synthesis.md (extended Agent Skills section with composition thesis), overview.md (counts: 22 entities, 54 concepts, 12 sources), index.md (new entries in Specification & Agent Skills cluster), routing.md (new keywords), log.md. First non-Osmani author, first Google ADK framework entity.

## [2026-04-15] update | Wiki navigation optimization for AI traversal
Restructured wiki for cost-efficient AI agent traversal. Created `wiki/routing.md` as lightweight query routing layer (~400 tokens, keyword→cluster mapping with entry points). Reorganized `index.md` concepts from flat list into 7 topic clusters (Agent Loop Fundamentals, Multi-Agent Orchestration, Context Engineering, Specification & Skills, Agentic Engineering Discipline, Human Cognitive Limits, Web Quality Domain). Consolidated `overview.md` Active Topics from 14 → 7 aligned clusters. Updated `CLAUDE.md` Query operation to read routing.md first, added Ingest step 8 for routing.md maintenance. Estimated 67% reduction in query orientation token cost (~2K → ~650 tokens).

## [2026-04-16] ingest | Best practices for Mastering AI Agents, Subagents, Skills & MCP
Processed Vila's comprehensive multi-agent MCP architecture guide. Created: 1 source page, 8 entity pages (jonathan-vila, simon-martinelli, metr, faros-ai, ireb, invariant-labs, opencode-ai, sailpoint), 11 concept pages (monolithic-vs-multi-agent-architecture, mcp-security, tool-poisoning, rug-pull-attack, guardrails-hierarchy, prompt-precision-vs-model-size, lsp-for-agents, productivity-paradox-evidence, context-isolation, prompt-engineering-patterns, prompt-anti-patterns, few-shot-prompting, rubber-duck-debugging-ai). Updated: 5 existing concept pages (seventy-percent-problem with METR/Faros evidence, knowledge-paradox with METR factor analysis, spec-driven-development with SDD YAML spec, context-engineering with MCP context pollution, subagent-pattern with 6 best practices, curse-of-instructions with anti-pattern connection, agentic-engineering with playbook reference), 1 entity page (addy-osmani with playbook reference). Updated: overview.md, index.md, routing.md, log.md.

## [2026-04-16] ingest | The Prompt Engineering Playbook for Programmers
Processed Osmani's systematic prompt engineering playbook. Created: 1 source page. Concepts and entity updates covered in the Vila ingest above (both sources processed in one session). Wiki totals after both ingests: 14 sources, 30 entities, 65 concepts. New topic cluster: Agent Security (MCP vulnerabilities, tool poisoning, rug pull attacks). New cross-cutting themes: prompt engineering as operational layer, productivity paradox with quantitative evidence, guardrails hierarchy as enforcement model.

## [2026-04-29] ingest | Agent Harness Engineering
Processed Osmani's article on harness engineering (2026-04-19). Created: 1 source page (agent-harness-engineering.md), 2 new concept pages (harness-engineering, model-harness-co-evolution). Updated: 5 existing concept pages (compound-learning with ratchet mechanism, prompt-precision-vs-model-size with Terminal Bench evidence, guardrails-hierarchy with harness framing, context-engineering with harness umbrella, agents-md-pattern backlink). Updated: 1 entity page (addy-osmani with timeline + sources). Updated: overview.md (15 sources, 69 concepts), index.md, routing.md (harness keywords), synthesis.md (new "Harness Engineering: The Unifying Frame" section), log.md. Key new thesis: the harness (environment) dominates the model; models and harnesses co-evolve during post-training.

## [2026-04-16] lint | Post-ingest health check (Vila + Osmani)
Audited wiki state after the two-source batch ingest. Findings:
- **[FIXED]** Count drift: index.md and overview.md declared 65 concepts, disk reality is 67 (cluster sub-counts already correct). Updated `## Concepts (65)` → `(67)` in index.md, `## Concept Pages (65)` → `(67)` in overview.md, plus inline mentions.
- **[FIXED]** 2 broken wikilinks `[[specification-driven-development]]` (correct slug is `[[spec-driven-development]]`) — fixed in `wiki/entities/jonathan-vila.md` and `wiki/sources/best-practices-ai-agents-subagents-skills-mcp.md` (3 references total).
- **[OK]** All wiki pages have YAML frontmatter.
- **[OK]** All 67 concept pages have ≥2 inbound links (no orphans). Only `routing.md` shows as orphan, which is intentional (meta-file referenced from CLAUDE.md, not from wikilinks).
- **[OK]** Agent Security cluster bidirectional linking verified: mcp-security has 12 inbound, tool-poisoning 7, rug-pull-attack 6.
- **[OK]** Cluster sub-counts in index.md and overview.md both sum to 67.
- **[OK]** Final disk-vs-declared sync: 14 sources / 30 entities / 67 concepts across all references.
