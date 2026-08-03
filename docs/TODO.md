# JH Property Partners TODO
Live next-session checklist. Checkboxes, not prose. Context lives in
`CLAUDE.md`; history in `docs/Session_Log.md`; process in
`docs/GHL_Site_Launch_Playbook.md`.

> ✅ **JHPP is the active project** (John, 2026-08-02, deliberately switching
> off BizRevGrowth). **A2P registration is the goal driving this pass.**

---

## 🔥 A2P — THE ACTIVE TRACK

- [x] **SMS terms written**, matching the sibling DBA's page that already passed
      vetting. `build/terms_and_conditions_block.html`, §10.
- [x] **Merged, not swapped** (John: "good to merge and not replace"), so the
      brokerage, no-guaranteed-offer, liability and governing-law clauses survive.
- [x] **Frequency reconciled to "varies"** (John), killing the old numeric
      commitment.
- [x] **Address added** to both contact blocks; the live pages had none.
- [x] **Privacy policy merged too** — `build/privacy_policy_block.html`, §4 is
      the A2P spine. Adds a data-retention section the live page lacked, and
      cross-links to the messaging terms.
- [ ] **Paste BOTH blocks into GHL and PUBLISH.** Separate buttons. John's step
      or a driven-browser step; verify on production in raw HTML afterwards.
- [ ] **⛔ BLOCKER: strip `Fast Property Solution` from the site.** See CLAUDE.md.
      The `/testimonials` second `<title>` + `Organization` schema is the urgent
      one. **Needs John's decision on the 4.9/50 review claim.**
- [x] **Homepage schema rewritten** - `build/homepage_schema.json`. Killed the
      live `"Business Name"` / `"YOUR COMPANY NAME"` / `"YOUR LOCATION"`
      placeholders, the foreign-bucket logo, both Anonymous `Review` nodes, and
      the `RealEstateAgent` type that contradicted ToS section 2.
- [ ] **⛔ areaServed is UNKNOWN and blocks the schema being complete.** Phone is
      **(816) = Kansas City**; the entity address is **St. Petersburg, FL**.
      Which is the market? Do NOT guess - it is the biggest local-SEO field.
- [ ] **No logo asset exists at usable size.** Owned images are 90x90 / 80x61 /
      166x31. Need one from John for schema `logo` AND the missing `og:image`.
- [ ] **Confirm or kill the Service claims** currently live: "No Commissions or
      Hidden Fees", "Close on Your Timeline". Stripped from the new schema
      pending John.
- [ ] **Reword the first consent checkbox** on `/contact` from "By submitting
      your information, you agree..." to "By checking this box, I consent..."
      to match the second one.
- [ ] Confirm privacy policy is reachable from the form (it carries the required
      mobile-opt-in sentence already — verified 2026-08-02).

## 🟡 PHASE 0 — QUESTIONS FOR JOHN (blocks almost everything else)

Nothing meaningful can be written until these are answered. **Do not infer
them.**

- [ ] **What is the offer, in your words?** Cash offer on what kind of property,
      in what condition, in what geography?
- [ ] **Who is the seller you want?** Probate, inherited, tired landlord,
      pre-foreclosure, relocation, something else? **And land sellers - the
      model covers land too, which is usually a different audience entirely.**
- [ ] **⛔ Does the A2P campaign cover OUTBOUND?** The terms built 2026-08-02
      cover inbound, form-based consent only. If AI voice agents or texts go to
      homeowners who never opted in, that is a different regime and a different
      campaign use case. **Registering the wrong use case gets numbers blocked.**
- [ ] **Jules is a licensed agent - is licensee-as-principal disclosure on the
      site?** Most states require a licensee buying for their own account to
      disclose it affirmatively. ToS section 2 disclaims agency, which is
      correct for the company, but is NOT the same as that disclosure.
- [ ] **Confirm wholesaling licensure rules for the actual operating states.**
      Several states now restrict or license wholesaling and the law has moved
      fast. If the market is the KC metro, that is **two states, MO and KS.**
- [ ] **What can we actually claim?** Close times, fees, "as-is", who pays what.
      Anything we put on the site has to be substantiable.
- [ ] **Are the testimonials real and attributable?** ⛔ Now urgent: the page's
      schema credits **4.9 / 50 reviews to `Fast Property Solution`**, a
      different company. Self-serving review markup is a manual-action risk and
      the FTC's 2024 review rule applies here.
- [ ] **Brand colours?** Fonts are settled (Lora / Inter). Colours are not.
- [ ] **Any banned language?** Carry over "no em dashes" and outcome-focused
      copy from the other projects, or start fresh?
- [x] **What legal entity is behind this** — `Triwise Solutions, Inc.
      (DBA JH Property Partners)`, St. Petersburg FL, Florida law. (2026-08-02)
- [x] **Is SMS in play?** Yes. A2P is the active track.

## 🔴 QUICK WINS — verified broken, safe to fix without any of the above

- [ ] **`www.jhpropertypartners.com` returns 403.** A whole hostname is dead.
      GHL Settings > Domains had a one-click redirect fix on the last project.
- [ ] **`/home-750690` duplicates the homepage** (same content, same title, no
      canonical). Add canonicals site-wide pointing each page at itself.
- [ ] **Unknown URLs 301 to the homepage** = soft 404. Should 404/410 or land on
      a real error page. Decide which, then build it.
- [ ] **`robots.txt` is empty** (200, 0 bytes). Needs allow + Sitemap directive.
- [ ] **`sitemap.xml` is empty.** List the 6 real pages. Exclude `/home-750690`
      and any error page. Watch for a generated `/test_path?item=123`
      placeholder: that appeared on the last project and 301'd to the error page.
- [ ] **`llms.txt` is empty.** Write it once the offer is known, not before.
- [ ] **No `og:image` on any page.** Needs one brand image, then the tag on all 6.

## ⬜ PHASE 1 — audit before editing
- [ ] Run `python3 scripts/audit_site.py` and `scripts/sweep_dashes.py`
- [ ] Colour/font sweep: find the shared theme variables FIRST (they drove ~34
      usages on the last project), not element by element
- [ ] Check for desktop/mobile twins
- [ ] Status-check every image URL (homepage came back clean; other pages not
      yet checked)
- [ ] Confirm whether a custom 404 exists

## ⬜ PHASE 2 — copy
- [ ] Only after Phase 0 answers. Outcome-focused: what the SELLER gets, not
      what the process is.
- [ ] Verify every claim about price, speed and fees is substantiable.

## ⬜ LATER
- [ ] Per-page canonical, og:image, robots where needed
- [ ] Review the existing schema rather than replacing it: it is already richer
      than BRG's was (`RealEstateAgent`, `Service`)
- [ ] Decide on `LocalBusiness`/`RealEstateAgent` detail: service area, hours,
      phone, address

---

## ⛔ STANDING RULES
- **Never use GHL's "Ask AI"** for copy, legal text, or status. It fabricated
  both on the last project.
- **Verify on production, raw HTML, never the rendered DOM.**
- **Save and Publish are different buttons.**
- **BizRevGrowth canon does NOT govern this project.** Process carries over;
  content does not.
