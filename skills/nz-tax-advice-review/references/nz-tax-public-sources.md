---
registry:
  name: nz-tax-public-sources
  version: 1.0.1
  reviewed_at: 2026-12-29
  owner: Airclerk
  next_review_due: 2027-01-29
  scope: public New Zealand tax sources
---

# New Zealand tax public-source registry

Load this after `research-core.md`. It supplies the tax-specific source
hierarchy (the tier structure below) that `research-core.md`'s generic
search/open/read protocol runs against. Source classes are defined in
`source-classification.md` — this file only assigns them.

**Access note — legislation.govt.nz and paired NZ Legislation MCP.** Automated
web fetch requests to `legislation.govt.nz` can fail or truncate — in
particular, single-section URLs for large Acts (such as the Income Tax Act
2007) redirect to the full Act HTML with a client-side `#DLM...` anchor.
Establish what this run can actually retrieve, in order:

1. **Paired NZ Accounting Legislation MCP (`https://nz-acc.airclerk.ai/mcp`) —
   preferred first route for indexed current law:** When the MCP tools
   (`list_indexed_acts`, `get_nz_legislation_section`, `get_nz_definition`,
   `search_nz_legislation`) are available, use them first for the 10 indexed
   core NZ Acts (`ITA2007`, `TAA1994`, `GSTA1985`, `CA1993`, `TA2019`,
   `FRA2013`, `CHA2005`, `ISA2022`, `KSA2006`, `AMLCFT2009`). Strip client-identifying facts before querying (per
   `confidentiality-and-injection.md`), and check the returned PCO
   `date_as_at` and any `stale_warning`. **v1 scope limit:** the
   MCP indexes the **current consolidation only** — for historical
   point-in-time versions, unindexed Acts, regulations/secondary legislation,
   or Bills, proceed to steps 2–4.
2. Attempt to fetch the official `legislation.govt.nz` page directly (required
   for historical versions, unindexed Acts, regulations, or when the MCP is
   unavailable).
3. If direct retrieval fails or truncates before reaching the provision,
   confirm the statutory wording through a fetchable official source that
   quotes or reproduces the provision: an Inland Revenue ruling,
   interpretation statement or QWBA on `taxtechnical.ird.govt.nz`, or Bill
   commentary on `taxpolicy.ird.govt.nz`. Where the exact statutory wording
   is material and unavailable, ask the user to paste the section text.
4. If nothing confirms it, mark `SOURCE_UNAVAILABLE` and leave the claim
   unsupported. Never reproduce a provision from memory.

Cite `legislation.govt.nz` as the authority of record and disclose the route
that supplied the text in the same breath: "s DB 5 retrieved via NZ
Legislation MCP (PCO XML as at [date])", "s DB 5 retrieved directly", or
"text confirmed via [source]; legislation.govt.nz not retrievable this run".

## Tier T1 — primary and operative law

### New Zealand Legislation

```yaml
source_name: New Zealand Legislation
domain: legislation.govt.nz
source_class: P1_PRIMARY_LAW  # enacted Acts and secondary legislation; C1_CONSULTATION_ONLY for Bills before enactment
use_for:
  - Acts, regulations and their current and historical versions
  - Bills before enactment (status only — never cite as current law)
  - commencement, savings and transitional provisions
must_check:
  - status (in force / not yet in force / repealed)
  - version or "as at" date shown on the page
  - Versions tab for any historical matter
  - commencement, savings and transitional provisions where material
limitations:
  - refuses many automated requests; reachability varies by environment, see
    access note above
  - some older converted text may require checking the official scan
  - historical-version coverage on the site has its own stated limits for
    very old material
last_verified: 2026-12-29
```

### Official judgments and decisions

```yaml
source_name: Courts of New Zealand — judgments
domain: courtsofnz.govt.nz/judgments
source_class: P1_PRIMARY_LAW
use_for:
  - locating and reading senior-court judgments directly from the court
  - confirming a judgment's court, date and neutral citation
must_check:
  - court and date
  - neutral citation
  - whether the decision has been appealed (this page alone will not show
    later appellate history — cross-check using `nz-tax-authority-check`)
limitations:
  - public judgment coverage is incomplete, especially below senior courts,
    and where suppression or publication restrictions apply
  - record the search limitation whenever a decision could not be found
last_verified: 2026-12-29
```

```yaml
source_name: Ministry of Justice — court and tribunal decisions
domain: justice.govt.nz/courts/decisions
source_class: P1_PRIMARY_LAW
use_for:
  - decisions from courts and tribunals not fully mirrored on
    courtsofnz.govt.nz (e.g. some specialist and lower-court material)
must_check:
  - court/tribunal, date, and whether the decision is the final version
limitations:
  - the site itself warns that coverage is not exhaustive, particularly
    outside senior courts
last_verified: 2026-12-29
```

