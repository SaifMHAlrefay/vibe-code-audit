# Vibe-Code Audit

**Find and fix what AI-built apps commonly get wrong: leaked keys, missing RLS, client-only auth, IDOR, rate limits, XSS, hallucinated packages, AI-slop design, broken states, accessibility, performance, SEO and launch basics.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Web security & quality). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Test only systems you own or are authorised to test.

## What's inside

```
vibe-code-audit/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/a11y-perf-seo.md` | Accessibility, performance, SEO |
| `references/code-ops-legal.md` | Code quality, operations and legal |
| `references/design-ux-fixes.md` | Design and UX fixes for AI-generated sites |
| `references/launch-checklist.md` | Pre-launch gate |
| `references/project-rules.md` | Paste-ready rules for AGENTS.md / CLAUDE.md / .cursor/rules |
| `references/security-catalogue.md` | Security catalogue for AI-built apps |
| `references/sources.md` | Sources |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/vibe-code-audit ~/.claude/skills/vibe-code-audit
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/vibe-code-audit .claude/skills/vibe-code-audit
```

**Claude.ai / Claude desktop app**: download [`dist/vibe-code-audit.skill`](dist/vibe-code-audit.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> I built this with Lovable — is it safe to launch?

> Check my Supabase tables for RLS problems.

> Make this landing page look less AI-generated.

> Give me a pre-launch checklist for my Next.js app.

> Write rules for CLAUDE.md so the agent stops making these mistakes.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
