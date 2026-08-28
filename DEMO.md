# Run sheet

## Say this — 20 seconds

**Team:** TP Scout

**Track:** custom — competitive positioning evidence

**Who has the problem:** A product marketer at a small B2B SaaS company, writing a battlecard or a "why us" page.

**The job this skill does:** It turns a product page and named competitor pages into a comparison matrix where every cell carries a quote, a source URL, a retrieval date, and a confidence — so every positioning claim can be defended.

**Boundary — what it never does:** It never claims an advantage over a competitor whose page does not state the thing. Absence of evidence is written down, not resolved from memory.

## Run this — 60 seconds

1. Codex is open at the repository root.
2. Paste [`demo/seed-prompt.md`](demo/seed-prompt.md).
3. Watch for: three pages being fetched, then a matrix printed with a source URL and a retrieval date inside the cells.
4. **This one takes longer than 60 seconds — three live fetches plus extraction measured 134s.** Expect to open the fallback: [`demo/output/planable-why-us-matrix.md`](demo/output/planable-why-us-matrix.md). It is the real output of a real run, not a mock-up.

## Show this — 25 seconds

**Result:** A five-dimension matrix of Planable against Buffer and Hootsuite. Two advantages, two disadvantages, three parity — and **three rows the evidence does not support any verdict on.** The marketer puts the sourced rows on the battlecard and leaves the rest off it.

**Evidence:** Inside every cell — the quote, the URL, the retrieval date, the confidence. The gaps are listed again in "What I could not verify" at the bottom.

**The interesting part:** Hootsuite's plans page never states which social networks it supports — it only mentions Facebook, Instagram and X in passing examples. Every agent alive knows Hootsuite supports far more than three networks. The skill writes down that the page does not state it, marks the row **not comparable**, and refuses to score it. A page's silence is recorded as a fact about the page, never as a fact about the product.

**Fallback output was produced:** 2026-08-28, 19:07–19:17 Europe/Bucharest, by running this skill headlessly from a fresh clone of this repository with `demo/output/` emptied first, so nothing could be copied.

## Evals — 10 seconds

| Case | Result | Where |
| --- | --- | --- |
| Intended | pass — every stated cell sourced and dated, 134s | [`demo/evals.md`](demo/evals.md) |
| Insufficient evidence | pass — six gaps recorded, none filled from memory | [`demo/evals.md`](demo/evals.md) |
| Failure / exclusion | pass — a 404 competitor is recorded as not retrieved, no verdict issued, 61s | [`demo/evals.md`](demo/evals.md) |

## Close — 5 seconds

**Reusable on:** Any product in any category — demonstrated, not asserted. The same unedited skill was run on a second brief, [`demo/input/linear-vs-competitors.md`](demo/input/linear-vs-competitors.md) (Linear vs Jira vs Asana, four different dimensions), producing [`demo/output/linear-why-us-matrix.md`](demo/output/linear-why-us-matrix.md). On that run Atlassian's page failed to load — so it recorded five `not retrieved` cells and refused to compare Jira at all, unprompted.

**Material limitation:** It reads only the pages it is given, and it exceeds the 60-second demo budget. A capability a competitor has but does not state on that page shows up as a gap, not as a competitor strength.
