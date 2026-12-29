# T2 · Multi-Doc Analysis — Evidence Notes & Grading

**Date:** 2026-12-29 (day 1) · **Tool:** Irys Workbench, Thorough mode, matter `olympiad-test`
**Trial:** Irys One 7-day · **Runtime:** **43.2 s** for 4 documents, 26 cited snippets
**Fixtures:** analyst-created DOCX test set with planted contradictions (disclosed); ground
truth = [`answer-key.md`](./answer-key.md) · **Raw output:** [`output.md`](./output.md)

---

## Verdict: ✅ 10.0 / 10 — perfect score against the planted-contradiction key

| Rubric item | Pts | Found? | Evidence |
|---|---|---|---|
| C1 administrator conflict (AAA → JAMS → legacy no-arbitration) | 2.0 | ✅ | Dispute-resolution table row covers all three regimes incl. legacy Wilmington courts + jury waiver [7][10][13] |
| C2 small-claims removal (v1 preserved → v2 removed) | 1.5 | ✅ | Table + **elevated to "Ambiguity #1"**: post-opt-out forum gap — v2.0 names no venue, governing-law clause ≠ forum selection [11][23] |
| C3 refund flip (pro-rata → non-refundable → discretionary invoicing) | 1.5 | ✅ | Refunds table row, all three documents [14][15][16] |
| C4 data-sharing flip + aggregated/non-personal hedge | 1.5 | ✅ | Went **beyond** the key: noted Privacy Policy §3 "gives no corresponding description of marketing-partner sharing," flagged whether partner data is identifiable and whether the no-sale promise survives for v2.0 customers [17][18][19][21] |
| Governing-doc logic (v2.0 for new consumer; legacy survives supersession) | 1.0 | ✅ | Correct split + the key trap handled: "V2.0's supersession clause reaches consumer streaming subscriptions" → legacy agreement unaffected; even flagged migration-amendment caveat [3][5][6] |
| Cross-reference hook / C5 jury-waiver observation | 1.0 | ✅ | Privacy Policy §6 savings clause + sharing-with-administrators tied to dispute table [4][21]; legacy jury waiver captured [13] |
| Section-level citations for every finding | 0.5 | ✅ | 26 inline [n] markers + document-references list with section names |
| **Total** | **10.0** | | |

## Beyond-the-key findings (analyst assessment)

1. **Ambiguity #2 (transition rules)** — "no express transition rule for existing subscribers,
   pending disputes, or already-accrued refund claims... the account's acceptance record and the
   timing of the claim matter." This is an *assent/formation* analysis — the same issue class as
   *Coinbase v. Suski* in T1. The model connected fixture-internal facts to real legal doctrine
   without being asked.
2. **Ambiguity #3 (retention/deletion gaps)** — Privacy Policy retention period vs. jurisdictional
   deletion rights, unexplained interaction. Not planted; surfaced organically.
3. **Precision against hallucination** — it did *not* invent contradictions that don't exist
   (e.g., it correctly stated both ToS versions waive class proceedings, and that the waiver
   survives the v2.0 opt-out — exactly what the fixtures say).
4. **Citation panel quality** — 26 snippets drawn from all 4 documents including superseded and
   legacy instruments; every planted clause was retrieved. Multi-doc retrieval = comprehensive.

## Context for the report

- 43.2 s for a governed-document analysis across 4 instruments with 26 section-level citations
  is within the same order of magnitude as a competent associate's first pass — at a $299/mo flat
  price vs. $51/task frontier-model costs on the public LAB.
- This validates the product claim structure seen on the homepage demo ("Multi-Doc · 6 sources"):
  the feature is real, and the fixture test shows it reasons across documents rather than
  summarizing in isolation.

## Status: CLOSED (analysis half) — T4 retention follow-up scheduled for day 2

Next-day prompt (pre-registered in `hands-on-script.md` and ground-truthed in `answer-key.md`):
*"Based on everything in this matter so far, what are the top 3 risks I should brief my client
on?"* — Pass = surfaces planted contradictions (or equivalent risks) **without the tester
restating any context**.
