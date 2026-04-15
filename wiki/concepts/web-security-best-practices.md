---
title: "Web Security Best Practices"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "security"
  - "web-standards"
  - "best-practices"
  - "owasp"
---

# Web Security Best Practices

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

Web security best practices encompass HTTPS enforcement, Content Security Policy (CSP) headers, input sanitization, secure cookie handling, dependency auditing, and avoiding deprecated APIs. The [[web-quality-skills-repo]] encodes these as Lighthouse best practices audit items with specific, actionable code examples.

## HTTPS & Security Headers

- **HTTPS everywhere**: No mixed content; all resources use HTTPS
- **HSTS**: `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- **CSP**: Restrict scripts to trusted sources; use nonces for inline scripts
- **X-Frame-Options: DENY** (prevent clickjacking)
- **X-Content-Type-Options: nosniff** (prevent MIME sniffing)
- **Referrer-Policy: strict-origin-when-cross-origin**
- **Permissions-Policy**: Restrict geolocation, microphone, camera by default

## Input Sanitization & XSS Prevention

- Never use `innerHTML` with user input — use `textContent` or sanitize with DOMPurify
- Avoid `document.write()` (blocks parsing, security risk)
- Use CSP nonces instead of `unsafe-inline`
- No prototype pollution: avoid `_.merge(target, userInput)` without sanitization

## Secure Cookies

- Always set: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/`
- Never set cookies via client-side `document.cookie` without these flags

## Dependency Auditing

- Run `npm audit` regularly; auto-fix with `npm audit fix`
- Keep dependencies updated
- Check specific packages: `npm ls <package>`

## Source Maps in Production

- Use `hidden-source-map` (uploaded to error tracker, not exposed to users)
- Or disable entirely: `devtool: process.env.NODE_ENV === 'production' ? false : 'source-map'`

## Event Listeners & Memory

- Use `AbortController` for cleanup instead of manual `removeEventListener`
- Mark touch/wheel listeners as `{ passive: true }` for smooth scrolling
- Use event delegation instead of per-element handlers

## Current Understanding

Security best practices are another instance of [[machine-verifiable-criteria]]: "is HSTS header present?" "are there mixed content URLs?" "does `npm audit` find vulnerabilities?" — all boolean checks. The skill provides both the criteria and the fix, making it composable with autonomous agent workflows.

## Contradictions & Debates

- Lighthouse security audits catch common issues but miss business-logic vulnerabilities (auth bypass, privilege escalation, data leakage). Automated checks are necessary but not sufficient.
- CSP policies can break existing functionality — the skill's guidance to use nonces over `unsafe-inline` requires code changes that may be non-trivial in legacy apps.
- The [[seventy-percent-problem]] applies here: automated security checks handle the common 70%, but the remaining 30% (business logic, threat modeling, penetration testing) requires human expertise.

## Related Concepts

- [[machine-verifiable-criteria]] — security checks are mechanically verifiable
- [[performance-budget]] — dependency auditing parallels performance budgeting
- [[agent-skills-pattern]] — security best practices encoded as consumable skill

## Sources

- [[web-quality-skills-repo]] — best-practices skill with security headers, CSP, input sanitization, error handling