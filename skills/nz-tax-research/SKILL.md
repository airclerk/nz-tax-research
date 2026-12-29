---
name: nz-tax-research
description: >
  Research a New Zealand tax question end to end from official public
  sources (NZ Legislation, IRD Tax Technical, Tax Policy, courts, Taxation
  Review Authority). Routes to LOOKUP, QUICK, STANDARD or DEEP depth,
  searches legislation first, classifies IRD material's binding status, runs
  a contrary-authority pass, confirms point-in-time law, and drafts a
  claim-cited answer. Use for "what's the tax treatment of", "is this deductible",
  "as at [date] how was X taxed", or any substantive NZ tax question. Do NOT
  use for end-to-end tax calculations, compliance return preparation, or
  bookkeeping; one named provision, ruling or case
  (`nz-tax-authority-check`); or adversarially reviewing an already-drafted
  tax memo or letter (`nz-tax-advice-review`).
argument-hint: "[question, facts, document or requested output, and relevant date if historical]"
last_verified: 2026-12-29
freshness_window: 6 months
freshness_category: tax
verified_against:
  - https://www.legislation.govt.nz/
  - https://www.taxtechnical.ird.govt.nz/
  - https://www.taxpolicy.ird.govt.nz/
  - https://www.ird.govt.nz/
  - https://www.courtsofnz.govt.nz/judgments
  - https://www.justice.govt.nz/courts/decisions/
metadata:
  airclerk-label: "NZ tax research"
  airclerk-summary: "Helps New Zealand accountants research tax questions from legislation, IRD material and court decisions, with research depth matched to the question and contrary authority checked."
  airclerk-regions: [nz]
  airclerk-version: "1.0.1"
---

> **Jurisdiction gate — New Zealand.** This skill encodes New Zealand rules, regulators and sources only. Before anything else, confirm the client, entity or matter is a New Zealand one. If the work is Australian or any other jurisdiction, stop and say so rather than adapting this skill. If you cannot tell, ask — do not assume from context.
>
> Applied to the wrong jurisdiction this produces a confident, plausible answer that is wrong in ways the output does not show, filed under the firm's licence.

# New Zealand tax research

## Purpose

A CA asks a substantive tax question that is not a lookup of a known
provision and not a calculation another skill already owns: "is this
deductible", "how would IRD treat this arrangement", "draft a research note
on the FIF exposure", "as at the 2022 income year, how was this taxed". This
skill is the single router and end-to-end workflow for that class of
question across the launch scope in `references/tax-issue-map.md` — income
tax, GST, employment taxes/PAYE/ESCT, FBT, provisional tax and UOMI,
depreciation, shareholder-employee issues, property tax, trusts and estates
at a research-assistant level, international tax at a New Zealand-law
research level, charities tax, tax administration/disputes/penalties/
rulings, and anti-avoidance issue identification. Highly specialised
**transfer pricing, tax treaty, financial arrangements, petroleum/mining,
consolidated-group or complex cross-border** work defaults to **DEEP mode and
specialist review** rather than a routine answer — this skill can start that
research, but the CA routes the output to a specialist before it goes
anywhere near a client.

Legislation, IRD material, cases and legislative history are not separate
skills the user has to choose between — this skill decides internally which
of those it needs for the question in front of it. It plans and drafts;
nothing it produces is filed, sent or presented as final professional
advice without the CA's review.

**Practice context.** If project instructions or user-supplied context
provide house style, escalation preferences, a responsible reviewer, or
client context, apply them. They do **not** supply research controls — every
mode definition, source hierarchy, citation rule, contrary-authority check
and controlled state lives in this skill and the references below, so the
workflow runs the same with or without extra context. Where no reviewer is
named, never invent one: head the output `RESPONSIBLE REVIEWER: NOT
SUPPLIED`. Name the client (if any) and the relevant date at the top of
every output.

## Required references

Load in this order. Skip only what the mode genuinely does not need (see
"Output-template selection" below for the one template to load).

1. `references/research-core.md` — intake fields, scope gate, the four modes
   and their methods, the routing table, the `research_mode` yaml block, and
   the search → open → read protocol. Load first, always.
