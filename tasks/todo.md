# GL Homepage Search Prototype — Build Plan

## Component / state breakdown (proposed before code)

### Shell components
- [x] **Sticky nav** — logo (SVG G mark + stacked wordmark), Explore Programs (solid blue), search field (outlined, 260→440px on focus), links (Career Support, Success Stories, Enterprise), More dropdown (For Recruiters inside, tagged "MOVED"), Login. Mobile variant: logo · Programs · search icon · hamburger. Links collapse into More below 1220px container width.
- [x] **Hero** — split layout: "Learn AI. Lead Innovation." + subhead + DISCOVER AI PROGRAMS →; right gradient visual with floating chips; carousel arrows + dot indicators. Mobile: dark-overlay style per screenshot. Hero-entry variant: search band between subhead and CTA.
- [x] **Trust strip + domain section** — "Programs from the world's best universities" with 4 domain cards (live program counts from data) + navy footer.
- [x] **AI chat bubble** — fixed bottom-right, z-index above overlay backdrop AND above mobile sheet (PRD: search never occludes it); desktop panel max-height capped to keep clear of it.

### Search machine (one controller, three triggers: nav field / hero band / mobile sheet)
`closed → trending → typeahead → typeahead_empty → results → no_results` (+ login-row modifier, + university pre-filter path)
- [x] S1 Trending — "Trending in the US", 6 chips, tap = submit.
- [x] S2 Typeahead — ≥2 chars, ≤6 rows (uni logo+name bold → program → duration · format), fuzzy matcher, match highlighting, Enter-hint pulse after 2.5s idle.
- [x] S3 Typeahead-empty — 4 Popular-programs cards (PRD C9 order: UTA AI/ML, MIT DSML, JHU Agentic, UTA DSBA).
- [x] S4 Results — in-panel grid + Domain/University/Duration chip filters with facet counts + auto-relax notice + "Explore all of {Domain} →".
- [x] S5 Submit no-match — "We couldn't find '{q}'" + 9 domain chips + TALK TO A PROGRAM ADVISOR CTA.
- [x] S6 Login-intent — login shortcut as first row ("login", "olympus", "my courses", typo-tolerant).
- [x] S7 University query — results with university filter pre-applied; unchecking widens to full catalog.
- [x] Overlay mechanics — absolute-positioned (zero layout shift), dim backdrop below nav z-level, Esc/backdrop/back close, ARIA combobox (aria-expanded/activedescendant, role=option), arrow-key traversal w/ wrap, hover-sync, focus management, mobile full-screen sheet with autofocus + status-bar illusion.

### Matcher (DOM-free core, node-tested)
- [x] normalize/tokenize (stopwords) → tokenScore: exact > prefix > substring > prefix-cut fuzzy ("jon"→"johns") > Levenshtein ≤2; weighted haystack (university 1.15 > program/aliases 1.0 > domain 0.85); one-miss allowance on 3+ token queries; phrase + popularity boosts.
- [x] Whole-query detectors: university, domain, login-intent. Duration buckets (<6, 6–12, 12+).

### Data
- [x] 31 programs inline — MIT ×6, UT Austin ×5, Johns Hopkins ×4, Great Lakes ×8, Northwestern ×4, Duke CE ×4 across 9 domains; fields id/program/university/domain/duration/months/format/popular/rank/aliases.

### Demo tooling (real-viewport layer, outside device frame)
- [x] Drawer (bottom-left, starts as pill): Desktop/Mobile-390 viewport (device frame + container queries), Nav/Hero entry, In-place★/Redirect results, 7 state jumps (2/3/6 use simulated char-by-char typing, instant under reduced motion).
- [x] Redirect mode: fake bare domain page + context-loss banner; result clicks there intentionally fire NO events (measurement loss made visible).
- [x] Event log (bottom edge, terminal): 12 PRD events + filter_relaxed/advisor_cta_clicked/explore_domain_clicked, Mixpanel-style envelope (distinct_id, session_id, viewport, entry_placement, results_mode), color-coded, collapsible.