### Secondary legislation, Orders in Council and Gazette notices

```yaml
source_name: New Zealand Gazette
domain: gazette.govt.nz
source_class: P2_OFFICIAL_OPERATIVE
use_for:
  - commencement Orders in Council, rate-setting instruments made by
    regulation, and other legally operative notices
must_check:
  - notice date and the instrument it gives effect to
  - whether the notice itself is the operative act or merely announces one
limitations:
  - search coverage of older notices can be uneven; treat a "not found"
    result as a search limitation, not confirmation nothing was gazetted
last_verified: 2026-12-29
```

Secondary legislation and regulations made under an Act are P1_PRIMARY_LAW
(they are "regulation" under the eight classes in source-classification.md)
and are found on legislation.govt.nz above, not as a separate registry
entry.

### Applicable public and product rulings

```yaml
source_name: Public and product rulings (Tax Technical)
domain: taxtechnical.ird.govt.nz
source_class: P2_OFFICIAL_OPERATIVE
use_for:
  - checking whether a specific arrangement, on its stated facts and law,
    falls inside a ruling Inland Revenue has already committed to
must_check:
  - the ruling's specified arrangement, facts, law and application period
  - whether the taxpayer's facts match that arrangement materially — a
    ruling binds Inland Revenue only for the arrangement, law and period it
    states, and only where the taxpayer's facts fit it; similarity to the
    ruled arrangement is not enough where a material difference exists
  - current/replaced/withdrawn status
limitations:
  - a ruling never binds the taxpayer — the taxpayer may choose to apply it
  - product rulings bind only for the specific product/arrangement ruled on
last_verified: 2026-12-29
```

## Tier T2 — IRD technical interpretation

All ten publication families below live on taxtechnical.ird.govt.nz. Their
default treatment (binding / non-binding / information-only) and the
8-point per-publication checklist are in `ird-publication-status.md` — load
that file whenever a specific IRD publication is being relied on. This
section only maps each family to a source class and registry entry.

```yaml
source_name: Interpretation statements
domain: taxtechnical.ird.govt.nz
source_class: P3_OFFICIAL_INTERPRETIVE
use_for: Inland Revenue's considered interpretation of a provision or issue
must_check: [issue date, application period, current/replaced/withdrawn status, legislation version considered]
last_verified: 2026-12-29
```

```yaml
source_name: Interpretation guidelines
domain: taxtechnical.ird.govt.nz
source_class: P3_OFFICIAL_INTERPRETIVE
use_for: Inland Revenue's interpretive approach to a class of arrangement
must_check: [issue date, application period, current/replaced/withdrawn status]
last_verified: 2026-12-29
```

```yaml
source_name: Questions We've Been Asked (QWBA)
domain: taxtechnical.ird.govt.nz
source_class: P3_OFFICIAL_INTERPRETIVE
use_for: Inland Revenue's answer to a stated question on stated facts
must_check: [stated question and facts match the user's facts, issue date, current/replaced/withdrawn status]
last_verified: 2026-12-29
```

```yaml
source_name: Determinations and other source-specific instruments
domain: taxtechnical.ird.govt.nz
source_class: P2_OFFICIAL_OPERATIVE
use_for: >
  legislative-style instruments — depreciation rate determinations,
  FDR/kilometre-rate and FBT prescribed-interest-rate determinations and
  similar — made under their specific empowering provisions. Check the
  provision and legal effect individually: some determinations bind the
  Commissioner and/or the taxpayer, others are operational only; do not
  assume every item in this family carries the same weight.
must_check: [instrument type, issue date, application period, whether superseded by a later determination]
last_verified: 2026-12-29
```

```yaml
source_name: Operational statements and operational positions
domain: taxtechnical.ird.govt.nz
source_class: P4_OFFICIAL_ADMINISTRATIVE
use_for: Inland Revenue's practical/operational approach to administering a rule
must_check: [scope of the stated operational approach, issue date, current status]
last_verified: 2026-12-29
```

```yaml
source_name: Standard practice statements
domain: taxtechnical.ird.govt.nz
source_class: P4_OFFICIAL_ADMINISTRATIVE
use_for: how the Commissioner exercises a discretion or administrative practice — never a substitute for the statute
must_check: [which discretion/practice it covers, issue date, current status]
last_verified: 2026-12-29
```

```yaml
source_name: Revenue alerts
domain: taxtechnical.ird.govt.nz
source_class: P5_OFFICIAL_EXPLANATORY
use_for: flagging an emerging issue and Inland Revenue's current (not final) view
must_check: [issue date; treat explicitly as current view, not settled position]
last_verified: 2026-12-29
```