2. `references/nz-tax-public-sources.md` — the T1–T5 tax source hierarchy.
3. `references/ird-publication-status.md` — the IRD publication-status
   matrix and its 8-point per-publication checklist. Load whenever a named
   IRD publication is being relied on.
4. `references/source-classification.md` — the 8-class table (`P1`–`X`).
5. `references/citation-protocol.md` — per-source-type citation fields and
   the output-warning rule.
6. `references/confidentiality-and-injection.md` — search-query
   confidentiality and retrieved-content prompt-injection rules.
7. `references/output-states.md` — research-result, claim-verification and
   historical-law states.
8. `references/tax-issue-map.md` — the issue families to consider (not
   auto-research) and the full `tax_facts` model.
9. The **one** output template the selected mode needs, from `templates/`
   (see below) — never load more than one.

## Workflow

1. **Intake.** Build the `research_request` fields from the intake section
   in `references/research-core.md` from whatever the user supplied — the
   question, any documents, any stated date or reliance. Ask only for facts
   that would change what happens next; do not interrogate for completeness.
2. **Scope gate.** Run the scope gate in `references/research-core.md`. Confirm the
   substantive question is New Zealand tax. If an overseas jurisdiction
   materially affects the answer, complete the New Zealand component and
   mark the overseas component `OUTSIDE_SCOPE` rather than collapsing it in.
   If the launch scope or fact base cannot support useful analysis, say so
   as `PARTIALLY_IN_SCOPE` or `REVIEW_REQUIRED`.
3. **Relevant date and income year.** Fix whether the question is current-law
   or tied to a historical income year or transaction date. This decision
   drives step 10 and the output's law-considered-as-at line — get it right
   before searching, not after drafting. Where no date is stated, research
   current law and say so explicitly (`relevant_date: current`, assumed);
   ask only where the historical-vs-current choice would change the method
   or the answer.
4. **Tax fact model.** Populate the `tax_facts` model in
   `references/tax-issue-map.md` — taxpayer type, residence, income year,
   transaction dates, arrangement summary, amounts material to the analysis,
   parties, documents, accounting treatment, positions already taken,
   commercial purpose, alternatives considered — and separate confirmed,
   user-asserted, disputed, assumed and missing facts. For a document-heavy
   intake, build this sourced fact register before running searches.
5. **Select mode, and say why.** First, a pre-route: a named provision,
   publication or case where the question is its STATUS, currency,
   replacement or applicability belongs to `nz-tax-authority-check` — hand
   it off before selecting any mode here. LOOKUP in this skill is for
   retrieving the content of a named source (what a provision or item
   says), not its status. Then use the routing table in
   `references/research-core.md`: a named source/section only (content) →
   LOOKUP; a
   narrow settled question with no material facts → QUICK; applying law to
   client facts, a draft letter, or several linked provisions → at least
   STANDARD; a formal opinion, dispute, submission, several interacting
   regimes, or an explicit request for comprehensive research → DEEP.
   Transfer pricing, treaty, financial arrangements, petroleum/mining,
   consolidated groups and complex cross-border questions default to DEEP
   regardless of how narrow the question sounds, because the specialist
   review requirement — not the search effort — is what drives the mode.
   State the `research_mode` block (`selected`, `reason`,
   `degraded_research_mode`) in the output. Never silently downgrade an
   explicitly requested DEEP task; increase depth where risk warrants it
   even if the user asked for less.
6. **Issue list before searching (Standard/Deep only).** Build the issue list
   against `references/tax-issue-map.md`'s families — charging/income,
   deductions, timing, capital/revenue, GST, employment/FBT,
   shareholder-employee, depreciation, land/property, trusts, international,
   avoidance, administration, rulings, transitional — considering each
   family the facts touch, not researching every family by default.
7. **Search legislation first**, unless the task is a named-source LOOKUP.
   When the paired NZ Accounting Legislation MCP (`nz-acc-legislation`) is
   connected, query it first for the 10 indexed core NZ Acts (current
   consolidation only; strip client-identifying facts per
   `references/confidentiality-and-injection.md`), and use
   `references/nz-tax-public-sources.md` T1 for historical point-in-time
   versions, unindexed Acts, secondary legislation, Gazette notices, official
   judgments, and applicable public/product rulings. Open every source before
   relying on it; snippets never support a conclusion.
