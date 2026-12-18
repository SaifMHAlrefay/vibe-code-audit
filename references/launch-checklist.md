# Pre-launch gate

## Blockers (must pass)

- [ ] No secrets in repo, history or client bundle; leaked keys rotated
- [ ] RLS/Firebase rules enforced on every table/collection; tested with two accounts + logged out
- [ ] Every API route checks auth and ownership server-side; admin/debug routes protected or removed
- [ ] Rate limits on auth, forms and AI endpoints; provider spend caps set
- [ ] Payments: server-side prices, verified webhooks
- [ ] Dependencies exist, are intended, and have no critical vulnerabilities
- [ ] HTTPS, HSTS, CSP (at least report-only), sane CORS
- [ ] Backups configured and restore tested
- [ ] Privacy policy/terms (and returns policy for shops) published

## Should fix before launch

- [ ] Loading/empty/error/success states on all main screens
- [ ] Keyboard navigation and visible focus; contrast; labels; alt text
- [ ] LCP < 2.5 s, CLS < 0.1 on mobile (PageSpeed Insights)
- [ ] Titles, descriptions, OG images, sitemap, robots, Search Console
- [ ] Error monitoring and uptime alerts
- [ ] 404 page, favicon, real copy (no placeholders), working contact

## Free tools

gitleaks / trufflehog (secrets) · npm audit / pip-audit / OSV-Scanner (deps) · Supabase Security
Advisor · Firebase Rules Playground/emulator · securityheaders.com · Mozilla Observatory · OWASP ZAP
baseline scan (only on your own site) · Lighthouse / PageSpeed Insights · axe DevTools / WAVE ·
Rich Results Test · Google Search Console · knip / depcheck.
