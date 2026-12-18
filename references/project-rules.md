# Paste-ready rules for AGENTS.md / CLAUDE.md / .cursor/rules

```markdown
## Security rules (always)
- Never put secrets in client code or commit them. Only publishable keys may reach the browser.
  Server secrets live in environment variables read on the server.
- Every database table has Row Level Security (or equivalent rules) enabled with owner-scoped
  policies. Never use a service-role/admin key in client code.
- Every API route verifies the session server-side and checks the user owns/has role for the
  resource. Never trust IDs, prices or roles sent by the client.
- Validate all input on the server (schema validation, e.g. Zod). Use parameterised queries.
- Never render untrusted HTML; if unavoidable, sanitise with DOMPurify.
- Add rate limiting to auth, forms and AI endpoints.
- Before adding a dependency, confirm it exists, is maintained and is the correct package name.
  Prefer fewer dependencies.
- Return generic error messages to users; log details server-side without secrets or PII.

## Quality rules
- TypeScript strict; no `any` unless justified in a comment.
- Every screen handles loading, empty, error and success states.
- Semantic HTML, labels on inputs, visible focus, alt text, contrast ≥4.5:1,
  respect prefers-reduced-motion.
- Optimise images (dimensions set, modern formats, lazy below the fold).
- Each page has a unique title, meta description and one h1.
- Don't invent testimonials, stats or logos. Use placeholders clearly marked TODO.
- Keep components small; reuse existing components before creating new ones.
- Explain any security-relevant change in the commit message.
```
