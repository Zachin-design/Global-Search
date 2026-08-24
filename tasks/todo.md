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

## Developer handover — component specification (2026-08-05)

**Ask:** dev wants a Figma file with all components, variants and states before building. Deliverable: a self-documenting HTML spec that serves as both the Figma build brief and the dev contract.

- [x] `component-spec.html` — 2057 lines, self-contained (Google Fonts only). Left TOC with scroll-spy, click-to-copy tokens, print styles.
- [x] **Approach section (01)** — 7-step Figma build plan: page structure (6 pages), two-layer variable collections (primitive → semantic, so dark mode is one collection later), property-type decision table (variant vs boolean vs instance-swap vs text) with the combinatorial-trap warning, dual state modelling (variant axis for review + interactive components for prototyping), Figma↔CSS↔data-attribute naming convention, auto-layout exactness (stroke inside, % line-heights), Code Connect. Estimate 4–5 days.
- [x] **Foundations (F1–F5)** — 22 colour tokens, 25 text styles, control-height/space/radius/elevation/z scales, 15 motion timings, 15 icons + campus-thumbnail two-layer system.
- [x] **29 components / 119 state specimens (C1–C7)** — product CSS lifted verbatim and scoped under `.spx`, with every pseudo-class paired to an `.is-*` twin so hover/active/focus/kb-active render side by side while staying live. Each component ships anatomy, spec table, Figma property block, dev + a11y notes.
- [x] **Behaviour (B1–B5)** — state-machine SVG + transition table + 4 composed panel states at real 720px width; both destination pages; responsive matrix across 5 ranges + 7 Figma frame widths; full ARIA combobox contract + keyboard map + announcement strings; 14-event analytics contract with the 3 deliberate asymmetries.
- [x] **Open gaps (H1)** — 20 items with recommendation + owner, ordered by cost of deferral. Top 5: no loading state, no error state, no disabled state, 3 failing contrast pairs, 1.40:1 input border.
- [x] Verified: computed all 30 published contrast ratios with the WCAG relative-luminance formula in Python (not estimated) — found `--blue` on `--blue-50` = 4.13:1, on `--field` = 4.16:1, on `#E7EBF2` = 3.84:1 (all fail AA; `--blue-deep` fixes all three at 5.2–5.6:1), and `--line-strong` = 1.40:1 as an input boundary (fails 1.4.11's 3:1).
- [x] Verified: tag balance (21 section / 29 article / 31 table / 179 svg / 1256 div all matched), 24 internal anchors all resolve, no leftover build markers, cover claim of "119 states" recounted from the DOM after finding the first figure (96) was wrong.
- [x] Verified: headless-Chrome render at 1440px inspected across cover, F1 colour, F2 type, F3 scales, F4 motion, F5 icons, C1–C3 specimens — all state cards, forced states, checkerboard grounds, captions, contrast pills and Figma blocks render. A 60000px-tall screenshot dropped card chrome; reproduced correctly in an isolated harness, confirming a Chrome tall-canvas artifact rather than a CSS fault.

### Edge-case second pass (2026-08-17) — H1 grown from 20 to 38

Drove the built prototype into untried states (extreme widths with the field focused, pathological queries, one-shot code paths) rather than only reading the design. Four reproduced with screenshots, fourteen verified in source.

- [x] **#21 Nav clips Login at ~1220–1330px whenever the field is focused** — the 1219 link-collapse threshold is ~120px too low; all links + More + Login render while the field expands to 440, the row overflows and `#screen{overflow:hidden}` clips it. Login half-cut at 1300, absent at 1240, clear at 1340. Invisible in 1440 review because it only appears on focus. Also cross-referenced into B3 with a new 1240 frame width.
- [x] **#22 No `maxlength` anywhere** — a long unbroken query overflows the no-match `<h1>` (no `overflow-wrap`) out of the container; matcher also has no query-token cap, so a pasted paragraph runs Levenshtein × every haystack entry per 120ms debounce.
- [x] **#23 Results page clears the query from the field** (`syncInputs("")`) — you can't see or refine what you searched.
- [x] **#24 University-scoped results pages show 6 identical thumbnails** — imagery keyed to university becomes wallpaper on exactly the curated pages the SEO strategy is built around.
- [x] **#25 No URL/history/deep-link contract at all** — zero History API usage; the redirect approach exists solely to create linkable indexable URLs and the URLs were never specified. Largest hole in the handover.
- [x] #26 no focus move or announcement on page swap · #27 crossing 720px with the overlay open leaves the desktop panel shown in a mobile layout (resize handler only repositions) · #28 `role="menu"` with zero keyboard implementation · #29 no `inert` behind the `aria-modal` sheet · #30 panel is DOM-last so Tab order ≠ visual order · #31 zero-result queries written to recents (`pushRecent` runs before results are computed) · #32 live region announces total matches while rendering 4 · #33 reduced motion deletes the enter-hint and freezes the placeholder — function removed, not just motion · #34 no pagination/result cap/sort · #35 no "search instead for X" escape hatch · #36 trending chips route to noindex free-text pages, undercutting the SEO rationale · #37 every keystroke prefix logged as a query string (PII) · #38 seven smaller undefined behaviours.
- [x] Verified: reproduced #21–24 in headless Chrome via injected harnesses (binary-searched the clip band 1240/1300/1340); confirmed #22/#25/#27/#28/#29/#31 by grep (`maxlength`=0, `pushState|history.`=0, `inert`=0, resize handler calls only `positionPanel`, `pushRecent(q)` at :1322 precedes `detectUniversity` at :1323). Doc structure re-validated after edits — 21/21 sections, 33/33 tables, 290/290 rows, all 24 anchors resolve.

**Lesson candidate:** the first-pass gap list came from reading the design and found zero of these. Every one of the four reproduced items required *driving* the artefact. Design review catches what a screen looks like; only interaction catches what it does at the edges.

## v6 — Figma flow sync + truncated typeahead (2026-08-24)

**Ask:** the Homepage V3 Figma (`Global HomePage Search` board) diverged from the built prototype in a few flow-level ways; sync `index.html` to it, and add a new pattern — when a typed query has more than 2 matches, cap the typeahead list to 2 and nudge the user to the full results page instead of dumping everything inline.

Diffed the whole board (position variants, `Search Bar`/`Program Card`/`Dropdown Menu` component specs, `Desktop_Search Success`/`Desktop_No Result` destination pages) against the running prototype rather than assuming from filenames — the `Dropdown Menu` component sheet turned out to already spec the exact "Top Matches + See All N Results" pattern being asked for.

- [x] **Typeahead → "Top Matches"** — renamed from "Related Programs"; caps to 2 rows (was 4). When more than 2 matches exist, a messaging strip (`{remaining} more results for "{query}"` + subtext) and a full-width **"See All Results →"** button replace the old text link, reusing the existing `.adv-banner` component rather than introducing new CSS. Below 2 total matches, the plain link remains — nothing to nudge toward. This also resolves handover gap **#31** (nothing is written to recents mid-type anymore, because recents are gone — see below).
- [x] **Dropped "You previously searched"** — the recent-text-query section no longer appears; pre-typing panel is now Keep Exploring → Trending Domains (renamed from "Trending in the US"), matching the Figma `Desktop_lead` frame. Removed the now-dead `pushRecent`/`recentSearches`/`gl_recent_searches` machinery and the `recent_search_clicked` event entirely rather than leaving it orphaned.
- [x] **Query persists in the field on the results page** — resolves handover gap **#23**. `doRedirect()` now calls `syncInputs(query)` instead of clearing it. Caught in testing that this leaves stale text behind when the user then clicks Home/"Explore More Programs" back to the homepage — added `syncInputs("")` to the `rp-home` handler so leaving the search context actually clears it.
- [x] **No-result page drops the "Talk to an Advisor" banner** — now ends on the same "Explore More Programs" banner as the success page (Figma no longer shows a distinct advisor CTA here), factored into one `exploreBannerHTML()` helper shared by both branches. Removed the now-unreferenced `rp-advisor` handler and `advisor_cta_clicked` event.
- [x] **Nav search field gets an inline submit button** — a blue circular ↵ (`.gl-go`, reuses the `data-go` wiring already used by the hero/mobile fields) next to the clear ×, matching the Figma `Search Bar` component. Visible only once there's a query, same as the clear button.
- [x] **Results-page cards redesigned** — the compact logo+text `.pcard` row is replaced on the results/no-result pages (both the main grid and the no-result "Popular programs" fallback) by a new photo-banner card (`rpCardHTML`/`.rpc`): full-width campus photo (reusing the existing `CAMPUS` photo/SVG-fallback data), a white "logo" badge floating on the photo bottom-left (university name + a colored accent bar using the until-now-unused `UNIVERSITIES[].color` field — no fabricated logo marks, since we don't have real ones), department caption, bold 2-line title, duration · format meta, and a plain blue **"View Program →"** text link replacing the old full-width button — matching the Figma `Course card with UNI: Desktop` component. Scoped narrowly to the `.rp-grid` contexts; the compact `.pcard` used by the in-panel typeahead-empty popular grid is untouched (Figma doesn't redesign that state).
- [x] Verified: `node --check` on the extracted script — clean. Headless-Chrome (real Chrome via CDP) run through: first-time trending panel, "Data" typeahead (Top Matches + "5 more results" banner + CTA), field close-up, results page (query retained, new photo cards with real Unsplash images loading), no-result page (new cards in the Popular fallback, bottom banner confirmed as Explore, not advisor), returning-user panel (Keep Exploring → Trending Domains, no recents section), mobile sheet at 390px and mobile results page at 390px (grid collapses to one column cleanly, no overflow). No console errors in any state.
