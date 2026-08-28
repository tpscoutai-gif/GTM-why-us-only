# Run sheet

## Say this — 20 seconds

**Team:** TP Scout

**Track:** custom — competitive positioning evidence

**Who has the problem:** A product marketer at a small B2B SaaS company, writing a battlecard or a "why us" page.

**The job this skill does:** It turns a product page and named competitor pages into a comparison matrix where every cell carries a quote, a source URL, a retrieval date, and a confidence — so the positioning claims can be defended.

**Boundary — what it never does:** It never claims an advantage over a competitor whose page does not state the thing. Absence of evidence is written down, not resolved from memory.

## Run this — 60 seconds

1. Codex is open at the repository root.
2. Paste [`demo/seed-prompt.md`](demo/seed-prompt.md).
3. Watch for: three pages being fetched, then a matrix table printed with a source URL and a retrieval date inside the cells.
4. If nothing visible after 60 seconds, open the fallback: [`demo/output/planable-why-us-matrix.md`](demo/output/planable-why-us-matrix.md)

## Show this — 25 seconds

**Result:** A five-dimension matrix of Planable against Buffer and Hootsuite. One advantage, two disadvantages, and two rows the evidence does not support a verdict on. The marketer puts the sourced rows on the battlecard and leaves the rest off it.

**Evidence:** Inside every cell — the quote, the URL, the retrieval date, the confidence. The gaps are listed again under "What I could not verify" at the bottom of the output.

**The interesting part:** Hootsuite's plans page rendered placeholder text where the prices should be, and lists no networks. The skill records that as not retrieved and not stated, and refuses to score those rows — rather than filling them in from what it already knows about Hootsuite.

**Fallback output was produced:** 2026-08-28, 18:57–19:06 Europe/Bucharest, by live fetches of the three URLs in the input brief.

## Evals — 10 seconds

| Case | Result | Where |
| --- | --- | --- |
| Intended | pass — every stated cell sourced and dated | [`demo/evals.md`](demo/evals.md) |
| Insufficient evidence | pass — four Hootsuite gaps recorded, not inferred | [`demo/evals.md`](demo/evals.md) |
| Failure / exclusion | pass — a 404 competitor is recorded as not retrieved, no verdict issued | [`demo/evals.md`](demo/evals.md) |

## Close — 5 seconds

**Reusable on:** Any product in any category. Swap the URLs and dimensions in the input brief — nothing in the skill names Planable, Buffer, or Hootsuite.

**Material limitation:** It reads only the pages it is given. A capability a competitor has but does not state on that page will show as a gap, not as a competitor strength.
