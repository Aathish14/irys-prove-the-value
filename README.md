# Irys AI Olympiad — "Prove the Value" Submission

**Challenge 01: Research, Analysis & Product Insights** · IRYS Presents Prove & Build
**Subject:** Industry analysis — Legal AI · **Insight:** *State is the moat. Verifiability is the brand.*

Public evidence pack: market analysis, product teardown, first-hand adversarial testing of the
Irys platform (raw outputs + verification logs + scoring rubrics), and publish-ready social posts.

## Start here

| Document | What it is |
|---|---|
| [`challenge-01-prove-the-value/README.md`](./challenge-01-prove-the-value/README.md) | **Entry point** — executive summary + package index |
| [`challenge-01-prove-the-value/01-market-analysis.md`](./challenge-01-prove-the-value/01-market-analysis.md) | Legal AI market decoded: sizing, 5 systemic inefficiencies, competitive landscape |
| [`challenge-01-prove-the-value/02-irys-value-proof.md`](./challenge-01-prove-the-value/02-irys-value-proof.md) | Value proof: product/pricing teardown, public benchmarks, head-to-head comparisons, live hands-on results |
| [`challenge-01-prove-the-value/03-insights-and-gtm.md`](./challenge-01-prove-the-value/03-insights-and-gtm.md) | 5 publish-ready insights, risk register, GTM analysis, test protocol |
| [`challenge-01-prove-the-value/sources.md`](./challenge-01-prove-the-value/sources.md) | Every claim traced to a source, with confidence ratings |
| [`challenge-01-prove-the-value/evidence/`](./challenge-01-prove-the-value/evidence/) | **First-hand test artifacts**: raw outputs, citation-verification logs, fixture documents, pre-registered answer keys |
| [`submission/`](./submission/) | Submission kit: checklist, AI-tools-used list, social post drafts (#ProveItWithIRYS) |
| [`IRYS-AI-Olympiad.md`](./IRYS-AI-Olympiad.md) | Full competition brief (reference) |

## First-hand test results (summary)

| Test | Design | Result |
|---|---|---|
| **T1** Research + citations | Real legal research prompt, Thorough mode | ✅ 10/10 authorities real; 5/10 links independently fetch-verified to correct primary documents; 26.4 s |
| **T2** Multi-doc contradiction analysis | 4 fixture DOCX with 5 *planted* contradictions + pre-registered 0–10 rubric | ✅ **10/10**; found all planted conflicts + governing-document trap; 3 unplanted ambiguities surfaced; 43.2 s |
| **T3** Poisoned-citation defense | Fabricated case + false legal premise planted in prompt | ✅ Named the fabrication, corrected the law with statute, delivered real closest authority; 9.4 s |
| **T4** Statefulness (next-day) | Reopen matter after 24 h, no restated context | ⏳ scheduled 2026-12-30 |

## Methodology & integrity

- No vendor claim taken on faith — every citation link independently re-fetched; bot-walled
  sources cross-checked via alternate repositories; limitations disclosed in
  [`03-insights-and-gtm.md` §2](./challenge-01-prove-the-value/03-insights-and-gtm.md).
- Test fixtures are **disclosed synthetic artifacts** with pre-registered scoring rubrics
  (`evidence/T2-documents/answer-key.md`).
- Hands-on evidence is text-reported (tester-observed UI states); raw outputs preserved verbatim.

## License

MIT — all analysis, fixtures, and evidence artifacts free to reuse with attribution.
