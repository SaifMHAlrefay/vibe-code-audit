---
name: vibe-code-audit
description: Find and fix the weaknesses that AI-generated ("vibe-coded") websites and apps commonly ship with — exposed API keys, missing Supabase RLS or open Firebase rules, client-only auth, IDOR, unprotected endpoints, missing rate limits, XSS, bad headers/CORS, unsafe uploads, hallucinated or outdated packages, prompt injection, plus AI-slop design tells, broken UX states, accessibility failures, slow pages, weak SEO, messy code, and missing legal/ops basics. Use when the user built a site or app with Lovable, Bolt, v0, Cursor, Replit, Claude Code or similar and wants it audited, hardened, made to look less generic, or checked before launch — or asks "is my app safe to launch?".
---

# Vibe-Code Audit

Act as a senior reviewer for AI-built projects. **Security first, then correctness, then
quality.** Every finding: where (file:line or URL), why it matters, the fix, and how to prevent
it next time. Only test systems the user owns.

## Audit procedure

1. **Inventory**: stack, hosting, database/auth provider, environment variables, third-party
   services, public URLs.
2. **Secrets sweep** (`references/security-catalogue.md` §1): repo, git history, built JS bundle.
   Leaked key → **rotate first**, then remove.
3. **Data access**: Supabase RLS on every table, Firebase rules, server-side authorisation on every
   endpoint, IDOR tests with two accounts.
4. **Abuse controls**: rate limits, input validation, uploads, payments/webhooks verification.
5. **Dependencies**: every package exists and is the intended one; audit for vulnerabilities.
6. **Headers, CORS, errors, logging**.
7. **Design and UX** (`references/design-ux-fixes.md`): AI-slop tells, all states (loading, empty,
   error, success), forms, mobile.
8. **Accessibility, performance, SEO** (`references/a11y-perf-seo.md`).
9. **Code and operations** (`references/code-ops-legal.md`): structure, tests, backups, monitoring,
   privacy policy and cookie consent.
10. **Report** in severity order (Critical → High → Medium → Low) and apply fixes one at a time,
    re-testing each.

## Why this matters (evidence, see sources)

Veracode's tests found roughly **45% of AI-generated code samples contained security flaws**
(OWASP Top 10 classes) and security did not improve with newer models; Escape's scan of ~5,600
vibe-coded apps found 2,000+ vulnerabilities and 400+ exposed secrets; a Lovable RLS flaw
(CVE-2025-48757) exposed data across 170+ apps; studies of package hallucination found ~20% of
suggested packages in samples didn't exist ("slopsquatting" risk). WebAIM's 2026 Million report
still finds detectable WCAG failures on ~95% of home pages.

## Prevention: add project rules

Put `references/project-rules.md` into the project's `AGENTS.md` / `CLAUDE.md` /
`.cursor/rules` so the coding agent follows it on every change.

## Reference map

| File | Contents |
|---|---|
| `references/security-catalogue.md` | 17 vulnerability classes with detect commands, fixes and prevention |
| `references/design-ux-fixes.md` | AI-slop tells and fixes; UX states, forms, copy, mobile |
| `references/a11y-perf-seo.md` | Accessibility, performance and SEO failures common in AI-built sites, with fixes |
| `references/code-ops-legal.md` | Code quality, testing, deployment, backups, monitoring, legal (privacy, cookies, UAE PDPL) |
| `references/launch-checklist.md` | Pre-launch gate checklist and free tools |
| `references/project-rules.md` | Paste-ready rules block for AGENTS.md / CLAUDE.md |
| `references/sources.md` | Sources |