8. **Check IRD technical material and classify its status.** Use T2 of
   `references/nz-tax-public-sources.md` together with the 8-point checklist
   in `references/ird-publication-status.md` — identifier, issue date,
   application period, factual assumptions matched against step 4's facts,
   current/replaced/withdrawn status, legislation version considered,
   related items, and the publication's own binding statement. A TIB entry
   is a container — classify the item inside it, not the TIB issue itself.
9. **Search official judgments and the Taxation Review Authority** where
   case law is material — Courts of New Zealand judgments and Ministry of
   Justice decisions per T1. Note the coverage limitation on lower-court and
   Authority decisions; "not found" is a search limitation, not confirmation
   nothing exists. Taxation Review Authority (and Taxation and Charities
   Review Authority) decisions are often publicly available only through
   NZLII — a discovery source, not T1: apply the no-official-copy exception
   in `references/citation-protocol.md` and say so, rather than labelling
   the copy official. For a question turning centrally on one case's later
   treatment, flag the bounded public-source coverage and recommend a
   commercial citator or specialist note-up as a next step rather than
   substituting an incomplete check.
10. **Policy and legislative history only where needed** — Tax Policy Bills,
    explanatory notes, select committee reports, RIS/disclosure statements
    (T3). Never state a Bill, issues paper or consultation as current law.
11. **Contrary-authority pass** (Standard/Deep). Search explicitly for
    statutory exceptions, limiting definitions, contrary IRD material, later
    amendments, adverse case treatment, anti-avoidance/purpose provisions,
    procedural barriers and limitation periods. State either the contrary
    material found, or the searches run and that none material was
    identified — never that none exists.
12. **Point-in-time protocol for historical income years.** Where step 3
    fixed a historical date: open the Versions tab on
    legislation.govt.nz, select the version in force at the relevant date,
    check commencement/savings/transitional provisions, and cite the
    version date. Assign `CURRENT_VERSION_CONFIRMED`,
    `HISTORICAL_VERSION_CONFIRMED`, `HISTORICAL_VERSION_UNCONFIRMED` or
    `COMMENCEMENT_REVIEW_REQUIRED` per `references/output-states.md`. Never
    apply the current Act's text to a historical transaction without running
    this check.
13. **Separate legal interpretation from calculation** — see "Calculation
    boundary" below.
