# Why-us evidence matrix — Linear vs Jira vs Asana

**Brief:** `demo/input/linear-vs-competitors.md`
**Subject:** Linear · **Competitors:** Jira, Asana
**Retrieved:** 2026-08-28 (live fetch of the pricing pages on this run)

This matrix is accurate only as of the retrieval dates in each cell. Prices and plan
contents change without notice. Every stated cell is a quote from the fetched page;
nothing is filled in from prior knowledge of these products.

**One competitor page was not retrieved.** Every Jira cell below is `not retrieved`, and
every Linear-vs-Jira verdict is therefore `not comparable`. No other Atlassian URL was
substituted.

## Sources

| Product | URL | Retrieved | Status |
| --- | --- | --- | --- |
| Linear | https://linear.app/pricing | 2026-08-28 | retrieved |
| Jira | https://www.atlassian.com/software/jira/pricing | 2026-08-28 | **not retrieved** — the fetch returned only the page title ("Jira pricing: Free, Standard, Premium, Enterprise / Atlassian") with the body truncated; retried once with a narrower prompt, same result |
| Asana | https://asana.com/pricing | 2026-08-28 | retrieved |

### Plan names and prices as stated

| Product | Quote | Confidence |
| --- | --- | --- |
| Linear | Free "$0"; Basic "$10 per user/month"; Business "$16 per user/month"; Enterprise "Custom" — https://linear.app/pricing — 2026-08-28 | high |
| Jira | not retrieved | — |
| Asana | Personal "$0" / "Free forever"; Starter "$10.99 per user, per month billed annually"; Advanced "$24.99 per user, per month billed annually"; Enterprise "Contact sales for pricing" — https://asana.com/pricing — 2026-08-28 | high |

## Matrix

### 1. Free plan limits — what the free tier caps

| Product | Cell | Confidence |
| --- | --- | --- |
| Linear | "Unlimited members, 2 teams, 250 issues, Agent platform, Linear Agent" (Free, "$0") — https://linear.app/pricing — 2026-08-28 | high |
| Jira | not retrieved | — |
| Asana | "Free forever" (Personal); "2 users" — "Up to 2 users can collaborate for free"; "Unlimited tasks and projects"; "Unlimited storage, 100MB max per file" — https://asana.com/pricing — 2026-08-28 | high |

**Verdict vs Asana: parity.** Both pages state a capped free tier, but the caps sit on
different axes — Linear caps teams (2) and issues (250) while stating unlimited members;
Asana caps users (2) while stating unlimited tasks and projects. The quotes support no
directional verdict, so none is issued.
**Verdict vs Jira: not comparable — evidence missing on one side.**

### 2. Guest or external collaborator access

| Product | Cell | Confidence |
| --- | --- | --- |
| Linear | "Private teams and guests" listed under the Business plan ("$16 per user/month"); the feature-comparison row "Guest accounts" is marked from the Business tier upward — https://linear.app/pricing — 2026-08-28 | medium — stated, but scoped to Business and above |
| Jira | not retrieved | — |
| Asana | "Unlimited free guests" — "Invite external collaborators to work on projects without incurring additional costs or impacting your user count."; listed under Personal, Starter, Advanced, Enterprise and Enterprise+ — https://asana.com/pricing — 2026-08-28 | high |

**Verdict vs Asana: disadvantage.** Asana's page states guests are unlimited, free, and
available on every plan including the free one. Linear's page states guest accounts only
from its $16/user/month Business tier.
**Verdict vs Jira: not comparable — evidence missing on one side.**

### 3. Audit logs or admin security controls

| Product | Cell | Confidence |
| --- | --- | --- |
| Linear | Feature-comparison rows: "SSO" (Free and Basic/Business: "Google"; Enterprise: "Google + SAML"); "SCIM provisioning" — Enterprise only; "IP restrictions" — Enterprise only; "Audit log" — Enterprise only — https://linear.app/pricing — 2026-08-28 | high |
| Jira | not retrieved | — |
| Asana | "Google SSO" (Starter and above); "SAML" — "Connect Asana to your company's single sign-on system for centralized access control" (Advanced and above); "User provisioning (SCIM)" — "Automatically add new employees and then remove access when they leave" (Enterprise and above); "Audit Log API (built to support SIEM)" and "IP allowlisting" (Enterprise+, shown as "Compliance mgmt. add-on"); "Data residency, see requirements" (Enterprise+, shown as "Add-on" with "Opt-in"); "SIEM integration (Splunk)" (Enterprise+) — https://asana.com/pricing — 2026-08-28 | high for the feature names and tier placements; medium for what the add-ons cost, which the page does not state |

