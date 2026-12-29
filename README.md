# NZ Tax Research for Claude

Public-source New Zealand tax research skills for Claude, built for Chartered
Accountants and tax advisers. Each skill enforces a repeatable research
method over official New Zealand public sources rather than relying on model
memory or search snippets, and produces structured drafts for qualified
professional review.

## Included Skills

| Skill | What it does |
|---|---|
| `nz-tax-research` | End-to-end research on a substantive New Zealand tax question (`LOOKUP`, `QUICK`, `STANDARD`, or `DEEP` mode). Searches legislation first, classifies IRD material by binding status, runs a dedicated contrary-authority pass, checks point-in-time law where relevant, and drafts a claim-cited note or memo with a controlled result state. |
| `nz-tax-authority-check` | Checks a single named New Zealand tax provision, IRD publication (ruling, interpretation statement, QWBA, determination, SPS, operational statement, alert, TDS, or TIB item), or tax case for current status, effective period, replacements, and factual applicability before it is cited. |
| `nz-tax-advice-review` | Adversarially reviews an existing draft tax memo, advice letter, or internal position paper: verifies every material claim against opened official sources, checks cited IRD items for currency, runs a contrary-authority pass, and outputs a claim-by-claim correction table without silently rewriting the draft. |

## Example Prompts

1. **End-to-end tax research (`nz-tax-research`):**
   > A NZ closely held company wrote off a $150,000 shareholder loan on 31 March. Research the income tax, dividend, and FBT consequences under the Income Tax Act 2007 and any relevant IRD interpretation statements.
2. **Named authority status check (`nz-tax-authority-check`):**
   > Check whether Income Tax Act 2007 section CB 6A (bright-line test) and Inland Revenue QWBA QB 24/01 are still current, and confirm what effective dates apply.
3. **Adversarial advice review (`nz-tax-advice-review`):**
   > Red-team this draft client note on GST zero-rating of exported professional services under s 11A of the GST Act 1985: verify every statutory and IRD citation and list any unsupported claims or contrary authority.

## How It Works and What Data Is Transmitted

- **Paired NZ Legislation MCP (v1 — current consolidation):** This bundle
  includes `.mcp.json` wired to Airclerk's read-only NZ Accounting Legislation
  MCP (`https://nz-acc.airclerk.ai/mcp`), which serves section-level text,
  statutory definitions (including ITA 2007 `s YA 1`), and full-text search
  parsed daily from official Parliamentary Counsel Office (PCO) XML for 10 core
  New Zealand Acts (`ITA2007`, `TAA1994`, `GSTA1985`, `CA1993`, `TA2019`,
  `FRA2013`, `CHA2005`, `ISA2022`, `KSA2006`, `AMLCFT2009`). v1 covers the
  **current consolidation only**.
- **Authentication & privacy:** Connecting the hosted MCP uses OAuth 2.1 with
  email and a one-time verification code (`openid`, `email`, no password
  required). Your email address is processed by Supabase Auth and Airclerk's
  transactional email provider to authenticate access, and we may send a
  one-time marketing follow-up with an easy unsubscribe option; application
  logs record only aggregate tool-call metrics (tool name, allowlisted Act
  code, latency, result count) and never log raw search query text. See the
  full [Privacy Policy](https://nz-acc.airclerk.ai/privacy).
- **Live public-source retrieval:** For historical point-in-time legislation,
  unindexed Acts, secondary legislation, IRD publications, and court decisions
  (or when the MCP is not connected), these skills use Claude's built-in web
  search and web fetch capabilities to open official New Zealand sources
  (`legislation.govt.nz`, `taxtechnical.ird.govt.nz`, `taxpolicy.ird.govt.nz`,
  `ird.govt.nz`, `courtsofnz.govt.nz`, `justice.govt.nz`, and
  `gazette.govt.nz`).
- **Search-query confidentiality:** Before sending any query to the MCP or web
  search, the skills instruct Claude to strip client names, IRD numbers, NZBNs,
  addresses, confidential contract clauses, and identifying dollar amounts into
  generic tax concepts.
- **Fallback when direct retrieval fails (`legislation.govt.nz`):** Large New
  Zealand Acts (such as the Income Tax Act 2007) redirect single-section web
  URLs to the full Act HTML, which automated web fetch tools often truncate or
  fail to load. Where neither the MCP nor direct retrieval supplies the needed
  provision (for example, an unindexed Act or historical version), the skills
  confirm statutory wording via fetchable official IRD publications that quote
  the provision, ask you to paste the section text, or mark the claim
  `SOURCE_UNAVAILABLE` rather than quoting legislation from memory.

## Troubleshooting

- **Verification code did not arrive:** Check spam/junk for emails from
  `noreply@mail.airclerk.ai`, wait 60 seconds, and click **Resend code**.
- **Authorization expired or switching accounts:** Close the sign-in tab and
  click **Connect** again in Claude to start a fresh authorization request.
- **Historical or unindexed legislation:** The v1 MCP indexes the current
  consolidation of the 10 core Acts only. For earlier income years, regulations,
  or other Acts, Claude falls back to `legislation.govt.nz` and official IRD
  publications, or asks you to paste the relevant historical text.
- **Support:** Email [support@airclerk.ai](mailto:support@airclerk.ai).

## Status and Professional Responsibility

Every output is **draft public-source research for qualified professional
review** — never tax, legal, or financial advice, and not a substitute for a
commercial citator, licensed commentary, or a Chartered Accountant's
independent judgment. Public case-law coverage is incomplete, and nothing is
filed or sent to Inland Revenue or a client by these skills.

Maintained by [Airclerk](https://www.airclerk.ai) ·
[Privacy Policy](https://nz-acc.airclerk.ai/privacy). Not affiliated with or
endorsed by Anthropic, Inland Revenue, or the Parliamentary Counsel Office.