### Quality bar
- [x] 120ms debounce; instant render; zero layout shift (overlay fully absolute); works 1440px & 390px (container queries → real phones too); prefers-reduced-motion (static placeholder, no animations, instant typing sim); rotation pauses on focus/value/open.

## Verification (evidence)
- [x] `node --check` on extracted 967-line script → clean.
- [x] 41/41 node assertions on extracted core: "jon hopkins agentic"→JHU Agentic top; "mashine lerning"/"powr bi"/"data scince"/"cybersecurty" typos resolve; chip labels map to domains; "agentic ai" stays program-level; university/login detectors incl. typos; zero-match queries return empty; data integrity (ids, fields, buckets, popular order).
- [x] 24 headless-Chrome screenshots (1440 desktop ×11 states/modes, mobile frame ×4, narrow 1100) — visually inspected, no uncaught JS errors.
- [x] Filter auto-relax verified live: Duke CE + "6–12 months" → 0 → relax → amber notice + `filter_relaxed` event.

## Review

**Fixed during verification:** mobile nav controls leaking onto desktop (display specificity); nav links wrapping when field expands (nowrap + collapse-to-More <1220px); panel/sheet entrances switched to keyframes (transitions don't fire from `display:none`); `openOverlay` clobbering submit-set views (`keepView` flag); typeahead program/meta lines were inline spans (now block → 3-line hierarchy per spec); yellow default `<mark>` in cards; advisor CTA arrow wrap; login row stacking; "Press Enter" → "See all results" on touch; drawer now starts as pill (was covering hero).

## v2 — stakeholder feedback round 1 (2026-07-13)

- [x] **Filters removed from results** — grid renders immediately under the header; university queries now filter the base set directly. Auto-relax machinery removed with them (filter CSS kept for easy reinstatement); `filter_applied`/`filter_relaxed` no longer fire.
- [x] **Suggestions-first typeahead** (emeritus-style reference): up to 5 query-scope rows (raw query first, completions bolded, typo-tolerant via `suggestFor()` over a config-driven `SUGGESTION_POOL` in the testable core) → "Related Programs" header → 4 program rows (campus thumb + program title + university · duration subtitle) → "View all Related Programs →" button (keeps the idle-pulse hint + Enter submit). New `suggestion_clicked` event.
- [x] **Campus-scene thumbnails** replace initials tiles everywhere (typeahead rows, popular/results/redirect cards) — six distinct flat inline-SVG scenes (dome/tower/columns/modern/gothic/spire), offline-safe, no gradient-id collisions.
- [x] Verified: `node --check` clean; 11/11 node assertions (suggestions incl. "dta" typo + regressions on matcher/detectors); 6 headless screenshots inspected (desktop "data" vs reference, fuzzy jump, popular, results, MIT, mobile sheet).

## v3 — stakeholder feedback round 2 (2026-07-13)

- [x] **"You previously searched"** — on-open panel now leads with up to 4 recent queries (clock rows, `recent_search_clicked` event, localStorage-persisted, deduped; seeded with "agentic ai"/"data science" on first run so reviewers see the repeat-user state).
- [x] **"Keep exploring"** — resume section under recents with the last 1–2 viewed programs (photo row, fires `result_clicked` view:`keep_exploring`; seeded with JHU Agentic — the Persona 2 story). Real clicks update both lists.
- [x] **Real campus photos** — verified 6 Unsplash CDN images (curl 200 + visually inspected/assigned per university) hotlinked at 2× thumb size; the flat-SVG scenes remain underneath as automatic offline fallback (`onerror` removes the img). Footer credits Unsplash.
- [x] **Full-width primary "VIEW PROGRAM →" CTA** on all result/popular/redirect cards (solid blue, uppercase, darkens on card hover) replacing the text link that read as broken.
- [x] Verified: `node --check` clean; screenshots — desktop on-open (3 sections), results (photos + CTAs), mobile sheet, and an offline run with images.unsplash.com blackholed proving the SVG fallback.

## v4 — stakeholder feedback round 3 (2026-07-13)

- [x] **Redirect page reads as real product** — amber demo banner and "back to homepage" ghost button removed; a bottom "Explore more programs" banner (solid CTA) now routes back to the homepage.
- [x] **No-match never dead-ends, everywhere** — both the in-panel state and (new) redirect-mode full page follow: message → domain chips → Popular programs cards → "Talk to an advisor" banner. Redirect-mode zero-result submits now reach the page (previously stayed in-panel). Domain chips on the fake page re-render it per domain (silent, preserving the measurement-loss narrative).
- [x] **Search-entry control removed** from the demo drawer (nav placement is the decision); hero-band code left dormant.
- [x] **First-time-visitor on-open state** — when no history exists, trending is followed by 2 popular courses (photo rows); clicking one seeds "keep exploring" naturally.
- [x] **"Wipe search history" control** in the drawer clears recents + viewed (writes empty arrays so seeding doesn't re-fire) — full lifecycle now demoable: wipe → first-time → search/click → repeat-user.
- [x] Verified: `node --check` clean; 7 screenshots — first-time panel, enriched no-match (top + advisor banner), clean redirect page (top + explore banner), redirect no-match page.

**Known limits (deliberate):** headless-Chrome 500px min window means "real 390px" was verified via the device frame (exact 390 container) — real-device iOS QA remains a PRD launch requirement anyway; `no_result_search` fires on submit-with-zero only (typing-stage zeros are covered by `search_abandoned` fragments, avoiding per-keystroke spam); redirect-mode program clicks intentionally log nothing (that's the argument); Google Fonts degrade to system stack offline.

## v5 — final design polish (2026-07-17)

- [x] **Redirect is the results approach** (SEO team rationale: results/domain/university pages as backlinkable SEO assets — verified with the caveat that free-text query pages should stay noindexed per Google guidance; curated domain/university landing pages are the real asset). In-panel `results`/`no_results` states, filter CSS and `explore_domain_clicked` removed; every submit routes to the full results page. Results-page clicks now FIRE events (`result_clicked` view:`results_page`, `advisor_cta_clicked`) — the v1 "measurement loss" narrative is retired; production must keep event continuity on the results page.
- [x] **Fully responsive** — device-frame/status-bar simulation removed; new tablet container queries (720–1023: nav search flexes; 720–1099: hero stacks centered, arrows hidden). Verified at 1440 / 834 / 500 real windows + true-390 container (headless Chrome min-width 500 workaround). `viewport` event property now computed (mobile/tablet/desktop).
- [x] **Demo controls removed** — drawer, state jumps, typing sim, results-mode & viewport toggles, wipe-history, and localStorage seeding (first-time state is now the natural default; event stream kept as the only demo layer).
- [x] **Keyboard-shortcut chrome removed** — slash badge, "/" global handler, ↑↓/Enter/Esc footer hints (arrow-key + Escape behavior itself retained for a11y). Hint text now "Search programs by skill, university or program name — typos are okay."
- [x] **Title Case CTAs** everywhere — Discover AI Programs, View Program, Talk to an Advisor, Explore More Programs, Login, Search (uppercase/letter-spacing styling dropped).
- [x] **Domain chip removed from program cards** (duration · format kept).
- [x] **No-match page ladder reordered:** message → domain chips → **Browse by university pills (MIT, UT Austin, Johns Hopkins, Great Lakes, Northwestern, Duke CE)** → popular programs → advisor banner. Uni pill = real search (`search_submitted` trigger:`university_chip`). Breadcrumb "Home" is now clickable.
- [x] Verified: `node --check` clean · 15/15 node assertions on extracted core (typos, detectors, suggestions, popular order, data integrity) · 12 headless-Chrome screenshots across desktop 1440 (initial/typeahead/results/no-match), tablet 834, mobile true-390 (initial/sheet/no-match) — no stale refs to removed features (grep-verified).
