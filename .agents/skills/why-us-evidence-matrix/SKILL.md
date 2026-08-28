---
name: why-us-evidence-matrix
description: Builds a competitive "why us" matrix from a product page and named competitor pages, where every cell carries a quote, source URL, retrieval date, and confidence, and unstated claims are marked rather than inferred. Use when a marketer or founder asks how their product compares to named competitors, or needs sourced battlecard or positioning evidence.
---

# Why-us evidence matrix

## Input

A brief file naming one subject product URL, one or more competitor URLs, and the
comparison dimensions. The prompt names the file. If the file is missing, or names
fewer than one competitor, say so and stop. Never substitute a competitor of your own
choosing.

## Steps

1. Read the brief. List the subject URL, competitor URLs, and dimensions.
2. Fetch each URL. Record the URL and the retrieval date for each fetch. If a fetch
   fails or returns no readable content, record it as `not retrieved` with the reason
   and continue with the others.
3. For each dimension and each product, find the wording on that page that states it.
   Record the cell as `quote / source URL / retrieved date / confidence`.
   - `high` — the page states it in a direct, unambiguous sentence.
   - `medium` — the page states it, but scoped by a plan, footnote, or qualifier.
   - `low` — the page implies it without stating it.
   - If the page does not state it, write `not stated on the page` and no confidence.
     Do not consult memory, prior knowledge, or any other page to fill the gap.
4. Judge advantage only where the subject and at least one competitor both have a
   stated cell. Label each `advantage`, `parity`, `disadvantage`, or
   `not comparable — evidence missing on one side`.
5. Write the matrix to the output path the prompt names, containing: the dimension
   table, the advantage column, a "What I could not verify" section listing every
   `not stated` and `not retrieved` cell, and the retrieval date of every source.
6. Print the output path and the advantage summary line.

## Rules

- Every claim in the output must be traceable to a quote from a fetched page. A claim
  with no quote does not go in the matrix.
- Never infer a competitor's capability from its absence, its pricing tier names, or
  general knowledge of the product. Absence of evidence is recorded, not resolved.
- Never state an advantage where the competitor's cell is `not stated` or
  `not retrieved`. That is `not comparable`, always.
- Prices and plan contents change. Every price cell carries its retrieval date, and the
  output says the matrix is accurate only as of those dates.
- Do not describe committed or cached content as freshly fetched.
- This is positioning evidence, not competitor claims to publish. Do not write ad copy,
  comparison-page copy, or anything addressed to a competitor's customers.

## Done when

The output file exists, every stated cell has a quote and a source URL and a retrieval
date, every unstated cell is listed under "What I could not verify", and no advantage is
claimed against a missing cell.
