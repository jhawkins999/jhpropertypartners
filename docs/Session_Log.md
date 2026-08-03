# JH Property Partners Session Log

Rolling log, newest first. One tight entry per session. Locked decisions live
in `CLAUDE.md`, not here. If a decision only appears in this log, the next
session will miss it.

## Sessions (newest first)

- **2026-08-02 (2nd) — A2P track opened; terms page built; foreign brand found
  on the live site.** John switched off BizRevGrowth deliberately to get A2P
  done here. **Confirmed and now canon:** legal entity is `Triwise Solutions,
  Inc. (DBA JH Property Partners)` — a **sibling DBA of BizRevGrowth**, same
  Inc. — at 7901 4th St N Ste 11981, St. Petersburg FL 33702, Florida law,
  (816) 477-4111, info@jhpropertypartners.com; **fonts are Lora headlines /
  Inter body**; **SMS frequency is "varies"**, killing the old "up to 10 per
  month / up to 4 promotional" numeric commitment. **Built
  `build/terms_and_conditions_block.html`**: one custom-HTML block, pure ASCII,
  13 sections with §10 replaced by the messaging-terms wording that already
  passed vetting on the sibling DBA. **John ruled merge, not swap**, so the
  brokerage/agency disclaimer, no-guaranteed-offer clause, limitation of
  liability and governing law all survive; a physical address was added because
  the live contact block had none. **Not yet pasted or published.**
  ⛔ **Biggest find: `Fast Property Solution`, a different company, is live on
  four pages** — payload-only on `/`, `/services`, `/contact`, but on
  `/testimonials` it is a **second `<title>` plus a live `Organization` schema
  claiming 4.9 / 50 reviews.** Flagged, deliberately not touched: deleting a
  live review claim is John's call. **Canon correction from John: "live is no
  good and is never full source of truth"** — `CLAUDE.md` had said sections
  could be filled from what is verifiable on production; that instruction was
  wrong and is now rule 3a. The contamination is the proof. Good news: the
  `/contact` form's opt-in structure is already right (two checkboxes, separate
  marketing consent, neither required nor pre-checked) and the privacy policy
  already carries the mandated mobile-opt-in sentence. **The privacy policy got
  the same merge treatment** (`build/privacy_policy_block.html`, 12 sections,
  §4 the A2P spine): it gains a data-retention section the live page lacked and
  a cross-link to the messaging terms, and **keeps children's privacy at 18
  rather than importing the sibling DBA's 13**, which would have contradicted
  the ToS age requirement. Both blocks are built and validated, **neither is
  published.**

- **2026-08-01 (1st) — Repo seeded and baseline captured.** Created the project
  and ran the Phase 0 audit from `docs/GHL_Site_Launch_Playbook.md` before
  writing anything. **The site is live and is a GoHighLevel build** (same
  platform as BizRevGrowth, so the whole landmine list applies). Six real pages
  plus `/home-750690`, which duplicates the homepage. **Starting point is
  notably better than BRG's:** every page already has a title, meta description
  and schema, all 16 homepage images resolve, and the homepage schema is
  genuinely rich (`Organization`, `RealEstateAgent`, `Service`, `WebPage`, and
  two `Review` nodes). **Five real problems found:** `www` returns a hard
  **403** so an entire hostname is dead; **no canonical on any page** while
  `/home-750690` serves the homepage's content under a second URL with the same
  title; **every unknown URL 301s to the homepage**, which is the harmful
  variant of a soft 404; `robots.txt`, `sitemap.xml` and `llms.txt` all return
  **200 with zero bytes**; and there is **no `og:image` anywhere**. ⚠️ **Flagged
  for John, not acted on:** the two `Review` nodes in homepage schema are
  self-serving review markup, which Google has not surfaced as a rich result
  since 2019 and which is a manual-action risk if not genuine, with the FTC's
  2024 review rule also in play. **`CLAUDE.md` was deliberately seeded as a
  SKELETON** with most sections marked UNKNOWN: the offer, audience, pricing,
  brand kit and banned-language list are all unstated, and nothing was inferred
  or carried across from BizRevGrowth. Only PROCESS carried over (the playbook
  and four scripts, repointed and smoke-tested). **BRG finishes first** per
  John's stated priority; this repo is staged and waiting.