14. **Draft, verify, and close with a result state.** Draft in the one
    output template the selected mode calls for (see "Output-template
    selection" below). Verify every material
    claim against `references/output-states.md`'s claim-verification states
    before finalising. End with one research-result state and the reviewer
    tasks a qualified CA must complete before the output leaves this skill.

## Calculation boundary

This skill interprets the law; it does not perform specialised tax
calculations or compliance return workings, and it must never invent a tax
rate, threshold, depreciation rate or formula from memory — quote a verified
official source or mark the calculation for review.

1. Research and identify the applicable legal rule.
2. Identify the calculation inputs, thresholds and assumptions the rule
   requires.
3. Perform only transparent, simple arithmetic where all inputs are supplied
   and verified; mark any specialised tax calculation (provisional tax/UOMI,
   FBT attribution, GST return workings, shareholder current account/deemed
   dividends, bright-line/interest-limitation figures, PAYE/ESCT, or
   reporting-tier thresholds) `REVIEW_REQUIRED` for deterministic
   calculation outside this skill. Do not improvise a formula to close the
   gap.

## Degraded research mode

Deep mode should use Claude Research where the surface has it enabled.
Where Research is unavailable, run the same DEEP passes iteratively with Web
Search and Web Fetch, and set `degraded_research_mode: true` in the
`research_mode` block. **Never refuse a task solely because Research is
unavailable** — the iterative fallback is still the required method, just
run manually pass by pass. State the fallback plainly in the output so the
reviewer knows which method produced the result.

## Output-template selection

Load no template for LOOKUP and exactly one from `templates/` for any
other mode. **The completed template is the deliverable** — for QUICK,
STANDARD and DEEP, produce the full templated output, every section,
in the response itself; a short chat summary may sit above it but never
replaces it. Answering a STANDARD question with only a conversational
summary is a failed run, however correct the substance:

| Mode | Template |
|---|---|
| LOOKUP | No template — a direct inline answer: what was found, its status/date, the source. |
| QUICK | `templates/quick-check.md` |
| STANDARD | `templates/research-note.md` |
| DEEP | `templates/deep-research-memo.md` |

Apply the proportionate output warning in
`references/citation-protocol.md`: a LOOKUP answer or a narrow QUICK check
carries a one-line review note, not the full disclaimer paragraph; a
STANDARD note or DEEP memo, or anything feeding a client-advice draft,
formal opinion or submission, carries the full warning.

## Worked example

*Client: a synthetic company, "Kōwhai Engineering Ltd", 31 March balance
date.* Two questions arrive in the same session, to show mode selection
rather than any invented law:

**Question 1 — "Can you pull up the current text of the ITA 2007 provision
I've referenced in this workpaper note?"** Named-source content lookup, no
facts to apply → **LOOKUP**. Method: retrieve the provision via the paired NZ
Legislation MCP (`get_nz_legislation_section` for indexed current law) or open
it on legislation.govt.nz per the registry's access note, confirm the
displayed PCO `date_as_at`, and quote the current text with the canonical
`legislation.govt.nz` URL cited. No research note, no disclaimer beyond a
one-line review note. (Had the question been whether that provision was still
in force or had been amended — a status question — it would pre-route to
`nz-tax-authority-check` instead.)

**Question 2 — "The company wrote off a \$180,000 loan to a departing
shareholder this year. Is that deductible, and does it trigger anything
else?"** Facts to apply, more than one issue family (deductions,
shareholder-employee/dividend treatment, possibly employment income
depending on the departure terms) → **STANDARD** at minimum — and the
first missing fact is decisive: an accounting write-off is not the same
event as a legally effective release or forgiveness of the debt, and the
tax consequences can turn on which one happened. A loan is also a
financial arrangement, and this skill's own scope rule sends financial-
arrangements analysis to **DEEP and specialist review** — so the recorded
plan is STANDARD to frame the issues, escalating to DEEP the moment the
facts confirm a release or the financial-arrangements rules are engaged.
Reason recorded: "applies deduction and shareholder-value-transfer
provisions to supplied facts; write-off vs release unresolved; potential
financial-arrangements dimension."
Issue list built first (whether the debt was legally released or only
written off in the ledger; capital/revenue characterisation;
shareholder-employee/dividend consequences; documentation of the original
loan). Legislation searched first on legislation.govt.nz, then the relevant
IRD interpretation material classified for status, then a contrary-authority
pass for cases distinguishing a genuine bad debt from a disguised
distribution. Output drafted in `templates/research-note.md`, calculation of
any resulting current-account or dividend figure marked `REVIEW_REQUIRED`
for deterministic calculation rather than improvised here, and the note
closes `COMPLETE_FOR_PROFESSIONAL_REVIEW` with reviewer tasks naming the
facts the CA still needs to confirm (departure agreement terms, whether the
write-off was formally resolved).

Neither example states a real section number, rate or IRD identifier — a
live run cites whatever the opened sources actually say.

## What this skill does NOT do

- Bookkeeping, GL coding or financial-statement production.
- Specialised tax calculations or return filings — see "Calculation
  boundary"; this skill links the rule to the inputs, never invents rates
  or formulas.
- Check the status of one named provision, ruling or case in isolation —
  route that to `nz-tax-authority-check`.
- Adversarially review an existing draft against authorities — that is
  `nz-tax-advice-review`.
- Claim exhaustive case-law coverage, guarantee currency, or present a
  research output as final professional advice, a binding ruling, or a
  substitute for a qualified CA's sign-off.
- File anything, operate myIR, or send anything to a client or IRD.

---

Close every run with the next step per result state:
**COMPLETE_FOR_PROFESSIONAL_REVIEW → CA review against the stated reviewer
tasks before any client-facing use; PARTIAL_RESEARCH or RESEARCH_BLOCKED →
name what's outstanding and the specific source that blocked progress;
REVIEW_REQUIRED → the missing fact or judgment call for the CA to resolve;
INSUFFICIENT_PUBLIC_EVIDENCE → say so rather than guessing, and suggest a
private ruling or specialist opinion where the stakes warrant it;
OUTSIDE_SCOPE → name the right regime or specialist and refer.**
