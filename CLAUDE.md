# CLAUDE.md — JH Property Partners
# Read this file at the start of every session.

## ⛔ TOP 12 — NEVER VIOLATE (read first; detail is in the sections below)
*Structure and the platform rules are ported from the BizRevGrowth repo
2026-08-01. **Only the PROCESS layer crossed over. None of BRG's brand or
content canon is here, and none of it applies.** These are the rules that have
actually caused harm on a GoHighLevel site.*

1. **VERIFY ON PRODUCTION, IN RAW HTML.** Never the builder canvas, never the
   rendered DOM, never GHL's own status report. Cloudflare caches ~60s and
   query strings do NOT bust it. `python3 scripts/audit_site.py` +
   `python3 scripts/sweep_dashes.py`.
2. **⛔ NEVER USE GHL'S "ASK AI."** It emitted a retired brand and the wrong
   legal entity type into a legal page, then reported inserting a block that did
   not exist. A property of the platform, not of a brand. Close the panel.
3. **"UNKNOWN" IN THIS FILE MEANS UNKNOWN.** Most of this document is
   deliberately blank. **Do not fill a section from inference, from the other
   projects, or from what "usually" works for cash-buyer sites.** Fill it only
   from what John actually says. A confident guess written into canon is worse
   than a blank.
3a. **⛔ THE LIVE SITE IS NOT A SOURCE OF TRUTH.** (John, 2026-08-02: *"live is
   no good and is never full source of truth."*) Production tells you what IS
   DEPLOYED. It never tells you what is CORRECT, and it is never authority for
   canon. Verified on 2026-08-02: the live site carried **another company's
   name** (`Fast Property Solution`) in four pages' form payloads and in a live
   `Organization` schema on `/testimonials`. Anything read off production is
   **evidence to bring to John**, not a fact to write down.
4. **NEITHER BIZREVGROWTH NOR TRIWISE CANON GOVERNS THIS PROJECT.** Different
   business, audience and offer. Process discipline ports; content canon never
   does. See the SEPARATE section below for the explicit do-not-import list.
5. **RECORD WHO DECIDED A RULE, AND WHEN.** On BRG a banned-word list grew from
   inference and was enforced as canon for days until John saw it and cut it to
   two phrases. If a rule is inferred, mark it INFERRED and get it ruled on.
6. **DESKTOP AND MOBILE ARE OFTEN SEPARATE COPIES with DIFFERENT WORDS** (not
   just layout), but **not always**. Check both before AND after every copy
   edit; assume neither.
7. **THINGS HIDE IN MERGE TAGS AND SPLIT TAGS.** A page can render a brand name
   that appears nowhere in the builder, because `{{location.name}}` resolves at
   publish. Names also hide split across tags (`Sniper<b>Path</b>`). **Search
   the RENDERED output for the symptom, then trace back to what produced it.**
8. **RAW GREPS GIVE FALSE NEGATIVES.** HTML stores dashes as `&#8212;` and
   quotes as entities, so a raw search can report "already fixed" when it is
   not. Entity-aware checks win. When a check says "already done", ask what
   encoding the haystack is in.
9. **SAVE AND PUBLISH ARE DIFFERENT BUTTONS**, and **global sections do NOT
   auto-attach** to a new page. A page can serve HTTP 200 from an old published
   version while your edits sit invisible.
10. **METADATA IS PART OF A COPY CHANGE, NOT A FOLLOW-UP.** Change a headline
    and its `<title>`, `meta description`, `og:*` and JSON-LD change in the same
    pass, or the search snippet keeps advertising a page that no longer exists.
11. **FOR ANY NEW SECTION, PREFER ONE CUSTOM-HTML BLOCK** over many native
    elements: no desktop/mobile twin, one element instead of dozens, and it
    cannot leave a half-built section on a live page. **Keep it pure ASCII** —
    `pbcopy` mangles UTF-8 into GHL's CodeMirror.
12. **GREP BEFORE YOU FIX; VERIFY THE RENDERED RESULT AFTER YOU PUBLISH.**
    For anything visual, check computed geometry, not the source: markup can be
    perfectly valid and still render wrong (an image with `width`/`height`
    attributes but no CSS `height:auto` renders stretched).

> **⚠️ THIS FILE IS A SKELETON, SEEDED 2026-08-01.** Most of it is marked
> **UNKNOWN**. That is deliberate. Nothing here was inferred, assumed, or
> carried over from another project. Fill each section in only from what John
> actually says. **Production is not a substitute** (see rule 3a). **Do not
> guess, and do not let a blank section become an invented one.**

## WHAT THIS IS
JH Property Partners buys houses for cash. The live site says
*"Sell Your House Fast for Cash"* — **that is production talking, not John.**
It is not approved positioning (rule 3a); treat it as a symptom to ask about.

- Domain: **jhpropertypartners.com** — LIVE, and it is a **GoHighLevel site**
  (LeadConnector / filesafe / msgsndr all present in the HTML). Not custom code.
- Six real pages: `/`, `/services`, `/testimonials`, `/contact`,
  `/privacy-policy`, `/terms-and-conditions`. Plus `/home-750690`, which is the
  homepage's internal path and currently serves duplicate content.
- Owner: John Hawkins (same person as the BizRevGrowth and Triwise projects).

## WHO — CONFIRMED (John, 2026-08-02)
- **It is a two-person partnership.** **John Hawkins** is the business side.
  **Jules Holihen** is **a licensed real estate agent**.
- **"JH" is deliberately both their initials** — John Hawkins and Jules
  Holihen. It reads as either. Do not "fix" it to one person.
- **The model is wholesaling** — **houses AND land.** ToS section 2 already
  discloses it: "purchasing properties directly and/or assigning purchase
  contracts to third-party buyers."
- **The site came from `aidreamteam.io`**, a vendor selling AI voice agents for
  wholesaling. **This explains every contamination in this file**: the
  `Fast Property Solution` strings, the foreign GHL bucket
  `60HdM478UtbrWHBfXZln` (almost certainly the vendor's or another customer's),
  the placeholder schema, and the `FPS new 1 Google.mp4` asset.
- ⚠️ **INFERRED, not confirmed:** that other aidreamteam customers run
  near-identical sites, which would make the template copy duplicate content
  across a whole vendor cohort. Worth checking before investing in that copy.

**STILL UNKNOWN and needed:** the geography / `areaServed` (**houses and land
may have different footprints** — land buyers often operate well beyond a
metro); whether **outbound** calling or texting is in play and to whom; whether
Jules is an owner of Triwise Solutions, Inc. or a partner outside the entity;
and what happens to a property after contract.

## ⛔ SEPARATE FROM BIZREVGROWTH AND TRIWISE
Different business, different audience, different offer.

**Neither BizRevGrowth canon nor Triwise canon governs this project.** Do not
import: BRG's pricing tiers, its "never the actor" rule, its banned-word list,
its no-testimonials rule, its brand palette, the $50K guarantee, or anything
from `~/projects/triwise-fm`. Do not run `/canon` here.

Three things, and only these three, genuinely cross over:
1. **Process** — `docs/GHL_Site_Launch_Playbook.md` and the scripts in `scripts/`.
2. **The legal entity.** JHPP and BizRevGrowth are **sibling DBAs of the same
   Triwise Solutions, Inc.** (John, 2026-08-02.) The Inc., its address and its
   Florida governing law are genuinely shared facts, not imported canon.
3. **Compliance artifacts that already cleared a carrier**, e.g. the A2P
   messaging-terms wording. Reused deliberately, with every brand string swapped.

⚠️ Note one concrete difference already visible: this site HAS a
`/testimonials` page. BizRevGrowth banned testimonials because it had zero
clients. **That rule does not apply here** — but see the BASELINE section: as of
2026-08-02 that page's schema credits its reviews to **a different company**.
Nothing on it is safe to rely on until John confirms the reviews are real and
substantiable. The FTC's 2024 rule on consumer reviews applies to this industry.

## AUDIENCE — UNKNOWN
The seller is presumably a homeowner who wants speed or certainty over price
(probate, inherited, distressed, tired landlord, relocation). **This is an
inference from the category, not something John has said. Confirm before
writing a word of copy against it.**

## OFFER / PRICING — UNKNOWN
Not stated anywhere yet. Do not invent numbers, timelines ("close in 7 days"),
fee structures, or guarantees.

## ⛔ MISSOURI SB 973 — EFFECTIVE 2026-08-28
Full research: `docs/Wholesaling_Law_KS_MO_2026-08-02.md`. Signed by the
Governor. From **2026-08-28**, a wholesaler must give the owner a **separate
written disclosure 14 CALENDAR DAYS BEFORE contracting** on **1-4 unit
residential**. Enforced under the Merchandising Practices Act: private suits,
**AG enforcement**, and an automatic **seller cancellation right**.

- **Duplexes and quadplexes are IN SCOPE. 5+ unit multifamily is NOT.**
- **Kansas has no equivalent rule.** The state line splits the KC metro.
- ⛔ **UNRESOLVED: whether a licensed licensee is exempt.** Jules is licensed in
  MO. No source answered this. **Ask the attorney; do not assume.**
- **A 14-day waiting period contradicts "sell your house fast"** on the MO side.
  That is a positioning problem, not only a legal one.

## LEGAL IDENTITY — CONFIRMED (John, 2026-08-02)
All of this is stated by John and is safe to use in legal copy and A2P filings.

- **Legal entity: `Triwise Solutions, Inc. (DBA JH Property Partners)`.** Same
  Inc. as BizRevGrowth, which is a sibling DBA. **The entity is an Inc., not an
  LLC** — GHL's Ask AI got exactly this wrong on the other project.
- **Address: 7901 4th St N Ste 11981, St. Petersburg, FL 33702**
- **Phone: (816) 477-4111** · **Email: info@jhpropertypartners.com**
- **Governing law: Florida** (Triwise is a Florida corporation; the operation is
  based in **Kansas City**, and both partners intend to relocate to Florida.)
- **Jules Holihen is licensed in KANSAS and MISSOURI.**
- **SMS message frequency is "varies."** John killed the old "up to 10 per
  month / up to 4 promotional" commitment on 2026-08-02. **Do not reintroduce a
  numeric frequency** — it is a commitment that can be breached.

## BRAND — FONTS CONFIRMED, REST UNKNOWN
- **Fonts: Lora for headlines, Inter for body.** (John, 2026-08-02.)
- Colours: **still UNKNOWN.** `#055346` (deep green) and `#f3c395` (tan) are the
  most-used non-neutral hexes measured on production, and `#055346` is what the
  legal blocks in `build/` use. **Measured, NOT ruled on** — see rule 3a. Get
  John to confirm before treating either as canon.
- Logo files: not audited.

## VOICE / BANNED LANGUAGE — UNKNOWN
No list agreed yet. Two rules John has applied to his other projects that are
worth ASKING about rather than assuming:
- no em dashes in client-facing copy
- outcome-focused copy: say what the person GETS, not what the process is

⚠️ **This industry has real compliance sensitivity.** Cash-offer marketing
attracts scrutiny around pressure tactics, unsubstantiated "we buy any house"
claims, and how offers are characterised. Do not write claims about price,
speed, or fees that John has not confirmed he can stand behind.

## INVENT NOTHING
Same discipline as the other projects, for the same reason. No fabricated
testimonials, no invented close times, no made-up statistics, no compliance
claims. If a number or claim is not verifiable, it does not go on the site.

## ⛔ NEVER USE GHL'S "ASK AI"
Carried over as a hard rule because it is a property of the platform, not of a
brand. On the previous project it emitted a retired brand name and the **wrong
legal entity type** into a legal page, and it **claimed to have inserted a
content block that did not exist**. Fine as a layout nudge; never near copy,
legal text, or a factual claim. Verify anything it says against the layer tree
and raw production HTML.

## ⛔ ANOTHER COMPANY'S NAME IS ON THIS SITE (found 2026-08-02, NOT yet fixed)
`Fast Property Solution` is live on four pages. Two severities:

- **Renders / indexable — `/testimonials`:** a body-level custom-code block
  injects a **second `<title>`** ("Customer Reviews | Fast Property Solution |
  5-Star Rated") **and a live `Organization` JSON-LD** named
  `Fast Property Solution` carrying `aggregateRating` **4.9 / 50 reviews**.
- **Payload only — `/`, `/services`, `/contact`, `/testimonials`:** the consent
  field's `preview` value names the same company. Ships in source; does not render.

**Why this is on the critical path for A2P:** carrier/TCR vetting checks that the
site matches the brand being registered. A page whose title and structured data
name a different company is a brand-mismatch signal, and rejections do not
explain themselves. **Flagged to John, deliberately not acted on** — deleting
live schema and a review claim is his decision, not a cleanup.

### The site is a clone of that business, and still carries its plumbing
- **JHPP's own GHL location is `sWoi8kvmPSy8PQZMcWJM`.** All real site media
  lives there.
- **The homepage `Organization` logo points at `60HdM478UtbrWHBfXZln`** — a
  DIFFERENT GHL sub-account. One file, `f2dcd81a...png` (476x316). It is
  rendered on the homepage with `alt=""` and `opacity:0`, i.e. invisible, while
  being declared as the brand's logo in structured data. **That asset is not
  ours and can vanish without notice.**
- A video in JHPP's own bucket is named **`FPS new 1 Google.mp4`**. FPS.
- **Every image JHPP actually owns is an icon**: 90x90, 80x61, 166x31. **There
  is no logo asset large enough for schema or `og:image`.** John must upload
  one (uploads are always his step, Operator_Observations 1f).

### The homepage schema was unfinished template boilerplate
Literal `"Business Name"`, `"YOUR COMPANY NAME"` and `"YOUR LOCATION"` were live
in structured data. Rewritten in `build/homepage_schema.json`. **`RealEstateAgent`
was dropped on purpose: it contradicts ToS section 2**, which disclaims acting as
an agent, broker or fiduciary. Do not put it back.

## BASELINE (measured 2026-08-01, before any changes)
Full detail: `docs/Baseline_Audit_2026-08-01.md`. Headlines:

**Better than expected:** every page already has a title, a meta description,
and schema. That is further along than BizRevGrowth was at the same point.

**Missing or broken:**
- **No canonical on any page**, and `/home-750690` serves the homepage's
  content under a second URL with the same title. That is live duplicate
  content.
- **No `og:image` anywhere** — every shared link renders with no picture.
- **`www.jhpropertypartners.com` returns 403.** An entire hostname is dead.
- **`robots.txt`, `sitemap.xml`, `llms.txt` all return 200 with ZERO bytes.**
- No `robots` meta anywhere; no custom 404 verified yet.

## KEY FILES
- **`build/terms_and_conditions_block.html`** — the finished `/terms-and-conditions`
  page as ONE custom-HTML block. 13 sections, §10 is the A2P messaging spine.
- **`build/privacy_policy_block.html`** — the finished `/privacy-policy` page,
  same treatment. 12 sections, §4 is the A2P spine and carries the verbatim
  carrier sentence. **Children's privacy is 18, not 13** — 18 matches the ToS
  age requirement; the sibling DBA's 13 was deliberately NOT imported.
  Both blocks: pure ASCII, Lora/Inter, `#055346`. They cross-link to each other.
  **Built 2026-08-02, neither pasted nor published yet.**
- **`docs/GHL_Site_Launch_Playbook.md` — the process. Read it before touching
  the site.** Carries the full GHL landmine list.
- `docs/Baseline_Audit_2026-08-01.md` — what was true before we started
- `docs/TODO.md` — the live checklist, read first
- `docs/Session_Log.md` — rolling session log, newest first
- `scripts/audit_site.py` — SEO state per page; CHECKS/SWEEPS are empty until
  the brand kit and banned-word list are decided
- `scripts/sweep_dashes.py` — em/en dash sweep across all pages
- `scripts/greenify_logo.py`, `scripts/crop_logos.py` — logo tooling, reusable

## WORKING RULES (carried over, platform-level)
- **Verify on PRODUCTION by fetching RAW HTML, never the rendered DOM.**
  Cloudflare caches ~60s and query strings do not bust it.
- **Every element appears TWICE** in GHL raw HTML (rendered + payload).
  A count of 2 means ONE thing to fix.
- **Save and Publish are different buttons.**
- **Desktop and mobile are separate copies** of most text in GHL templates.
- **Global sections do NOT auto-attach** to a newly created page.
