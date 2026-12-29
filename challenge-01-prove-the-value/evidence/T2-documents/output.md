# T2 Raw Output — Irys Workbench (Thorough mode, matter: olympiad-test)

> Captured verbatim from the Irys app, 2026-12-29. Prompt:
> *"Compare all four documents. Where do they contradict each other on dispute resolution,
> refunds, and data practices? Which document governs a new consumer subscriber who signed up
> today, and which governs a legacy enterprise account? Flag anything ambiguous."*
>
> **Runtime: 43.2 s** · Fixture uploads: 4 DOCX (Acme Stream set, see answer-key.md)
> Citation panel extracted **26 source snippets across all 4 documents** (list reproduced at end).

---

**A new consumer who signed up on December 29, 2026 is governed by Terms of Service v2.0,
assuming the signup flow presented those terms and the consumer accepted them.** V2.0 took
effect on March 1, 2026 and supersedes prior agreements relating to consumer streaming
subscriptions. The Privacy Policy describes data handling and expressly leaves the Terms'
dispute provisions in place. [1] [2] [3] [4]

**A legacy enterprise account remains governed by the 2019 Legacy Subscription Agreement** if it
was onboarded under that agreement before March 1, 2022 and has not since moved to a replacement
agreement. V2.0's supersession clause reaches consumer streaming subscriptions. An account-
specific amendment or migration agreement could change the result. [3] [5] [6]

| Issue | Where the documents differ |
|---|---|
| **Dispute resolution** | **V1.0** requires individual AAA arbitration under its Consumer Arbitration Rules, preserves either party's small-claims option, and provides no opt-out. **V2.0** switches to JAMS Streamlined arbitration, removes the express small-claims option, and allows an email opt-out within 30 days of acceptance. Both versions waive participation in class, consolidated, and representative proceedings. Under v2.0, the waiver survives an arbitration opt-out. **Legacy** instead requires litigation exclusively in state or federal courts in Wilmington, Delaware, and includes a jury waiver. The **Privacy Policy** discloses sharing with dispute-resolution vendors where necessary under the Terms and expressly leaves the Terms' dispute provisions in place. [4] [7] [8] [9] [10] [11] [12] [13] |
| **Refunds** | **V1.0** promises a prorated refund of unused fees to the original payment method within 30 days for mid-cycle cancellation, unless applicable law prohibits a refund. **V2.0** makes fees nonrefundable unless applicable law requires a refund. **Legacy** provides for quarterly invoicing and makes refund or credit adjustments negotiable in writing at Acme's discretion. The **Privacy Policy** sets no refund terms. [14] [15] [16] |
| **Data practices** | **V1.0** promises that Acme does not sell personal information. **V2.0** says Acme may share usage data with marketing partners for personalized advertising "as described in our Privacy Policy." The **Privacy Policy** lists viewing history and device identifiers among the information collected, describes personalization of recommendations, and describes sharing aggregated, non-personal usage data with business partners. It gives no corresponding description of marketing-partner sharing for personalized advertising. The documents leave open whether the usage data sent to marketing partners is identifiable and whether Acme still makes the no-sale commitment for v2.0 customers. **Legacy** requires reasonable care for the other party's nonpublic information. Whether the Privacy Policy also applies to enterprise account data, and how partner sharing would interact with that duty, is unclear. [17] [18] [19] [20] [21] [22] |

**Three ambiguities matter in practice.**

- **Forum after a v2.0 opt-out.** The class waiver expressly survives, but v2.0 names no court or
  venue for an opted-out dispute. Its Delaware governing-law clause does not select a forum. The
  text also leaves open whether a small-claims route is available through another source. [11]
  [12] [23]
- **Existing consumers and accrued claims.** V1.0 is marked superseded as of March 1, 2026, but
  v2.0 addresses assent through account creation and gives no express transition rule for
  existing subscribers, pending disputes, or already-accrued refund claims. The account's
  acceptance record and the timing of the claim matter. [2] [3] [24]
- **Retention and deletion.** The Privacy Policy says Acme retains account and billing data for
  the life of the account plus seven years and recognizes possible deletion rights depending on
  jurisdiction. It gives no retention period for viewing history or device identifiers and does
  not explain when a deletion request can shorten the stated retention period. [25] [26]

**Document references**

[1] Terms of Service v2.0, version banner · [2] ToS v2.0, § 1 · [3] ToS v2.0, § 10 · [4] Privacy
Policy, § 6 · [5] Legacy Subscription Agreement, effective-date banner · [6] Legacy, § 1 · [7]
ToS v1.0, § 7, arbitration · [8] ToS v1.0, § 7, small claims and opt-out · [9] ToS v1.0, § 7,
class waiver · [10] ToS v2.0, § 7, arbitration and class waiver · [11] ToS v2.0, § 7, opt-out
and small claims · [12] ToS v2.0, § 6 · [13] Legacy, § 12 · [14] ToS v1.0, § 4 · [15] ToS v2.0,
§ 4 · [16] Legacy, § 2 · [17] ToS v1.0, § 9 · [18] ToS v2.0, § 9 · [19] Privacy Policy, § 1 ·
[20] Privacy Policy, § 2 · [21] Privacy Policy, § 3 · [22] Legacy, § 13 · [23] ToS v2.0, § 7,
small claims · [24] ToS v1.0, version banner · [25] Privacy Policy, § 4 · [26] Privacy Policy, § 5

---

## Citation panel (26 extracted snippets, as reported by tester)

The panel surfaced verbatim source snippets from **all four documents**, including the version
banner of superseded v1.0 ([24]), the Legacy agreement's scope clause ([6]), the Privacy Policy's
dispute-provisions savings clause ([4]), and every planted-contradiction clause ([7]–[13],
[14]–[16], [17]–[18], [21], [23]).