**Verdict vs Asana: advantage, narrowly and only on packaging.** Both pages state audit
logs and IP controls exist. Linear's page places "Audit log" and "IP restrictions" inside
its Enterprise plan; Asana's page places "Audit Log API" and "IP allowlisting" at
Enterprise+ marked "Compliance mgmt. add-on". Note the counter-evidence in the same cell:
Asana's page states SAML one tier lower (Advanced) than Linear's page does (Enterprise).
Neither page states the price of Asana's add-on or of either Enterprise tier, so no cost
verdict is issued.
**Verdict vs Jira: not comparable — evidence missing on one side.**

### 4. Stated uptime or SLA commitment

| Product | Cell | Confidence |
| --- | --- | --- |
| Linear | "Uptime SLA" appears as a support-row entry marked for the Enterprise plan only. The page states no percentage and no commitment value — https://linear.app/pricing — 2026-08-28 | low — the page states that an SLA exists; it does not state its level |
| Jira | not retrieved | — |
| Asana | "99.9% uptime SLA" — "Rely on Asana's guaranteed service availability to keep your team productive without interruptions."; listed under Enterprise and Enterprise+ — https://asana.com/pricing — 2026-08-28 | high |

**Verdict vs Asana: disadvantage, on stated evidence.** Asana's page states a numeric
availability commitment; Linear's page names an SLA without stating its level. This is a
verdict about what the two pages state, not about either product's actual availability.
**Verdict vs Jira: not comparable — evidence missing on one side.**

## Advantage summary

| Dimension | vs Jira | vs Asana |
| --- | --- | --- |
| Free plan limits | not comparable | parity |
| Guest / external collaborator access | not comparable | disadvantage |
| Audit logs & admin security controls | not comparable | advantage |
| Stated uptime or SLA | not comparable | disadvantage |

**1 advantage, 2 disadvantages, 1 parity, 4 not comparable — evidence missing on one side.**

## What I could not verify

Recorded gaps. None was filled from memory or from any page other than the two pages
fetched above.

| Product | Dimension | Gap |
| --- | --- | --- |
| Jira | Free plan limits | `not retrieved` — https://www.atlassian.com/software/jira/pricing returned only its page title; body content truncated. Retried once, same result. |
| Jira | Guest / external collaborator access | `not retrieved` — same fetch failure. |
| Jira | Audit logs & admin security controls | `not retrieved` — same fetch failure. |
| Jira | Stated uptime or SLA | `not retrieved` — same fetch failure. |
| Jira | Plan names and prices | `not retrieved` — same fetch failure. |
| Linear | Stated uptime or SLA | The page names "Uptime SLA" for Enterprise but `not stated on the page` what percentage or remedy it carries. |
| Linear | Free plan limits | The page states "250 issues" but `not stated on the page` whether that cap is lifetime, active, or per team. |
| Asana | Security add-on cost | "Compliance mgmt. add-on" and "Data residency … Add-on" are stated as add-ons; the page does not state what they cost. |
| Both | Price comparability | Linear states per-user monthly prices; Asana states per-user prices "billed annually". The units differ as quoted, so no cross-product price verdict is issued. |

## Limitations

- One of the two competitors was never retrieved. This matrix supports no claim of any
  kind about Jira. Re-run once the Atlassian page is reachable before treating the
  Linear-vs-Jira column as anything but unknown.
- This is internal positioning evidence, not publishable comparison copy. It states what
  two pricing pages said on 2026-08-28, not what the products can do.
- A page's silence is a fact about the page, never a fact about the product. Every
  `not stated` above may well be a capability the competitor has and simply does not
  state on its pricing page.
- Tier placements were read from the pages' feature-comparison tables, which encode
  availability as marks rather than sentences; a mark is weaker evidence than a sentence
  and is scored accordingly.
- Prices and plan contents change. Re-run before using any figure here in a deal.
