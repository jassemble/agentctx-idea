---
title: "Multi-Provider LLM Fallback"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "llm-providers"
  - "fallback"
  - "environment-variables"
  - "resilience"
---

# Multi-Provider LLM Fallback

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

A pattern for supporting multiple LLM API providers with automatic detection via environment variables and a deterministic fallback ordering. The system checks for configured providers in a priority sequence and uses the first one found, requiring zero explicit provider selection from the user. Implemented in `analyze-report.sh` within the compound-product pipeline.

## Current Understanding

The `analyze-report.sh` script implements a five-provider detection chain, checked in this order:

1. **Vercel AI Gateway with OIDC** (`VERCEL_OIDC_TOKEN`) — Preferred path. Uses Vercel's AI Gateway endpoint with OpenID Connect token authentication, typically obtained via `vercel env pull`. Defaults to `https://ai-gateway.vercel.sh/v1`.
2. **Vercel AI Gateway with API key** (`AI_GATEWAY_API_KEY`) — Same gateway endpoint but authenticated with a static API key rather than OIDC. Supports a configurable model via `AI_GATEWAY_MODEL` (defaults to `anthropic/claude-opus-4.5`).
3. **Anthropic API** (`ANTHROPIC_API_KEY`) — Direct access to Anthropic's `/v1/messages` endpoint. Uses the Anthropic-native message format with `anthropic-version: 2023-06-01` header.
4. **OpenAI API** (`OPENAI_API_KEY`) — Direct access to OpenAI's `/v1/chat/completions` endpoint. Uses the OpenAI chat completions format.
5. **OpenRouter** (`OPENROUTER_API_KEY`) — Aggregator endpoint at `openrouter.ai/api/v1/chat/completions`. Uses the OpenAI-compatible format with model specified as `anthropic/claude-opus-4.5`.

The fallback ordering reflects a preference hierarchy: managed gateways first (Vercel AI Gateway provides routing, caching, and observability), then direct provider APIs (Anthropic, OpenAI), then aggregators (OpenRouter) last.

Each provider path constructs its own `curl` call with the appropriate URL, headers, authentication scheme, and response parsing (`jq` path differs between Anthropic's `.content[0].text` and the OpenAI-compatible `.choices[0].message.content`). The script also handles a common LLM response issue — models sometimes wrap JSON output in markdown code fences — by attempting direct JSON parse first, then falling back to extracting a JSON block from the text.

If no provider is detected, the script prints a formatted help box to stderr listing all configuration options, then exits with a non-zero status. This fail-loud behavior ensures pipeline failures are immediately diagnosable rather than silently producing empty output.

The pattern decouples the pipeline from any single LLM vendor. A team using Anthropic directly can switch to OpenRouter or a Vercel AI Gateway without changing any pipeline code — only environment variables need updating.

## Contradictions & Debates

> _None identified yet._ One area to watch: the README lists three provider options (Anthropic, OpenRouter, AI Gateway), but the actual script supports five paths (adding OIDC-based gateway and OpenAI). The README may be slightly outdated relative to the implementation.

## Related Concepts

- [[compound-pipeline]] — The multi-provider fallback serves the Analysis phase of the pipeline
- [[compound-product-repo]] — The open-source project containing this implementation
- [[orchestration-tiers]] — Multi-provider support relates to how orchestration layers abstract over underlying LLM access

## Sources

- [[compound-product-repo]] — Primary source; `scripts/analyze-report.sh` contains the full implementation
