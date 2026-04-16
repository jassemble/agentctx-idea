---
date: 2026-04-16
type: raw-thought
tags:
  - verification
  - workflow
  - claude
---

# Define verification before doing work with Claude

Before we do any work with Claude, we also need to define a way to verify that work.

Verification cannot be an afterthought. It needs to be specified up-front, alongside the task itself — otherwise we have no way to tell whether what came back is right.

Open questions:
- What does "verification" look like at different work-types? (code change vs. wiki ingest vs. research synthesis vs. refactor)
- Who defines the verification — the user, Claude, or a separate verifier agent?
- Should the verification criteria be machine-checkable (boolean pass/fail) or can it be human judgement?
- How does this differ from / overlap with existing concepts in the wiki: [[machine-verifiable-criteria]], [[qa-validation-loops]], [[quality-gates]], [[verification-bottleneck]], [[spec-driven-development]]?
