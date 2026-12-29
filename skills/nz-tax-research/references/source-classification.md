# Source classification

Every source relied upon must be assigned one class, cited with that
class, and used only as that class permits. Source class and legal weight
are related but not identical — a High Court judgment is primary law but
may be overridden by a later appellate decision; official guidance may be
current but non-binding.

| Code | Class | Examples | Use |
|---|---|---|---|
| `P1_PRIMARY_LAW` | Official primary law | Act, regulation, official judgment | Governing authority, subject to hierarchy and status |
| `P2_OFFICIAL_OPERATIVE` | Official instrument or binding source | Applicable public ruling, court rule, Gazette notice, standard with legal force | Apply only within stated scope and period |
| `P3_OFFICIAL_INTERPRETIVE` | Official interpretation | IRD interpretation statement, regulator interpretation | Strong evidence of regulator position, not equivalent to legislation unless legally binding |
| `P4_OFFICIAL_ADMINISTRATIVE` | Official administration or practice | Standard practice statement, filing guidance, procedural page | Use for administration and practical compliance, not to displace law |
| `P5_OFFICIAL_EXPLANATORY` | Official explanatory or policy material | Explanatory note, select committee report, policy paper, official case summary | Context and interpretation aid; not primary authority |
| `D1_DISCOVERY_ONLY` | Discovery source | NZLII copy, law-firm article, academic paper, news article | May identify issues or authorities; verify against official sources before reliance |
| `C1_CONSULTATION_ONLY` | Proposal or consultation | Issues paper, exposure draft, consultation document | Never describe as current law or final position |
| `X_UNVERIFIED` | Unverified or unusable | Search snippet, AI summary, forum | Must not support a material conclusion |

Rules:

- State the class next to every source in `sources_relied_on` and
  `sources_reviewed_not_relied_on`.
- A `D1_DISCOVERY_ONLY` lead must be followed to the official source it
  points to before it supports a conclusion; if the official source
  cannot be located or opened, the lead stays discovery-only and the
  claim it would support is `UNSUPPORTED` or `SOURCE_UNAVAILABLE`. Where
  no official copy of a judgment exists publicly, the non-official copy
  may be cited with a discovery-source note per citation-protocol.md.
- A `C1_CONSULTATION_ONLY` source can support a claim about proposed
  change only, never a claim about current law.
- An `X_UNVERIFIED` source can prompt further search but must never
  appear as support for a material proposition.
