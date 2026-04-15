---
title: "Machine-Verifiable Criteria"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "testing"
  - "autonomous-coding"
  - "specification"
---

# Machine-Verifiable Criteria

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

The principle that every acceptance criterion in an autonomous coding agent's task list must be a boolean pass/fail check that the agent can definitively evaluate without human judgment. Criteria must use structured patterns that produce unambiguous results.

## Current Understanding

Bad vs. good examples from the tasks SKILL.md:

**BAD (vague/subjective):**
- `"Works correctly"` — no criterion
- `"Review the configuration"` — what constitutes a good review?
- `"Document the findings"` — no pass/fail condition
- `"Identify the issue"` — the agent can always "identify" something
- `"Verify it looks good"` — subjective aesthetic judgment

**GOOD (machine-verifiable):**
- `"Run npm run typecheck - exits with code 0"` — exit code determines pass/fail
- `"Navigate to /signup - page loads without console errors"` — binary outcome
- `"File src/auth/config.ts contains redirectUrl: '/onboarding'"` — string match
- `"POST /api/signup returns 200"` — HTTP status check

Specific patterns for agent-testable criteria:
- **Command**: `"Run [cmd] - exits with code 0"`
- **File check**: `"File [path] contains [string]"`
- **Browser nav**: `"agent-browser: open [url] - [expected result]"`
- **Browser action**: `"agent-browser: click [element] - [expected result]"`
- **Console check**: `"agent-browser: console shows no errors"`
- **API check**: `"GET/POST [url] returns [status] with [body]"`
- **Screenshot**: `"agent-browser: screenshot shows [element] visible"`

The tasks skill enforces this through a checklist: no vague words like "review", "identify", "document", or "verify it works" in any criterion. Commands must specify expected exit codes. Browser actions must specify expected results.

## Contradictions & Debates

- This approach is at odds with traditional product management where acceptance criteria are often narrative ("user can sign up easily"). The compound pipeline forces a specification mindset where every requirement is mechanically evaluable.
- The rigidity may lead to over-specification in some cases — for example, a UI element needing to be "visible" might be hard to define precisely.

## Related Concepts

- [[task-explosion-pattern]] — each criterion must be verifiable
- [[qa-validation-loops]] — verifiable criteria enable automated QA
- [[compound-pipeline]] — Phase 2 produces these criteria

## Sources

- [[compound-product-repo]] — primary source, tasks SKILL.md defines the patterns exhaustively