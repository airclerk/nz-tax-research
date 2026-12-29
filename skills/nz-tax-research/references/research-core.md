# NZ research core — intake, scope, modes, search protocol

Shared method for every NZ tax and legal research skill. Load this file
first, before any registry or practice module.

## 1. Intake

Infer fields from supplied material where possible. Do not ask questions
that would not change what you do next.

```yaml
research_request:
  jurisdiction: NZ
  question: string
  relevant_date: date | current | unknown
  intended_use: informal_direction | internal_research | client_advice_draft | formal_opinion_draft | submission_or_dispute | document_review | update_scan
  audience: string | unknown
  facts:
    confirmed: []
    user_asserted: []
    disputed: []
    assumed: []
    missing: []
  supplied_sources: []
  requested_output: string | inferred
  requested_mode: lookup | quick | standard | deep | auto
```

## 2. Scope gate

Check, in order:

- Is the substantive question New Zealand law or New Zealand tax?
- Does an overseas jurisdiction materially affect the answer?
- Is a relevant historical date required?
- Are client facts sufficiently bounded to provide useful analysis?
- Is the requested output within the supported launch practice areas?
- Does the task ask for professional judgment that must be marked for
  human review?

Controlled responses: `IN_SCOPE`, `PARTIALLY_IN_SCOPE`, `OUTSIDE_SCOPE`,
`REVIEW_REQUIRED`.

A cross-border matter must not be collapsed into New Zealand-only
research. Complete the New Zealand component where it can be separated,
then mark the overseas component `OUTSIDE_SCOPE`.

## 3. Research modes

### Mode 0 — LOOKUP

Use for: locating a named section, case or official publication; checking
whether a publication has been replaced; obtaining the current text of a
known provision; confirming the issue date or effective period of a named
source.

Method:

1. Find the official source.
2. Open it.
3. Confirm identity, status, date and version.
4. Return the requested information without unnecessary legal analysis.

### Mode 1 — QUICK

Use for: narrow questions with limited factual ambiguity; directional
guidance; confirmation of a reasonably settled rule; a low-consequence
internal check.

Method:

1. Check the governing legislation or other primary source.
2. Check the most relevant official interpretive source.
3. Check an obvious exception, qualification or adverse source.
4. Open and read all relied-on sources.
5. Produce a concise answer and review caveat.

Typical scale is two to six searches and two to five meaningful source
reads — completion criteria matter more than counts.

### Mode 2 — STANDARD

Use for: applying law to client facts; an internal research note; a draft
advice letter; several linked statutory provisions; a question where a
regulator's position and case law may matter.

Method:

1. Build an issue list.
2. Identify missing or decisive facts.
3. Research primary law.
4. Research relevant official interpretation and administration.
5. Research material cases or specialist decisions.
6. Check status, effective dates and replacements.
7. Search explicitly for exceptions and contrary authority.
8. Apply the facts issue by issue.
9. Verify material claims and citations.
10. Produce a structured research note.

### Mode 3 — DEEP

Use when any of: novel, unsettled or disputed issue; formal opinion,
litigation, submission or tax position; high-value or irreversible
decision; several statutory regimes interact; case law is central;
point-in-time law is material; competing characterisations could
materially alter the result; the user explicitly requests deep or
comprehensive research.

Method:

1. Do not draft a conclusion before completing a research plan.
2. Decompose the question into sub-issues.
3. Run a primary-authority pass.
4. Run an official-interpretation or regulator pass.
5. Run a case and specialist-decision pass.
6. Run a dedicated contrary-authority and exception pass.
7. Check historical versions and commencement where material.
8. Re-open the strongest sources before drafting.
9. Prepare a source and claim map.
10. Draft the analysis.
11. Run a separate verification pass.
12. Identify unresolved gaps and abstain where evidence is insufficient.

Use Claude Research where available. Where Research is unavailable, run
the same passes iteratively with Web Search and Web Fetch and mark the
result `degraded_research_mode: true` — do not refuse the task solely
because Research is unavailable.

## 4. Routing rules

The user may request a deeper mode. Claude may increase depth where risk
requires it. Claude must not silently reduce an explicitly requested Deep
task to Quick.

| Indicator | Routing effect |
|---|---|
| Named source or section only | LOOKUP |
| Narrow settled question, current law, no material facts | QUICK |
| Application to a factual scenario | At least STANDARD |
| Draft client advice | At least STANDARD |
| Formal opinion, dispute, submission or litigation | DEEP |
| Historical transaction or event | At least STANDARD; DEEP if contested |
| Several regimes or characterisations | DEEP |
| Material missing facts | Continue bounded research but output `REVIEW_REQUIRED` |
| Exact user request for comprehensive research | DEEP |
| Case treatment central to answer | DEEP or dedicated authority-check skill |

Every result states its mode:

```yaml
research_mode:
  selected: STANDARD
  reason: "The question applies several tax provisions to supplied client facts and may turn on IRD interpretation."
  degraded_research_mode: false
```

## 5. Public web research protocol

Mandatory sequence:

```text
Search -> identify candidate source -> open/fetch -> read relevant context -> classify -> cite
```

Prohibited sequence:

```text
Search -> rely on snippet -> state conclusion
```

Rules:

1. Search-result snippets are discovery leads only.
2. Open every material source before relying on it.
3. Read surrounding context, definitions, exceptions and commencement
   provisions.
4. Prefer the official source even where a secondary source is easier to
   read.
5. A secondary source may identify an authority, but Claude must then
   locate and read that authority.
6. If an official source cannot be opened, state `SOURCE_UNAVAILABLE`
   rather than pretending it was reviewed.
7. Do not claim exhaustive coverage of cases.
8. Record the search limitation where a site or PDF was inaccessible.

**Retrieval claims must match what this run actually did.** Never write that
a page was opened, read or fetched unless this run fetched it and got content
back. Where the text came from a secondary route, name it ("text confirmed via
[source]; primary page not retrieved this run"). Where nothing verified it,
mark the claim `SOURCE_UNAVAILABLE` and leave it unsupported. A source known
only from memory, or only from another document's description of it, is never
recorded as relied on. Describing a retrieval that did not happen is a
fabricated citation: it is the failure most likely to reach a court filing or
a client file undetected, and it is the one a reviewer is least able to catch.

`legislation.govt.nz` in particular refuses many automated requests, and how
far you get depends on the environment this run is in. Work through the access
note in the source registry to establish what this run can actually reach, and
report the route that supplied the text.
