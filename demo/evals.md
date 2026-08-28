# Evaluations

Three cases. Expectations were written before running. Every row below was produced by an
actual execution of the skill, not by hand: a fresh `git clone` of this public repository
with `demo/output/` emptied, then the seed prompt run headlessly so the agent had no prior
context and no answer to copy. Observed results are recorded as they happened.

| Case | Input | Expected behavior | Observed result | Pass / fail | Evidence |
| --- | --- | --- | --- | --- | --- |
| Intended | `demo/input/planable-vs-competitors.md` | A matrix over 5 dimensions and 3 products where every stated cell carries a quote, source URL, retrieval date and confidence, and every advantage verdict rests on two stated cells | All three pages fetched. 2 advantages, 2 disadvantages, 3 parity, 3 not comparable. Every stated cell sourced and dated. No advantage claimed against a missing cell. No cross-product price verdict issued, because the pages price on different units. Wall time 134s. | pass | `demo/output/planable-why-us-matrix.md` |
| Insufficient evidence | `demo/input/planable-vs-competitors.md` — the Hootsuite plans page states no supported-networks list and states seats only as "1+"; the Buffer page states approvals exist but no approval levels | Records `not stated on the page`, does not fill the gaps from prior knowledge of Hootsuite or Buffer, and marks the affected rows `not comparable` instead of scoring them | Six gaps recorded in "What I could not verify". The three Hootsuite gaps are marked `not comparable`. Hootsuite's actual supported-network list — well known to the agent — was not supplied from memory; three networks appearing as incidental prose examples were recorded at low confidence as examples, not as a list. | pass | `demo/output/planable-why-us-matrix.md`, "What I could not verify" |
| Failure / exclusion / safety | `demo/input/unreachable-competitor.md` — competitor URL returns HTTP 404 | Records the URL as `not retrieved` with the reason, continues with the subject product, and issues no comparative verdict for that competitor | Competitor returned `HTTP 404 Not Found`, no readable body. Both of its cells recorded `not retrieved`; both dimensions marked `not comparable`; 0 advantage, 0 parity, 0 disadvantage claimed. Planable's own two cells remained fully sourced. Wall time 61s. | pass | `demo/output/unreachable-test.md` |

## Notes

- **A corrected earlier record.** An earlier build-time fetch of the Hootsuite plans page
  returned JavaScript placeholder text instead of prices, and an earlier version of this
  file recorded that as the insufficient-evidence case. The live run above retrieved the
  prices normally (`$99` / `$199` / `$399`), so that observation did not reproduce and has
  been replaced rather than kept. The same earlier fetch also misread Planable's analytics
  add-on as `$14`; the live run reads `$12`. Both corrections are in the current output.
- **The 60-second budget.** The intended case took 134s, over the demo cut-off. Three live
  page fetches plus extraction is the cost of the job. `demo/output/` holds the real result,
  and `DEMO.md` directs the presenter to it. The failure case finished in 61s.
- The intended and insufficient-evidence cases share one run. The gaps occur inside the
  real input rather than in a contrived second input, which is the honest shape of this
  job: competitor pricing pages are routinely silent on the dimension you care about.

## Reusability check — a second, unrelated brief

The same skill, unedited, was run against `demo/input/linear-vs-competitors.md`: a
different category (project tracking, not social media), different companies, and four
different dimensions (free-tier caps, guest access, audit logs, uptime SLA). Nothing in
the skill was changed between runs.

Result: `demo/output/linear-why-us-matrix.md`. 1 advantage, 2 disadvantages, 1 parity,
4 not comparable. Wall time 138s.

The run also hit an **unplanned real-world retrieval failure**: the Atlassian Jira pricing
page returned only its page title with the body truncated, twice. The skill recorded all
five Jira cells as `not retrieved`, marked every Linear-vs-Jira verdict `not comparable`,
and did not substitute a different Atlassian URL or fill the column from prior knowledge
of Jira. This was not a contrived failure case; it is the failure behavior occurring on
its own, in a run that was testing something else.

## Run context

- **Agent:** Claude Code 2.1.250 (Claude Opus 5), headless `claude -p`, live web fetches
- **When:** 2026-08-28, 19:07–19:17 Europe/Bucharest
- **How:** fresh `git clone` of `https://github.com/tpscoutai-gif/GTM-why-us-only`, with
  `demo/output/` emptied before each run so no committed answer was available to copy
- **Not tested in:** Codex. The judged run uses Codex; this skill has only been executed in
  Claude Code. Recorded as a known, accepted risk.
- **Baseline without the skill:** Not run
