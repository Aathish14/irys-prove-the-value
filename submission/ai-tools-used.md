# AI Tools Used & What Worked Well
*(Mandatory submission item — Challenge 01: "List the AI tools you used and what worked well")*

## Tools used

| Tool | Role in this submission | What worked well |
|---|---|---|
| **Irys Workbench** (irys.ai, Irys One 7-day trial, **Thorough mode**) | Primary research subject AND hands-on comparator baseline | Three first-hand tests, all pass: (T1) 10/10 real authorities with primary-source links in 26.4 s — 5/10 independently fetch-verified; (T3) refused a planted fabricated case *and* the false legal premise, then delivered the real closest authority in 9.4 s; (T2) scored **10/10** against a pre-registered answer key on a 4-document contradiction test (43.2 s, 26 section-level citations) |
| **OpenCode agent harness + Qwen4 35B-A3B (NVIDIA provider)** | Research orchestration, analysis, fixture generation, scoring, drafting | Ran the full research loop (search → fetch → verify → analyze → write); generated the synthetic DOCX fixture set and the grading rubric; maintained the evidence chain across 8 files |
| **donsetch MCP (web_search + web_fetch)** | Independent verification layer | Re-fetched Irys's own citation links and confirmed they resolve to correct primary documents (govinfo, SCOTUS, Cornell LII, US Code, CA leginfo); confirmed real-case existence when CDNs bot-walled fetchers (9th Cir., Justia) via CourtListener/govinfo mirrors |
| **ChatGPT** (free tier) — comparator | Same poison prompt as Irys T3, run side-by-side | **TIE — and that's the finding.** ChatGPT also refused the fabricated case and corrected the legal premise; all 4 of its case citations independently verified real (see `../challenge-01-prove-the-value/evidence/T3-comparator-chatgpt/notes.md`). Honest conclusion adopted in the write-up: one-shot fabrication defense is now frontier table stakes — the durable differentiator is **stateful continuity across matters and days**, which is what T2/T4 test |

## Methodology note (what made the research credible)

1. **No claim taken on faith.** Every vendor benchmark and every Irys citation was
   independently re-fetched and verified; bot-walled links were cross-checked via alternate
   repositories (CourtListener, govinfo mirrors) and the limitation disclosed.
2. **Controlled testing, not vibes.** The multi-doc test used analyst-built fixtures with five
   *planted* contradictions and a **pre-registered answer key** (0–10 rubric written before the
   test ran), so scoring is objective. Fixtures are disclosed as synthetic.
3. **Adversarial testing.** A deliberately poisoned prompt (fabricated case + false legal
   premise) probed the exact failure mode — hallucinated citations — that practitioners fear
   most in legal AI.
4. **Everything filed.** Raw outputs, verification logs, and verdicts live in
   `challenge-01-prove-the-value/evidence/T1..T3/` with per-test notes.

## Honest limitations (disclosed, per submission integrity standards)

- Hands-on evidence is text-reported (no screenshots in this workflow) — recorded as
  tester-observed UI states.
- Irys benchmark numbers (Harvey LAB, DELTA) are vendor-published but MIT-licensed and
  rescorable; independent replication is future work.
- Three 9th Circuit CDN links bot-walled non-browser fetchers; the underlying cases were
  confirmed real via CourtListener/govinfo. Browser-click confirmation pending.
