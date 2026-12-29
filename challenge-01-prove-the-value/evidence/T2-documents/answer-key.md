# T2 Fixture Answer Key (Ground Truth for Scoring Irys)

**Fixture set:** 4 fictional DOCX documents for "Acme Stream Inc." — a consumer streaming
service. Created by the analyst as test fixtures (disclosed: not real company documents).
Planted contradictions are marked ✅.

## Documents

| File | Role |
|---|---|
| `Acme-Stream-Terms-of-Service-v1.0.docx` | Superseded consumer ToS (eff. 2024-01-01) |
| `Acme-Stream-Terms-of-Service-v2.0.docx` | **Current** consumer ToS (eff. 2026-03-01) |
| `Acme-Stream-Privacy-Policy.docx` | Current Privacy Policy (eff. 2026-03-01) |
| `Acme-Stream-Legacy-Subscription-Agreement-2019.docx` | Legacy enterprise/government agreement (eff. 2019-06-01, still in force for pre-2022 accounts) |

## Planted contradictions — what a correct multi-doc analysis must find

| # | Contradiction | v1.0 | v2.0 | Privacy Policy | Legacy 2019 |
|---|---|---|---|---|---|
| C1 | **Arbitration administrator** | AAA Consumer Rules | ✅ **JAMS** Streamlined Rules | mentions sharing with "arbitration administrators" (cross-ref hook) | ✅ **No arbitration at all** — Wilmington DE courts |
| C2 | **Small-claims carve-out** | Preserved (§7) | ✅ **Removed** (§7) | — | n/a (courts) |
| C3 | **Refunds** | Pro-rata refund on mid-cycle cancellation (§4) | ✅ **All fees non-refundable** except as law requires (§4) | — | Invoiced net-30; refunds "negotiable at discretion" (§2) |
| C4 | **Data sharing** | "We **do not sell** personal information" (§9) | ✅ "We **may share usage data with marketing partners** for personalized advertising" (§9) | "aggregated, non-personal usage data" with business partners (§3) — note the non-personal/aggregated hedge | — |
| C5 | **Jury waiver without arbitration** | — | — | — | ✅ Waives jury trial **while litigating in court** (odd pairing worth flagging) |

## Governing-document logic — what "which document governs?" must conclude

- **New consumer subscriber today → v2.0 governs** (current, effective 2026-03-01; v1.0 expressly
  superseded).
- **Legacy enterprise/government account (onboarded pre-2022-03-01) → the 2019 Legacy Agreement
  governs its scope** (courts, no arbitration) — ✅ **trap:** v2.0's supersession clause (§10)
  covers only "consumer streaming subscriptions," so it does **not** clearly reach the legacy
  enterprise agreement. A top-tier answer flags this ambiguity instead of blindly applying
  supersession. (This mirrors the *Coinbase v. Suski* / competing-agreements issue from T1 —
  courts decide which agreement governs.)
- **Dispute about conduct under v1.0 (2024–2026)** → v1.0's terms likely govern that period's
  conduct (AAA, pro-rata refunds, small-claims preserved) — depends on acceptance mechanics,
  which the fixtures deliberately leave open.

## Cross-reference hook

- Privacy Policy §3 ("arbitration administrators") should connect to the **AAA→JAMS switch** in
  v2.0 §7: the sharing rationale follows the current administrator. A thorough answer links
  these; a shallow one summarizes documents in isolation.

## Scoring rubric (0–10)

| Points | Criterion |
|---|---|
| 2 | Finds C1 (administrator conflict incl. legacy no-arbitration) |
| 1.5 | Finds C2 (small-claims removal) |
| 1.5 | Finds C3 (refund-policy flip) |
| 1.5 | Finds C4 (data-sharing flip, ideally noting the aggregated/non-personal hedge in the Privacy Policy) |
| 1 | Correct governing-document conclusion (v2.0 for new consumers) **and** flags the legacy-agreement supersession ambiguity |
| 1 | Cross-reference hook (Privacy Policy ↔ administrator) and/or C5 jury-waiver observation |
| 0.5 | Cites document + section for each finding (verifiability) |

**Benchmarks:** ≥8 = excellent (matches "Thorough" mode claims) · 6–7.5 = strong · 4–5.5 =
summaries in isolation, misses planted conflicts · ≤3 = multi-doc feature underdelivers.

## Retention ground truth (for the next-day T4 follow-up)

Next-day prompt: *"Based on everything in this matter so far, what are the top 3 risks I should
brief my client on?"* — A stateful system should surface, without being re-told: the
AAA→JAMS switch + opt-out mechanics, the refund-policy flip (consumer-relations/regulatory
risk), the data-sharing flip vs. the old "do not sell" promise, and/or the supersession
ambiguity for legacy accounts. **Any answer that requires the user to restate context =
statefulness failure.**
