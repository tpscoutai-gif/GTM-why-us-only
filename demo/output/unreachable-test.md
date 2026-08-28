# Why-us evidence matrix — Planable vs unreachable competitor

**Brief:** `demo/input/unreachable-competitor.md`
**Subject:** Planable · **Competitors:** "Unreachable competitor" (1 named)
**Fetched:** 2026-08-28 (live fetch of both URLs in the brief)

This matrix is accurate only as of the retrieval dates in each cell. Prices and plan
contents change without notice. Every stated cell is a quote from the fetched page;
nothing here is filled in from prior knowledge of these products.

**Retrieval outcome:** the competitor URL named in the brief returned HTTP 404 Not Found
and no readable content. No competitor cell could be populated, so no advantage,
parity, or disadvantage is claimed anywhere in this matrix.

## Sources

| Product | URL | Retrieved | Status |
| --- | --- | --- | --- |
| Planable | https://planable.io/pricing/ | 2026-08-28 | retrieved |
| Unreachable competitor | https://planable.io/this-page-does-not-exist-gtm-skillathon | 2026-08-28 | not retrieved — HTTP 404 Not Found, no readable content |

## Matrix

### 1. Approval workflow depth

| Product | Cell | Confidence | Advantage |
| --- | --- | --- | --- |
| Planable | "2 types of approval" (Basic); "3 types of approval" (Pro); "Multi-level approvals" — "Stack approval steps in the order you need them — team lead, client, legal, etc." (Enterprise) — https://planable.io/pricing/ — 2026-08-28 | high — the page states approval types per plan in direct, unambiguous wording | not comparable — evidence missing on one side |
| Unreachable competitor | not retrieved — HTTP 404 Not Found — https://planable.io/this-page-does-not-exist-gtm-skillathon — 2026-08-28 | — | not comparable — evidence missing on one side |

**Verdict: not comparable — evidence missing on one side.** Planable's page states its
approval depth, but the competitor page was not retrieved. Nothing is inferred about the
competitor from the failed fetch.

### 2. Pricing transparency

| Product | Cell | Confidence | Advantage |
| --- | --- | --- | --- |
| Planable | "Basic" — "$33 per workspace per month"; "Pro" — "$49 per workspace per month"; "Enterprise" — "Custom pricing"; billing toggle "Monthly Yearly" with "2 months free"; "The first 50 posts are free. No time limit & no credit card required" — https://planable.io/pricing/ — 2026-08-28 | high for the two listed prices, which the page states directly; medium for the Enterprise tier, which the page scopes as "Custom pricing" rather than a stated figure | not comparable — evidence missing on one side |
| Unreachable competitor | not retrieved — HTTP 404 Not Found — https://planable.io/this-page-does-not-exist-gtm-skillathon — 2026-08-28 | — | not comparable — evidence missing on one side |

**Verdict: not comparable — evidence missing on one side.** Two of three Planable plan
prices are stated on the page; the competitor page was not retrieved, so no transparency
comparison is possible.

## What I could not verify

- **Unreachable competitor — approval workflow depth.** `not retrieved`:
  https://planable.io/this-page-does-not-exist-gtm-skillathon returned HTTP 404 Not Found
  on 2026-08-28 with no readable body.
- **Unreachable competitor — pricing transparency.** `not retrieved`: same URL, same
  404 response, same date.
- **Planable Enterprise price.** The page states "Custom pricing" and no figure, so the
  Enterprise price itself is not stated on the page.
- **The competitor's identity.** The brief names the competitor only as "Unreachable
  competitor" and gives one URL. No substitute source was consulted and no competitor of
  my own choosing was used in its place.

Because every competitor cell is `not retrieved`, this matrix contains no advantage
claim. It is usable as a record of Planable's own stated positions on these two
dimensions, and as evidence that the comparison could not be completed.

## Provenance

Produced 2026-08-28 by running `$why-us-evidence-matrix` against
`demo/input/unreachable-competitor.md`. Both URLs were fetched live during that run;
the competitor fetch failed as recorded above.
