# PRODUCT.md — GL Homepage Search Prototype

## What
High-fidelity interactive prototype of a homepage program-search experience for Great Learning (mygreatlearning.com), built for a stakeholder design review. Single self-contained `index.html` (vanilla HTML/CSS/JS, Google Fonts only, works offline from the filesystem).

## Source of truth
`US_Homepage_Search_PRD_v1.md` — defines the four search states, edge cases (login-intent, university-name, no-match, abandonment), two personas (cold upskiller, counselor-called prospect), the in-place vs. redirect debate, and the Mixpanel event taxonomy. Two PNG screenshots define the visual language of the current desktop/mobile homepage.

## Register
Product UI (search experience) presented inside a faithful marketing shell. Familiarity over novelty; the search must read as native to the existing site.

## Platform
web (desktop-first 1440px; mobile 390px simulated in a device frame; real-mobile works via container queries)

## Visual system (fixed — from live-site screenshots)
- Primary blue `#2B6CF6` (buttons, links, accents); dark navy headings `#1E2432`; body gray `#5B6270`; white bg.
- Poppins 600/700 headings; Inter 400/500 body. 8–12px radii, subtle shadows, generous whitespace.
- CTAs: solid blue, uppercase, letter-spaced ("DISCOVER AI PROGRAMS →").
- Search entry must read quieter than the Explore Programs CTA: outlined, no fill.

## Non-negotiables (PRD)
- Zero layout shift under the overlay; search never occludes the AI chat bubble.
- Typeahead <100ms perceived, 120ms debounce, typo-tolerant (Levenshtein ≤2 + prefix + substring).
- Typeahead structure (v2 stakeholder feedback): query-scope suggestions first, then "Related Programs" (campus-image thumb + program title + university · duration), then "View all". Results view shows the card grid immediately — filters removed for now (they pushed cards down); if reinstated, they must never silently return zero (auto-relax + notice).
- Every analytics event keyed on structured properties, never button text.
- prefers-reduced-motion respected (placeholder rotation, panel transitions).
