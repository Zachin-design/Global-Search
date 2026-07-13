# PRD: Homepage Program Search — US First

**Author:** Sharansh Kumar · **Draft v1.1** · July 10, 2026 **Data:** Mixpanel Prod-GL, last 90 days (Apr 11 – Jul 10), unique users, same-session conversion. Every number links to its live report. Full evidence: [US\_Search\_Data\_Readout.md](http://./US_Search_Data_Readout.md) · [Baselines board](https://mixpanel.com/project/1114146/app/boards#id=11355764). **Organic definition used throughout:** `utm_source` ∈ organic, Organic, google, Google, search, Search, chatgpt.com — same convention as our [User Journeys board](https://mixpanel.com/project/1114146/view/108375/app/boards#id=11273716).

---

## 1\. The problem

People land on our homepage and can't find the program they came for.

For US visitors — our primary growth market — the numbers make this concrete. Only 7 out of every 100 US homepage visitors reach any program page in a session, against 15.5 for India ([C1](https://mixpanel.com/project/1114146/view/108375/app/insights#WmNbsbDaML2D)). The paths we built for discovery barely register: in an entire quarter, just 487 US visitors reached a domain page and 115 reached a university page ([C2](https://mixpanel.com/project/1114146/view/108375/app/insights#4gCeDvs1pYVq), [C3](https://mixpanel.com/project/1114146/view/108375/app/insights#wiwmUUkvm7jM)) — even though our catalog is led by MIT, UT Austin, and Johns Hopkins.

For the business, every visitor who can't find their program is a lost lead. US application registration sits at 1.16% vs India's 4.36% ([C4](https://mixpanel.com/project/1114146/view/108375/app/insights#3RNLTK2sdhkK)). And we rarely get a second chance: 53.5% of US visitors come exactly once in 90 days ([C7](https://mixpanel.com/project/1114146/view/108375/app/insights#N7Rax7eTGY3W)).

One more signal that people want a faster way in: the AI chat bubble is the single most-clicked element on our homepage — 14.8% of US visitors click it, three times the rate of the Explore Programs button ([C8](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb)). Visitors are already asking us to just take them to the thing. Today there is no search box to do that.

## 2\. What the organic cut tells us

Filtering to our organic sources only (definition above), the picture sharpens ([C11a](https://mixpanel.com/project/1114146/view/108375/app/insights#C9oLD85zaVBz)/[C11b](https://mixpanel.com/project/1114146/view/108375/app/insights#1ZNJCG2Ca7iV)/[C12a](https://mixpanel.com/project/1114146/view/108375/app/insights#q8KFYAjEPFSV)/[C12b](https://mixpanel.com/project/1114146/view/108375/app/insights#R38sE87JzxCg)):

| Organic sources only (90d) | Entrants | → Program page | → Application |
| :---- | :---- | :---- | :---- |
| US | 2,651 (4.6% of US traffic) | **29.3%** | **5.0%** |
| India | 24,679 (16.5% of India traffic) | 17.5% | 3.7% |

Two things jump out. First, **US organic visitors are our best-converting cohort anywhere** — better than India's average. When a US visitor arrives with tagged intent, the homepage works. Second, they're rare: 83% of US homepage traffic carries no utm\_source at all, and that untagged majority converts at just 4.6% to program pages and 0.65% to application ([C11a](https://mixpanel.com/project/1114146/view/108375/app/insights#C9oLD85zaVBz)).

Within the organic set, chatgpt.com deserves its own line: 13,292 homepage entrants in 90 days sitewide, converting at 13.4% — and the 380 US ChatGPT visitors convert at 15%, twice the US average ([C13](https://mixpanel.com/project/1114146/view/108375/app/insights#sM4Pt8KzRPB6)). AI referrals are already a real channel for us.

So the search feature's real job is clear: **serve the untagged 83% who arrive without a labeled intent and currently get lost.** Organic visitors don't need routing help — they're proof of what a routed visitor looks like.

*(Honesty note: true SEO traffic carries no utms, so some real organic sits in the untagged bucket; and `google` without a medium split may include some paid. Worth one utm\_medium query before quoting this cohort as purely organic.)*

## 3\. Mobile and desktop

| 90d, HP → program page | Share of traffic | Conversion |
| :---- | :---- | :---- |
| **US desktop** (Windows, Mac, Linux, ChromeOS) | 79% | 6.5% — **8.2% once bot-Linux is excluded** |
| **US mobile** (iOS \+ Android) | 22% | 8.5% (iOS 7.7%, Android 10.3%) |
| Global desktop | 61% | 11.3% |
| Global mobile | 41% | 11.8% |

From [C5](https://mixpanel.com/project/1114146/view/108375/app/insights#TxJfCtmvBB3j)/[C6](https://mixpanel.com/project/1114146/view/108375/app/insights#xR3bAvoBUTtn). The US is a desktop-first market — but note mobile slightly out-converts desktop, and iOS alone is 15% of US traffic. So: **design desktop-first, but mobile is not an afterthought, and iOS gets mandatory real-device QA.**

The bot caveat, once more because it matters: 26% of US "visitors" are Linux traffic converting at 3% in under a minute — a datacenter signature. Every US target in this PRD is set on the bot-excluded base of **8.4%**. Building the bot-exclusion cohort is a launch blocker. *(Organic-cohort × device split needs a saved cohort in the Mixpanel UI — the API can't stack those two breakdowns; small follow-up for analytics.)*

## 4\. Who we're building for

**Persona 1 — the cold upskiller.** *"I want to move into agentic AI. I land on the site, search 'agentic AI', and land on a program from a well-reputed university."* The data says this person exists and is underserved: AI dominates US card clicks (AI & ML 1,302, GenAI 733 — [C8](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb)) and every top US program destination is an AI program on a US-university microsite — UT Austin AI/ML (740 clickers), MIT Data Science (412), JHU Agentic AI (293) ([C9](https://mixpanel.com/project/1114146/view/108375/app/insights#62Q9WEvGMG5s)). For this person the university name *is* the credibility signal — results must lead with it.

**Persona 2 — the counselor-called prospect.** *"Great Learning called me about a program. I'm on the homepage trying to find the program we discussed."* Known users convert at 16% vs 12% anonymous ([A3](https://mixpanel.com/project/1114146/view/108375/app/insights#yhZBarSZ7Gvx)); 17.5% of US visitors are repeaters ([C7](https://mixpanel.com/project/1114146/view/108375/app/insights#N7Rax7eTGY3W)). This person knows roughly what they're looking for, often imperfectly spelled — our GSC data shows Americans misspell even our brand name a dozen ways. Search must forgive typos and take them straight to the program page.

**Who we're *not* building for:** existing learners heading to Olympus — about 21% of US homepage clicks ([C8](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb)). They'll type "login" into anything we give them, so we handle it gracefully (§5), but they are not the audience.

## 5\. The solution

A program search on the homepage, launched to US traffic first. It reuses the existing Global Search index (running site-wide at \~15.5K searches/month with 29% result CTR) with a new homepage experience in four states:

**Before anything — capture attention.** The search field sits in the hero with rotating placeholder text pulled from what US visitors actually click: *"Try 'agentic AI'"*, *"Search programs from MIT, UT Austin, Johns Hopkins…"*. The placeholder list is config-driven and refreshed from data, not hardcoded copy.

**On open — Trending Skills.** Tap the field and, before typing, you see trending skill chips seeded from measured US demand ([C8](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb)/[C9](https://mixpanel.com/project/1114146/view/108375/app/insights#62Q9WEvGMG5s)): Agentic AI, Generative AI, AI & Machine Learning, Data Science & Analytics, Data Analytics (Power BI), AI in Healthcare. Geo-aware — India gets its own list. One tap on a chip runs that search.

**On typing — Related Programs.** From the first few characters, matching programs appear directly: program name, university, duration. Typo-tolerant. Six results max, click goes straight to the program page — including our university microsites, which fire the same tracking ([C10](https://mixpanel.com/project/1114146/view/108375/app/insights#EDz7HxhhHBx2)), so nothing gets lost in measurement.

**On typing — No Related Programs : we should show popular program cards.**

**On search — results with filters.** If the query maps to a domain ("data science"), the user gets all programs for that domain, filterable by **Domain, University, and Program Duration**.

One recommendation on this last state, flagged for design review: show the program grid **in place** rather than redirecting to the existing domain pages. The evidence is against the redirect — US visitors use domain pages at 0.85%, and even in India the Home → Domain → Program journey completes for only 66 people a month ([board 11273716](https://mixpanel.com/project/1114146/view/108375/app/boards#id=11273716)). We still serve the domain-visits goal with an "Explore all of Data Science →" link on the results view. If we redirect instead, domain visits will look great while the user quietly leaks out — I'd rather not launder the problem.

### Edge cases

- **Typed but never completed:** don't interrupt. After a pause, a gentle "Press Enter to see all results" hint; if they leave the field, we log the partial query (`search_abandoned`). Those abandoned fragments are free research into what people wanted and didn't get.  
- **No match:** never a dead end. Clear message ("We couldn't find '{query}' — explore by domain instead"), domain chips, and a "Talk to a program advisor" CTA — which is exactly what Persona 2 needs when they can't remember the program name. Logged via the existing `no_result_search` event.  
- **Login-intent queries:** "login", "olympus", "my courses" get a login shortcut as the first result. A fifth of US clicks are these users; better routed than fought.  
- **University-name queries:** "MIT" pre-applies the university filter.

## 6\. Requirements (condensed)

**Must ship (P0):** hero search entry on desktop \+ mobile · trending chips on focus, geo-aware, config-driven · typo-tolerant typeahead ≤6 results showing program \+ university \+ duration, rendering under 500ms · in-place results with the three filters, never silently zero (filters auto-relax with a notice) · no-match flow with domain chips \+ advisor CTA · abandonment logging · direct-to-program-page routing with full event payload · login-intent shortcut · all events verified in Mixpanel at 5% ramp before going to 50/50.

**Fast follow (P1):** session-level recent searches (helps Persona 2\) · a synonym table fed weekly from no-result and abandoned queries · trending chips auto-ranked from trailing 28-day data.

**Non-functional:** bot-exclusion cohort before launch (blocker) · no homepage LCP regression beyond 100ms, and if the module fails the homepage renders exactly as today · desktop-first build with mandatory iOS device QA · every new event keyed on structured properties — nothing on `ButtonText`, the property that silently zeroed our old funnels ([board 11348136](https://mixpanel.com/project/1114146/view/108375/app/boards#id=11348136)) · search must not occlude the AI chat entry; the two may trade share and that's fine if net program reach rises.

## 7\. Success metrics

The north star is **not** search usage — it has no baseline, and we could triple it tomorrow by hiding the domain cards. Usage numbers are leading indicators only. Success means more people reaching programs.

|  | Metric | Baseline (90d) | Target |
| :---- | :---- | :---- | :---- |
| **Primary** | US → program-page reach (bot-excluded) | 8.4% ([C1](https://mixpanel.com/project/1114146/view/108375/app/insights#WmNbsbDaML2D)/[C5](https://mixpanel.com/project/1114146/view/108375/app/insights#TxJfCtmvBB3j)) | **≥9.9%** · ship at ≥9.3% |
| **Secondary** | US → application registration | 1.16% ([C4](https://mixpanel.com/project/1114146/view/108375/app/insights#3RNLTK2sdhkK)) | Directional up; a significant drop blocks ship |
| **Secondary** | US → domain-page visits | 0.85% ([C2](https://mixpanel.com/project/1114146/view/108375/app/insights#4gCeDvs1pYVq)) | ≥1.5% via "explore all" links |
| **Leading** | Search open rate | — | ≥8% of US visitors (chat's 14.8% is the ceiling, Explore Programs' 4.6% the floor) |
| **Leading** | Result click-through | site search does 29% | ≥30% |
| **Leading** | Zero-result rate | \~1–1.6% site-wide | ≤5% |
| **Leading** | Abandonment rate | — | measure month 1, then set |

**Cannibalization guardrails** (the concern you raised — clicks on existing elements): domain cards 5.2%, Explore Programs 4.6%, banner CTA 4.4%, learner-nav 20.9% — all from [C8](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb). These may fall **only if the primary rises**; any drop alongside a flat primary means search just moved clicks around, and we don't ship. India (15.5% / 4.36%) must stay flat — it's untouched by the experiment, so movement there means contamination. Bounce and LCP round out the guardrail set.

Why \+1.5pp: on \~14K bot-excluded US visitors a month that's \~209 extra people reaching programs monthly, at high-ticket economics — and it's comfortably above what an 8-week test can detect, so we'll know either way.

## 8\. Experiment

US traffic only, 50/50, nothing removed from either arm. India runs untouched as a natural control. **8 weeks** — US volume is a third of India's, and the math says so: with \~7K bot-excluded users per arm per month, the smallest lift we can reliably detect is 1.31pp in 4 weeks, **0.93pp in 8**, 0.76pp in 12\. Application rate is genuinely underpowered (8-week floor ≈ 0.36pp on a 1.16% base) — we read it directionally and only block on a significant decline.

Ramp: 5% for three days to QA instrumentation, then 50/50. Pre-registered cuts: desktop vs iOS vs Android · one-shot vs repeat visitors · typeahead path vs results path · **utm-tagged organic vs untagged** — the lift should show up in the untagged 83%; if it concentrates in the already-excellent organic cohort, we've helped the wrong people.

Ship rule: primary up ≥0.9pp (p\<0.05), no guardrail breach, India flat → 100% US, then an India go/no-go review. Flat primary with low open rate (\<4%) → placement problem, iterate the entry. Flat primary with good open rate but poor CTR (\<20%) → relevance problem, fix ranking and synonyms before retesting.

## 9\. Risks and open questions

The **riskiest assumption**: US homepage visitors — who arrive via brand searches, not keyword intent (90 days of GSC shows essentially zero program queries landing on the homepage) — will actually type into an on-page search. The chat widget's 14.8% click rate says the appetite for directed input exists; it doesn't prove typing does. **Cheapest test: a one-week fake-door search field to 50% of US traffic, \~2 dev-days.** If under 2% open it and under 1% type, we stop and put this energy into the chat surface instead. This runs before any build.

Also open: the in-place vs redirect decision for results (§5, design review) · whether US results should show USD fees (pricing input, P1) · whether GL\_AI\_Chat's click event auto-fires (its India number looks too high — check Lexicon before using chat data in decisions) · index quality for the top 30 expected US queries (Phase 0 spot-check).

## 10\. Next steps

1. **This sprint:** fake-door test (PM \+ 1 FE dev) · bot-exclusion cohort \+ LCP/bounce baselines \+ index spot-check \+ synonym mining (PM \+ analytics).  
2. **Next week:** design review — settle in-place vs redirect with the C2 and journey-board evidence on the table.  
3. **This week:** rebuild the two dead board reports on `Type`; add C1–C14 to the [baselines board](https://mixpanel.com/project/1114146/app/boards#id=11355764).  
4. **Then:** build behind a flag → 5% QA ramp → 8-week A/B.

---

### Appendix: report index

| ID | Report | Link |
| :---- | :---- | :---- |
| C1 | HP → Program Page by country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#WmNbsbDaML2D) |
| C2 | HP → Domain Page by country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#4gCeDvs1pYVq) |
| C3 | HP → University Page by country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#wiwmUUkvm7jM) |
| C4 | HP → Application by country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#3RNLTK2sdhkK) |
| C5 | US: HP → Program Page by OS | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#TxJfCtmvBB3j) |
| C6 | Global: HP → Program Page by OS | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#xR3bAvoBUTtn) |
| C7 | HP visit frequency per user × country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#N7Rax7eTGY3W) |
| C8 | Homepage Button Clicks by Type × country | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#SQJ84432pCKb) |
| C9 | US: HP click destinations by Url | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#62Q9WEvGMG5s) |
| C10 | Partner microsites fire program\_page (verification) | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#EDz7HxhhHBx2) |
| C11a/b | Organic set: HP → Program Page (US / India) | [US](https://mixpanel.com/project/1114146/view/108375/app/insights#C9oLD85zaVBz) · [India](https://mixpanel.com/project/1114146/view/108375/app/insights#1ZNJCG2Ca7iV) |
| C12a/b | Organic set: HP → Application (US / India) | [US](https://mixpanel.com/project/1114146/view/108375/app/insights#q8KFYAjEPFSV) · [India](https://mixpanel.com/project/1114146/view/108375/app/insights#R38sE87JzxCg) |
| C13 | chatgpt.com only: HP → Program Page | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#sM4Pt8KzRPB6) |
| A3 | HP → Program Page by user\_type | [open](https://mixpanel.com/project/1114146/view/108375/app/insights#yhZBarSZ7Gvx) |
| — | Consolidated baselines board | [open](https://mixpanel.com/project/1114146/app/boards#id=11355764) |
| — | GL User Journeys board (organic convention) | [open](https://mixpanel.com/project/1114146/view/108375/app/boards#id=11273716) |

