# Accessibility, performance, SEO

## Accessibility (WCAG 2.2 AA) — most common failures (WebAIM Million 2026)

Low contrast text · missing alt text · empty links/buttons (icon-only without accessible name) ·
missing form labels · missing document language · skipped heading levels.
Also typical in AI builds: `div` with `onClick` instead of `button`; no visible focus style
(`outline: none`); modals that don't trap/return focus; carousels/auto-play without pause;
animations ignoring `prefers-reduced-motion`; keyboard traps.

Fixes: semantic HTML first (`button`, `a`, `nav`, `main`, `label`), `aria-label` only when no
visible text, `:focus-visible` styles, `lang`/`dir` attributes (Arabic `dir="rtl"`), focus
management in dialogs (native `<dialog>`), reduced-motion media query, target size ≥24×24 px.
Test: keyboard only, axe DevTools/Lighthouse, a screen reader (NVDA/VoiceOver) on key flows.

## Performance (Core Web Vitals: LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1 at p75)

Common AI-build problems → fixes:
- Huge unoptimised images → responsive `srcset`, AVIF/WebP, width/height set, lazy-load below fold,
  `fetchpriority="high"` on the LCP image.
- Heavy JS bundles (whole icon/animation libraries, client components everywhere) → tree-shake,
  dynamic import, server components, remove unused deps.
- Layout shift from fonts/ads/late content → `font-display: swap` + size-adjusted fallbacks,
  reserved space.
- Long tasks blocking input → break up work, avoid heavy hydration, debounce handlers.
- 3D/WebGL hero blocking load → lazy-start after LCP, poster image fallback, pause offscreen.
Measure: PageSpeed Insights (field + lab), Chrome DevTools Performance, WebPageTest.

## SEO

Unique `<title>` and meta description per page · one `h1` · server-rendered content (not only
client-rendered SPA) · `sitemap.xml`, `robots.txt` (don't ship `Disallow: /` from staging) ·
canonical URLs · Open Graph/Twitter cards · structured data (Organization, LocalBusiness,
Product) validated with Rich Results Test · `hreflang` for Arabic/English versions · descriptive
URLs · internal links · no "Lovable/Vercel app" default titles and favicons · Search Console set up.
