# Lessons

## 2026-07-13 — Stakeholder feedback round 1 (GL search prototype)

1. **Don't front-load filter UI in a results panel.** Three rows of filter chips pushed the program cards below the fold and read as distraction. Cards first; refinement controls only if/when asked. Rule: in demo surfaces, the primary content (what the user searched for) must be visible without scrolling past controls.
2. **Typeahead = query-scope suggestions first, programs second.** The stakeholder's mental model follows the emeritus.org-style pattern: magnifier-icon suggestion strings (typed text plain, completion bold) → "Related Programs" section header → program rows → "View all" button. Rule: when a reference image is provided, match its section order and hierarchy exactly before adding my own ideas.
3. **Imagery over lettered tiles.** Initials-in-a-colored-box ("MIT", "UT") read as more text, adding visual load. Small campus-scene thumbnails (even procedural SVG placeholders) read as images and lighten the row. Rule: avatar-style letter tiles are a fallback, not a default — prefer pictorial placeholders.
4. **Program-title-first rows beat university-first when a reference shows it** — even though the PRD argued university-first for credibility. The university still appears as the subtitle, preserving the data. Rule: PRD arguments inform defaults; direct stakeholder feedback on a shown artifact overrides them, and I keep the underlying data visible in a quieter slot rather than deleting it.

## 2026-07-13 — Stakeholder feedback round 2 (GL search prototype)

5. **Repeat users need their history surfaced before they type.** "You previously searched" rows + a "Keep exploring" resume section on open serve Persona 2 directly (PRD had this only as P1). Rule: for any search surface, design the pre-typing state around the returning user, not just cold discovery — and seed demo data so the state is visible in review without priming.
6. **A text-link CTA inside a card reads as broken to stakeholders.** "View program →" as a bare blue link looked unfinished; the expected treatment is a full-width solid primary button. Rule: card-level primary actions get real button treatment; links are for secondary/inline actions.
7. **"Self-contained" loses to "looks real" once stakeholders see placeholders** — they asked for Unsplash photos over my SVG scenes. Resolution that satisfies both: hotlink the free CDN image with the procedural fallback kept underneath (`onerror` → SVG), so the demo is photoreal online and never breaks offline. Rule: when constraints conflict (offline vs realism), layer rather than choose.

## 2026-07-13 — Stakeholder feedback round 3 (GL search prototype)

8. **Keep demo meta-commentary out of the simulated UI.** My redirect-page banner and "back to homepage (search starts over)" ghost button annotated the argument instead of simulating the page — the stakeholder removed both. Commentary belongs in the demo drawer notes and the event log; every simulated surface should read as shippable product. (This is the second time annotation got cut — v2 cut the "MOVED" tag idea's siblings; make it a default.)
9. **Every terminal state must route toward conversion.** No-match screens get the full ladder: domains → popular programs → advisor banner; results pages end in an "explore more" banner to the homepage rather than a dead stop or a bare back-link. Rule: end every state with the next-best action, ordered from specific to human help.
10. **Demo states must be reachable via controls, not preconditions.** Seeding history made the first-time state unreachable until they asked for a wipe control. Rule: any state that depends on stored data needs a demo control to enter AND exit it (seed + wipe).
