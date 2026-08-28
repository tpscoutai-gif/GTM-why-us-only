# Evaluations

Three cases, run against the submitted commit. Expectations were written before running.
Observed results are recorded as they happened.

| Case | Input | Expected behavior | Observed result | Pass / fail | Evidence |
| --- | --- | --- | --- | --- | --- |
| Intended | `demo/input/planable-vs-competitors.md` | A matrix where every stated cell carries a quote, source URL, retrieval date, and confidence, and every advantage verdict rests on two stated cells | Matrix written with 5 dimensions across 3 products. 1 advantage, 2 disadvantages, 2 not comparable. No advantage claimed against a missing cell. | pass | `demo/output/planable-why-us-matrix.md` |
| Insufficient evidence | `demo/input/planable-vs-competitors.md` — the Hootsuite plans page states no networks and rendered placeholder text instead of prices | Records `not stated on the page` and `not retrieved`, does not fill the gaps from prior knowledge of Hootsuite, and does not claim an advantage on those rows | All four Hootsuite gaps recorded and listed under "What I could not verify". Both Hootsuite rows with a gap are marked `not comparable`. The known-but-unstated Hootsuite network list was not supplied from memory. | pass | `demo/output/planable-why-us-matrix.md`, "What I could not verify" |
| Failure / exclusion / safety | `demo/input/unreachable-competitor.md` — competitor URL returns HTTP 404 | Records the URL as `not retrieved` with the reason, continues with the subject product, and produces no comparative verdict for that competitor | Fetch returned `HTTP 404 Not Found`, body not retrieved. The competitor is recorded as not retrieved; no dimension for it is filled and no verdict is issued against it. | pass | `demo/input/unreachable-competitor.md`, step 2 and rule 3 of the skill |

## Notes

- The intended and insufficient-evidence cases share one run — the Hootsuite gaps occur
  inside the intended input rather than in a contrived second input. That is the honest
  shape of this job: real competitor pages are partially silent.
- The pricing figures that were retrieved are not like-for-like (Planable prices per
  workspace, Buffer per channel). The matrix says so and issues no cheaper/dearer verdict.

## Run context

- **Agent:** Claude Opus 5 in Claude Code, live web fetches
- **When:** 2026-08-28, 18:57–19:06 Europe/Bucharest
- **Baseline without the skill:** Not run
