# Tax issue map and fact model

Issue checklist and fact model used by `nz-tax-research`.

## Issue families — consider, don't auto-research

Use this list at workflow step 6 to build the issue list for a Standard or
Deep task. It is a **checklist to consider against the facts in front of
you**, not a set of families to research by default on every question — a
narrow FBT question does not need a trusts-attribution pass just because
trusts appear on the list. Route a family in only where the facts actually
raise it.

- [ ] **Charging and income provisions** — is an amount income at all, and
  under which provision?
- [ ] **General and specific deductions** — is an amount deductible, and
  does a specific-deduction or denial provision override the general
  permission?
- [ ] **Timing and quantification** — which income year does the amount
  belong to, and how is it quantified?
- [ ] **Capital/revenue characterisation** — is the amount, asset or
  transaction capital or revenue in nature?
- [ ] **GST** — taxable activity, supply characterisation, input tax
  deductibility, adjustments, zero-rating, exemptions.
- [ ] **Employment income, PAYE, ESCT and FBT** — is a benefit or payment
  caught, and under which regime?
- [ ] **Shareholder-employee, dividends and value transfers** — does a
  payment, write-off or benefit have shareholder-employee or dividend
  consequences?
- [ ] **Depreciation and asset classification** — what asset class, method
  and rate apply?
- [ ] **Land and property provisions** — bright-line, land-sale intention,
  interest limitation, other property-specific rules.
- [ ] **Trust attribution and distributions** — does the arrangement
  involve a trust, and if so what attribution or distribution consequence
  follows?
- [ ] **Residence, source, CFC/FIF, withholding and treaties** — is there a
  cross-border or non-resident element?
- [ ] **Tax avoidance and reconstruction** — could the arrangement's
  purpose or effect attract the general anti-avoidance provision?
- [ ] **Record keeping, returns, assessments, penalties and disputes** —
  are there administrative, penalty or disputes-process consequences?
- [ ] **Binding rulings and administrative relief** — would a private or
  product ruling, or another form of administrative relief, be the more
  appropriate route than a research note?
- [ ] **Transition and commencement** — does a recent legislative change
  affect which version of the law applies to these facts?
- [ ] **Calculations required after the legal rule is established** — once
  the rule is settled, does a number still need to be produced? If so, hand
  off per the calculation-handoff section of `SKILL.md` rather than
  computing it inline.

## `tax_facts` model

Populate this model at workflow step 4 before running searches.

```yaml
tax_facts:
  taxpayer_type: individual | company | trust | partnership | other | unknown
  residence_status: string | unknown
  tax_period_or_income_year: string | unknown
  transaction_dates: []
  arrangement_summary: string
  amounts_material_to_analysis: []
  parties_and_relationships: []
  legal_documents: []
  accounting_treatment: string | unknown
  tax_positions_already_taken: []
  commercial_purpose: string | unknown
  alternatives_considered: []
  confirmed_facts: []
  user_asserted_facts: []
  disputed_facts: []
  assumptions: []
  missing_facts: []
```

Field notes:

- `arrangement_summary` should describe the transaction in generic terms
  suitable for a public search query — see
  `references/confidentiality-and-injection.md` before this fact ever
  reaches a search bar.
- `amounts_material_to_analysis` records the figures the *analysis* turns
  on (thresholds crossed, materiality), not a full ledger extract.
- `tax_positions_already_taken` matters for consistency and disputes-risk
  analysis — a position taken in a filed return changes the stakes of
  getting the current question wrong.
- Keep `confirmed_facts` / `disputed_facts` / `assumptions` / `missing_facts`
  in sync with the intake model in `references/research-core.md` §1 — this
  is the tax-specific elaboration of that same fact register, not a second,
  competing one.
