# Design and UX fixes for AI-generated sites

## AI-slop tells → fixes

| Tell | Fix |
|---|---|
| Purple/indigo-to-blue gradients everywhere, glowing blobs | Brand-derived palette: one primary, neutrals, one accent; gradients only with purpose |
| Default fonts (Inter everywhere) with no hierarchy | Pair a characterful display face with a readable text face; clear type scale |
| Centred hero + 3 identical feature cards + testimonials + pricing + FAQ in that order | Structure from the user's goal and content; vary layout rhythm |
| Emoji as icons, random Lucide icons on every heading | One icon set, used only where it aids scanning |
| Generic copy ("Unlock your potential", "Seamless", "Revolutionize") | Specific outcomes, numbers, the customer's words |
| Fake testimonials/logos/stats | Real proof only — or remove the section |
| Glassmorphism/shadows/rounded-2xl on everything | Consistent radius, elevation scale; restraint |
| Uniform spacing, no hierarchy | 4/8-pt spacing scale; group related items; generous whitespace around key content |
| Stock-looking AI images | Real product/people photos or consistent illustration style |
| Dark mode with low-contrast grey text | Check contrast ≥4.5:1 for body text |

## States every screen needs

Loading (skeletons for content, spinners only for short actions) · empty (explain + primary
action) · error (what happened + how to fix + retry) · success (confirmation) · partial/offline ·
permission denied · long content and very long names · zero/one/many items.

## Forms

Labels (not placeholders as labels), correct input types and `autocomplete`, inline validation on
blur, error messages next to fields, preserve input on error, disable double submit, clear
success state, sensible defaults.

## Navigation and mobile

Working links (no `href="#"`), active states, 404 page, back button behaviour, tap targets
≥24×24 px (44 recommended), no horizontal scroll at 320 px, sticky elements not covering content,
`100dvh` instead of `100vh`, `font-size ≥16px` on inputs (iOS zoom).

## Copy

Clear headline that says what it is and for whom, one primary CTA per view, consistent
terminology, no lorem ipsum or placeholder text, real contact details, correct spelling and
Arabic/English consistency for bilingual sites.