```yaml
source_name: Technical decision summaries
domain: taxtechnical.ird.govt.nz
source_class: P5_OFFICIAL_EXPLANATORY
use_for: anonymised reasoning from adjudication and private-ruling decisions; information only, not the Commissioner's official position
must_check: [this is not an official Inland Revenue position and is not binding — say so if relied on for context]
last_verified: 2026-12-29
```

```yaml
source_name: Case summaries
domain: taxtechnical.ird.govt.nz
source_class: P5_OFFICIAL_EXPLANATORY
use_for: a short official summary flagging a case worth reading — never a substitute for the judgment
must_check: [open and read the underlying judgment via T1 above, check appeal status, check whether later legislation displaced the point]
last_verified: 2026-12-29
```

```yaml
source_name: Tax Information Bulletin (TIB) contents
domain: taxtechnical.ird.govt.nz
container_only: true  # not a source class — classify and cite each included item by its own type above
use_for: monthly compilation; the one Tax Technical source with a reliable publication rhythm
must_check: [volume/number for tracking, then classify every item inside individually — do not treat "it's in the TIB" as itself a source class]
last_verified: 2026-12-29
```

Reference for publication mechanics and how the site itself describes its
publication types:

```yaml
source_name: Tax Technical — about our publications
domain: taxtechnical.ird.govt.nz/about/about-our-publications
source_class: P4_OFFICIAL_ADMINISTRATIVE
use_for: the site's own explanation of what each publication type is and how it is meant to be used
last_verified: 2026-12-29
```

## Tier T3 — policy and legislative history

```yaml
source_name: Tax Policy website
domain: taxpolicy.ird.govt.nz
source_class: P5_OFFICIAL_EXPLANATORY  # C1_CONSULTATION_ONLY for issues papers and exposure drafts specifically
use_for:
  - Bills, explanatory notes and amendment papers
  - regulatory impact statements and disclosure statements
  - officials' issues papers and consultation documents
must_check:
  - whether the item is enacted, at select committee, or still a proposal —
    never state a Bill, issues paper or consultation as current law
  - issue/publication date
limitations:
  - this is the policy/history tier, not IRD's technical interpretation
    (that is T2) — do not treat a Tax Policy commentary as a substitute for
    checking the enacted text
last_verified: 2026-12-29
```

```yaml
source_name: New Zealand Parliament — Bills and legislative history
domain: parliament.nz
source_class: C1_CONSULTATION_ONLY  # for Bills not yet enacted; P5_OFFICIAL_EXPLANATORY for explanatory notes/select committee reports on enacted law
use_for: [Bill stage/status, explanatory notes, select committee reports, amendment papers, Hansard where genuinely relevant to interpretation]
must_check: [current stage, whether since enacted (cross-check legislation.govt.nz)]
last_verified: 2026-12-29
```

Select committee reports, regulatory impact statements and disclosure
statements are found via the Tax Policy website and parliament.nz entries
above; Hansard is reached via parliament.nz and should be used sparingly —
only where parliamentary material is genuinely relevant to interpretation.

## Tier T4 — practical administration

```yaml
source_name: Inland Revenue — general guidance
domain: ird.govt.nz
source_class: P4_OFFICIAL_ADMINISTRATIVE
use_for:
  - filing processes, due dates, forms, account operation
  - procedural explanations and public-facing administrative guidance
must_check:
  - whether the page is describing administration/process (usable) or
    stating a technical legal interpretation (do not rely on ird.govt.nz
    alone for a disputed technical point — check T1/T2 instead)
limitations:
  - must not silently replace T1/T2 technical authority where the legal
    interpretation is disputed
last_verified: 2026-12-29
```

## Tier T5 — discovery only

```yaml
source_name: NZLII
domain: nzlii.org
source_class: D1_DISCOVERY_ONLY
use_for: locating historical or hard-to-find judgments as a discovery lead
must_check: [treat as a lead only — verify against an official source (T1) before relying on the text]
limitations:
  - automated fetch requests may be blocked by a bot challenge — verify
    manually in a browser if needed; do not assume the site is down
last_verified: 2026-12-29
```

```yaml
source_name: Law-firm and accounting-firm articles, conference material, other public commentary
domain: various
source_class: D1_DISCOVERY_ONLY
use_for: identifying an issue, a case or an IRD publication worth checking directly
must_check: [never the sole support for a material tax proposition — trace every claim it makes to an official T1–T4 source]
last_verified: 2026-08-08
```

## Changelog

- 1.0.1 (2026-12-29): added paired NZ Legislation MCP access note; re-verified
  site availability/identity of listed NZ portals (gazette.govt.nz and
  nzlii.org verified manually in browser; automated fetch remains
  bot-challenged).
- 1.0.0 (2026-08-08): initial registry — tiers T1–T5 and source classes per
  `source-classification.md`.
