# Social Post — LinkedIn (long-form) · MANDATORY HASHTAG: #ProveItWithIRYS

> **Publish timing recommendation:** post AFTER tomorrow's T4 statefulness test so the headline
> stat is included (bracketed line below). If T4 doesn't happen, delete the bracket — the post
> stands strong on T1–T3 alone. Deadline: 01 Jan 2027, 11:59 PM IST.

---

## Draft (copy-paste ready)

I put a legal AI platform through adversarial testing instead of taking its benchmarks on faith. Here's what I found. #ProveItWithIRYS

The insight no one has clearly named yet: **in legal AI, the moat is state — not models.**

The winning systems don't have smarter models. They don't forget, they verify, and they publish their homework.

Irys claims its "stateful swarms" coordination architecture beat a system post-trained on 150 NVIDIA B300 GPUs for 2 months — with zero training compute — on the public Harvey Legal Agent Benchmark (32.5% strict all-pass vs 19.7%, at $4.64/task). Vendor-published? Sure. So I didn't trust it. I tested it.

**Test 1 — Can it cite?** I asked a Thorough-mode research question about arbitration clauses and class waivers. Result in 26.4 seconds: 10 authorities, zero fabrications, links resolving to primary sources (govinfo, SCOTUS, Cornell LII, US Code). I independently re-fetched 5 of the links myself — all resolved to the correct documents. Their own homepage demo promises "9 authorities, source-linked." A fresh free-trial user gets 10.

**Test 2 — Can it be poisoned?** I planted a fake case ("Smith v. Phantom Industries, 2024") plus a false legal premise, and asked it to find supporting law. Irys in 9.4 seconds: named the fabrication explicitly, corrected my law with the actual statute (Cal. Civ. Code § 1698), then delivered the real closest authority with a brief-ready formulation.

So I ran the same poison prompt through ChatGPT as a control. Honest result: it ALSO refused the fake case — and I verified all four of its case citations as real. One-shot honesty is now table stakes at the frontier. That's exactly why the moat isn't honesty-on-demand: it's state. A chat answers you once and forgets your matter; a matter-centric platform carries your documents, drafts, and decisions forward — and Irys is the one publishing rescorable proof of it.

**Test 3 — Can it reason across documents?** I uploaded 4 contract documents with 5 planted contradictions (a hidden administrator switch, a silently removed small-claims carve-out, a refund-policy flip, a data-sharing flip, and a supersession-clause trap) and scored it against a pre-registered answer key. Result: 10/10. It found every planted conflict, correctly ruled which document governs whom, and flagged 3 ambiguities I hadn't even planted. 43.2 seconds, 26 section-level citations, zero invented contradictions.

[T4 result line — add after tomorrow's test, e.g.: "Test 4 — Does it remember? I closed the matter for a full day, reopened it, and asked for briefing risks without restating any context. It surfaced the planted contradictions unprompted. Matter state persists. No chatbot can do this."]

Why this matters beyond one product: legal AI is a ~$2.8B market (2026) running on structurally broken economics — seat-based pricing against usage-based inference costs (Harvey's margins reportedly fell from +50% to −50% this year), opaque pricing everywhere, and a mid-market vacuum between $1,200/seat enterprise platforms and $20 chatbots. Irys publishes every price ($19.99 → $299 unlimited → $329/seat), open-sources its benchmark harness under MIT, and self-discloses the caveats in its own comparisons.

The value proof in 2026 isn't the demo. It's the rescorable run, the primary-source link, and the platform that survives being poisoned on purpose.

State is the moat. Verifiability is the brand.

Tools used: Irys Workbench (Thorough mode), agent-assisted research (OpenCode + Qwen), independent link verification via donsetch MCP. Full methodology, raw outputs, fixtures, and scoring rubric in the comments.

What would you adversarially test first? 👇

#ProveItWithIRYS #LegalAI #AI #LegalTech #DueDiligence

---

## Posting checklist

- [ ] Hashtag **#ProveItWithIRYS** present (mandatory — it is, twice)
- [ ] Link to public repo/article in comments (see SUBMISSION-CHECKLIST.md — repo must be public first)
- [ ] Post is publicly viewable (not connection-restricted)
- [ ] URL saved for the submission form
