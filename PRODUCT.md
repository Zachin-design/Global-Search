# PRODUCT.md — GL Homepage Search Prototype

## What
High-fidelity interactive prototype of a homepage program-search experience for Great Learning (mygreatlearning.com), built for a stakeholder design review. Single self-contained `index.html` (vanilla HTML/CSS/JS, Google Fonts only, works offline from the filesystem).

## Source of truth
`US_Homepage_Search_PRD_v1.md` — defines the four search states, edge cases (login-intent, university-name, no-match, abandonment), two personas (cold upskiller, counselor-called prospect), the in-place vs. redirect debate, and the Mixpanel event taxonomy. Two PNG screenshots define the visual language of the current desktop/mobile homepage.

## Register
Product UI (search experience) presented inside a faithful marketing shell. Familiarity over novelty; the search must read as native to the existing site.

## Platform
web, fully responsive (desktop ≥1100px · tablet 720–1099px · mobile <720px via container queries; no device-frame simulation)

## Visual system (fixed — from live-site screenshots)
- Primary blue `#2B6CF6` (buttons, links, accents); dark navy headings `#1E2432`; body gray `#5B6270`; white bg.
- Poppins 600/700 headings; Inter 400/500 body. 8–12px radii, subtle shadows, generous whitespace.
- CTAs: solid blue, uppercase, letter-spaced ("DISCOVER AI PROGRAMS →").
- Search entry must read quieter than the Explore Programs CTA: outlined, no fill.

## Non-negotiables (PRD)
- Zero layout shift under the overlay; search never occludes the AI chat bubble.
- Typeahead <100ms perceived, 120ms debounce, typo-tolerant (Levenshtein ≤2 + prefix + substring).
- Typeahead structure (v2 stakeholder feedback): query-scope suggestions first, then "Related Programs" (campus-image thumb + program title + university · duration), then "View all".
- Every analytics event keyed on structured properties, never button text.
- prefers-reduced-motion respected (placeholder rotation, panel transitions).

## Settled decisions (v5, 2026-07-17)
- **Redirect approach is final** — submits navigate to a dedicated results page (SEO team: results/domain/university landing pages become backlinkable SEO assets; free-text query pages must stay noindexed per Google guidance). Result clicks on that page fire `result_clicked` with `view:"results_page"` — measurement continuity is required in production.
- **CTAs are Title Case** everywhere ("View Program", "Discover AI Programs", "Talk to an Advisor").
- **Program cards show no domain chip** — title + university + duration · format only.
- **No-match page ladder:** message → domain chips → university pills → popular programs → advisor banner.
- **No keyboard-shortcut chrome** (slash badge, key-hint footer removed); arrow-key/Escape a11y behavior retained.
- Demo drawer removed; the analytics event stream remains the only demo overlay.
