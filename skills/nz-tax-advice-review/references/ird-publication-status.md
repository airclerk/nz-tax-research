# Inland Revenue publication-status matrix

Load this whenever a specific Inland Revenue publication is being relied on
— a named ruling, interpretation statement, QWBA, determination, statement,
alert, summary, issues paper or TIB item. It supplements
`nz-tax-public-sources.md` (which maps each family to a source class and
domain) with the default legal-weight treatment and the checklist every such
publication needs before a material proposition can rest on it.

None of the treatments below are a substitute for opening the publication
itself. A publication's own text can narrow, qualify or withdraw the default
treatment stated here — always check what the specific document says about
its own status before applying the row.

## The matrix

| Publication type | Default treatment |
|---|---|
| Public ruling | Binding on Inland Revenue only where the taxpayer's circumstances match the specified arrangement, law and period; the taxpayer may choose to apply it |
| Product ruling | Same principle, for the specified product/arrangement and period |
| Interpretation statement | Not binding on the Commissioner or the courts; generally reliable as Inland Revenue's stated interpretation; may constitute the Commissioner's official opinion with interest/penalty consequences for a taxpayer who relied on it |
| Interpretation guideline | Not binding on the Commissioner or the courts; generally reliable as Inland Revenue's stated interpretation; may constitute the Commissioner's official opinion with interest/penalty consequences for a taxpayer who relied on it |
| QWBA (Questions We've Been Asked) | Not binding on the Commissioner or the courts; generally reliable as Inland Revenue's stated interpretation; may constitute the Commissioner's official opinion with interest/penalty consequences for a taxpayer who relied on it |
| Determination | Instrument-specific status made under a specific empowering provision — some bind the Commissioner and/or taxpayers (e.g. certain financial-arrangement determinations), others are operational only; check the determination's own status statement and empowering provision, never assume a family-wide default |
| Standard practice statement | Non-binding statement of how the Commissioner will exercise a discretion or practice; not a substitute for the statute |
| Operational statement/position | Practical application or operational approach; classify scope carefully |
| Revenue alert | Emerging issue and current view, not final position |
| Technical decision summary | Information only; not official IRD position and not binding |
| Case summary | Summary only; check the judgment, appeal status and later legislation |
| Issues paper | Initial view or consultation; cannot be relied on as final law or position |
| TIB (Tax Information Bulletin) | Container; classify each included publication by its own type — "it's in the TIB" is not itself a status |

## The 8-point per-publication checklist

For any IRD publication a material proposition relies on, check and record
all eight before treating it as support:

1. **Identifier and title** — the exact publication number/code and title,
   not a paraphrase (e.g. "IS 22/04", not "the IRD statement about X").
2. **Issue date** — when it was published.
3. **Application period** — the period(s) it says it applies to; this can
   differ from the issue date.
4. **Factual assumptions** — the facts, arrangement or question the
   publication assumes or was written against; compare against the actual
   facts in front of Claude rather than assuming a match.
5. **Current/replaced/withdrawn status where stated** — check whether the
   publication itself, or a later one, says it has been replaced or
   withdrawn.
6. **Legislation version considered** — which version of the Act or
   provision the publication was interpreting; a later amendment can leave
   the publication's reasoning current but its citation of the section
   number or wording stale.
7. **Related or replacement items** — any publication it references,
   supersedes or is superseded by.
8. **Whether the publication itself warns that it is non-binding or
   information only** — most families do (see the matrix above), but read
   the document's own disclaimer rather than relying on the family default
   alone; a specific document can be narrower than its family's usual
   treatment.

Record a field as `NOT_STATED` where the publication genuinely does not
state it — never invent an identifier, application period or legislation
version to fill the checklist.

A publication whose status is genuinely unclear from public sources
(checkpoint 5) should not support a material conclusion — mark the claim
`REVIEW_REQUIRED` per `output-states.md` rather than treating silence as
"still current." A material factual mismatch between the user's facts and
the publication's stated arrangement or question (checkpoint 4) means the
publication does not support application to those facts — mark the claim
`UNSUPPORTED` or `REVIEW_REQUIRED`. `SUPPORTED_WITH_QUALIFICATION` is only
for a publication that directly supports a narrower, stated claim — not for
a facts mismatch.
