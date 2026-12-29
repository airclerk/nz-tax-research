# Controlled output states

Every workflow must return states from these four sets where applicable.

## Scope-gate states

Returned by the scope gate in `research-core.md`:

- `IN_SCOPE` — the question is within the supported NZ tax/legal launch
  scope.
- `PARTIALLY_IN_SCOPE` — part of the question is in scope; the rest is
  not and must be marked accordingly.
- `OUTSIDE_SCOPE` — the question, or a component of it, falls outside
  the supported NZ tax/legal launch scope.
- `REVIEW_REQUIRED` — the scope gate cannot resolve the question without
  professional judgment or missing facts.

`REVIEW_REQUIRED` and `OUTSIDE_SCOPE` each appear in more than one set
below. When an output uses one of these values, make clear from context
(or an explicit label such as "Result state:") which set — scope-gate or
research-result — it belongs to.

## Research-result states (§5.12)

One of these ends every workflow:

- `COMPLETE_FOR_PROFESSIONAL_REVIEW` — the skill completed its defined
  public-source method for the selected mode. "Complete" does not mean
  the research is exhaustive or professionally approved.
- `PARTIAL_RESEARCH` — the method was not completed in full; state what
  remains outstanding.
- `REVIEW_REQUIRED` — missing facts or a professional-judgment call
  prevent a bounded answer without human input.
- `RESEARCH_BLOCKED` — a required official source could not be reached
  or opened, blocking further progress on a material point.
- `INSUFFICIENT_PUBLIC_EVIDENCE` — no material public source could be
  found either way on the question asked.
- `OUTSIDE_SCOPE` — the question, or a component of it, falls outside
  the supported NZ tax/legal launch scope.

## Claim-verification states (§5.11)

Assign one to every material claim before finalising a Standard or Deep
result. A claim may remain in a draft only when its state and limitation
are visible.

- `SUPPORTED` — an opened official source directly confirms the claim.
- `SUPPORTED_WITH_QUALIFICATION` — supported, subject to a stated
  condition, exception or scope limit.
- `CONFLICTED` — official sources point in different directions.
- `UNSUPPORTED` — no source was found that supports the claim.
- `SOURCE_UNAVAILABLE` — a likely source was identified but could not be
  opened or verified.
- `WRONG_DATE_OR_VERSION` — the source found is not the version in force
  at the relevant date.
- `WRONG_JURISDICTION` — the source found is not New Zealand authority.
- `REVIEW_REQUIRED` — the claim needs professional judgment beyond what
  public-source verification can settle.

## Historical-law states (§5.9)

Assign one whenever point-in-time law is in play.

- `CURRENT_VERSION_CONFIRMED` — the current version was opened and
  confirmed as at the research date (including via a non-stale paired NZ
  Legislation MCP retrieval with PCO `date_as_at` disclosed, for current-
  consolidation law on indexed Acts).
- `HISTORICAL_VERSION_CONFIRMED` — the version in force at the relevant
  historical date was opened and confirmed (Versions tab or official
  scan).
- `HISTORICAL_VERSION_UNCONFIRMED` — a historical version is required but
  could not be confirmed.
- `COMMENCEMENT_REVIEW_REQUIRED` — commencement, savings or transitional
  provisions are material and need professional review.

## Skill- and template-specific vocabularies

The advice-review overall result (`SUPPORTED` / `REQUIRES QUALIFICATION` /
`MATERIAL RESEARCH GAPS`) is a template-level vocabulary defined in
`templates/advice-review.md` inside `nz-tax-advice-review`. It does not
replace the research-result state above.
