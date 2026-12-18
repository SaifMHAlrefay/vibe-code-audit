# Code quality, operations and legal

## Code quality problems typical of AI generation

Duplicated components and logic · dead code and unused files · inconsistent patterns between
files · giant components (>300 lines) · `any` everywhere in TypeScript · no tests · commented-out
code · TODOs never done · mixed package managers · hard-coded URLs and magic numbers.

Fixes: enable TypeScript `strict`; ESLint + Prettier; `knip` for unused code/deps; extract shared
components; add tests for critical paths (auth, payments, data access) — Vitest/Jest + Playwright;
small commits with clear messages; README with setup steps.

## Operations

- Environments: separate dev/staging/prod databases and keys.
- Backups: automatic DB backups with a tested restore (Supabase PITR on paid plans).
- Monitoring: error tracking (Sentry), uptime checks, logs; alerts for spend (hosting, AI APIs).
- Deployments: CI runs lint, type-check, tests, audit before deploy; preview deployments protected.
- Domains and email: SPF, DKIM, DMARC for sending domains.
- Versioning: lockfile committed; reproducible builds.

## Legal and trust basics

Privacy policy describing data collected, purposes, processors and retention; terms of service;
cookie consent where non-essential cookies/analytics are used (required for EU visitors; good
practice elsewhere); contact details; refund/returns policy for shops. UAE: Federal Decree-Law
45/2021 (PDPL) — DIFC/ADGM have their own data laws; consumer protection rules for e-commerce.
Don't collect data you don't need. Accessibility statement is a plus.
