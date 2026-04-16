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

### Prototype Pollution

Prototype pollution occurs when user-controlled input is recursively merged into objects, allowing an attacker to inject properties like `__proto__` or `constructor.prototype` that propagate to all objects. Dangerous patterns include `Object.assign(target, userInput)` and `_.merge(target, userInput)` — both will blindly copy polluted keys. The safe alternative is to deep-clone through serialization: `JSON.parse(JSON.stringify(userInput))`, which strips non-serializable properties (including prototype chains) and produces a plain data object. This is a mechanical check an agent can flag whenever it encounters `Object.assign` or recursive merge with an untrusted source argument.

### Secure Cookie Attributes

Cookies that carry session tokens or auth state must always set three attributes:
- **`Secure`** — cookie is only sent over HTTPS, preventing interception on plain HTTP.
- **`HttpOnly`** — cookie is inaccessible to client-side JavaScript (`document.cookie`), mitigating XSS-based token theft.
- **`SameSite=Strict`** — cookie is never sent on cross-site requests, which defends against CSRF.

The canonical server-side header is: `Set-Cookie: session=abc123; Secure; HttpOnly; SameSite=Strict; Path=/`. Setting cookies via client-side `document.cookie` without these flags is an audit failure.

### Error Boundary Patterns

In React, rendering errors inside a component tree will unmount the entire tree unless caught by an error boundary. The pattern uses two lifecycle hooks:
- `static getDerivedStateFromError(error)` — returns new state (e.g., `{ hasError: true }`) so the next render can show a fallback UI.
- `componentDidCatch(error, info)` — side-effect hook for logging the error and component stack trace to an error tracking service.

Outside React, global error handlers serve the same purpose:
- `window.addEventListener('error', ...)` catches uncaught synchronous errors.
- `window.addEventListener('unhandledrejection', ...)` catches unhandled promise rejections.

Together these ensure no error goes silently unobserved in production.

### Memory Leak Prevention with AbortController

Traditional cleanup requires keeping a reference to every handler and calling `removeEventListener` manually — error-prone and verbose. `AbortController` provides a single-signal cleanup pattern: pass `{ signal: controller.signal }` as the options argument to `addEventListener`, then call `controller.abort()` to remove all listeners registered with that signal at once. This is particularly valuable in React `useEffect` cleanup functions and in components that register multiple global listeners (resize, scroll, network events). A single `abort()` call replaces N individual `removeEventListener` calls, eliminating a common class of memory leaks.

### Event Listener Passive Flag for Scroll Performance

Touch and wheel event listeners block scrolling by default because the browser must wait to see if the handler calls `preventDefault()`. Adding `{ passive: true }` to `addEventListener` tells the browser the handler will never cancel the event, allowing it to start scrolling immediately without waiting for JavaScript execution. This directly improves scroll responsiveness and reduces input latency (relevant to [[core-web-vitals]] INP metric). If a handler genuinely needs `preventDefault()`, it must explicitly opt out with `{ passive: false }`.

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