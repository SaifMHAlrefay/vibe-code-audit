# Security catalogue for AI-built apps

Format: **What goes wrong → Detect → Fix → Prevent.** Run detection only on your own projects.

## 1. Secrets in client code or git
- Wrong: API keys (OpenAI/Anthropic, Stripe secret, Supabase service-role, DB URLs) in frontend
  code, `.env` committed, `NEXT_PUBLIC_`/`VITE_` prefixes on secrets.
- Detect: `git grep -nE "(sk-[A-Za-z0-9]{20,}|sk_live_|service_role|-----BEGIN|AKIA[0-9A-Z]{16})"`;
  `gitleaks detect` / `trufflehog git file://.`; search the built bundle:
  `grep -rE "sk-|service_role|sk_live" dist/ .next/static/`.
- Fix: **rotate** the key at the provider, then move it server-side (API route/edge function),
  purge from history if needed (rotation is what actually protects you).
- Prevent: only publishable keys client-side; `.env*` in `.gitignore`; secret scanning in CI;
  GitHub push protection.

## 2. Supabase without Row Level Security
- Wrong: tables created with RLS off, or policies `using (true)`; anon key can read/write everything.
- Detect: SQL `select tablename, rowsecurity from pg_tables where schemaname='public';`; Supabase
  Security Advisor; test with the anon key from a logged-out client.
- Fix: `alter table x enable row level security;` + policies like
  `using (auth.uid() = user_id)` for select/update/delete and `with check (auth.uid() = user_id)`
  for insert/update; separate policies per operation.
- Prevent: RLS on by default for every new table; tests with two users.

## 3. Service-role key used in the browser
- Service-role bypasses RLS. Must only exist on the server; rotate if ever shipped client-side.

## 4. Open Firebase/Firestore/Storage rules
- Wrong: `allow read, write: if true;` or test-mode rules left past expiry.
- Fix: `allow read, write: if request.auth != null && request.auth.uid == resource.data.ownerId;`
  plus validation of fields; use the Rules Playground and emulator tests.

## 5. Client-only auth and authorisation
- Wrong: hiding buttons/routes in React but APIs accept anyone; role checks in the frontend only.
- Fix: verify session/JWT server-side on every request; check ownership/role on the server;
  middleware is not enough on its own for APIs.

## 6. IDOR (insecure direct object references)
- Detect: log in as user A, request `/api/orders/<B's id>` — should be 403/404.
- Fix: query by both id and owner (`where id = $1 and user_id = $session`); non-guessable IDs are
  defence in depth, not a fix.

## 7. Hidden/unprotected endpoints and admin routes
- Wrong: `/api/admin/*`, debug routes, seed endpoints left open.
- Fix: inventory routes (`grep -rn "export async function (GET|POST)" app/`), require auth + role,
  remove debug endpoints.

## 8. Default or weak secrets
- JWT secrets like "secret", default admin passwords, sample credentials from templates → replace
  with long random values from a secret manager.

## 9. No rate limiting / abuse control
- Wrong: login, signup, password reset, AI endpoints, contact forms unlimited → credential stuffing,
  spam, runaway LLM bills.
- Fix: rate limit per IP + per account (e.g. Upstash Ratelimit, platform WAF); CAPTCHA/Turnstile on
  public forms; spend caps at AI providers.

## 10. Injection and XSS
- Wrong: `dangerouslySetInnerHTML`/`v-html`/`innerHTML` with user content; string-built SQL;
  `eval`.
- Detect: `grep -rnE "dangerouslySetInnerHTML|innerHTML|v-html|eval\(" src/`.
- Fix: render as text; sanitise with DOMPurify when HTML is required; parameterised queries/ORM;
  Content-Security-Policy.

## 11. Missing security headers and permissive CORS
- Wrong: `Access-Control-Allow-Origin: *` with credentials; no CSP/HSTS.
- Fix: CSP (start report-only), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: strict-origin-when-cross-origin`, `frame-ancestors` (clickjacking); CORS
  allow-list of your origins. Check at securityheaders.com / Mozilla Observatory.

## 12. Unsafe file uploads
- Fix: size limits, type allow-list checked by content (magic bytes), random filenames, private
  buckets with signed URLs, no SVG/HTML served inline from user uploads, malware scan for shared files.

## 13. Payments and webhooks
- Wrong: trusting client-sent prices; unverified webhooks.
- Fix: prices from server/product IDs; verify webhook signatures (e.g. Stripe signing secret);
  idempotency.

## 14. Slopsquatting / hallucinated packages
- Detect: for every dependency, confirm it exists, the name is exact, publisher and download
  history are plausible (`npm view <pkg>`, PyPI page); watch for install scripts.
- Fix: remove unknown packages; lockfiles; `npm ci`; Socket/Dependabot alerts.

## 15. Outdated/vulnerable dependencies
- Detect: `npm audit`, `pnpm audit`, `pip-audit`, GitHub Dependabot, OSV-Scanner.
- Fix: update deliberately with tests; remove unused deps (`npx depcheck` / `knip`).

## 16. Prompt injection in AI features
- Wrong: LLM with tools/data access reads untrusted content (web pages, emails, uploads) and
  follows instructions in it; model output rendered as HTML or executed.
- Fix: least-privilege tools, human confirmation for actions, never put secrets in prompts,
  validate/escape model output, separate untrusted content, egress allow-lists (OWASP LLM Top 10).

## 17. Verbose errors and logging of sensitive data
- Wrong: stack traces and DB errors shown to users; logging tokens, passwords, full card or ID data.
- Fix: generic user-facing errors, detailed server logs without secrets/PII; error monitoring
  (Sentry) with scrubbing.
