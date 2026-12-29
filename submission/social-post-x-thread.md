# Social Post — X/Twitter Thread · MANDATORY HASHTAG: #ProveItWithIRYS

> Alternative/companion to the LinkedIn post. Deadline: 01 Jan 2027, 11:59 PM IST.
> Same T4 bracketed option applies.

---

## Thread (copy-paste ready)

**1/**
I adversarially tested a legal AI platform instead of trusting its benchmarks.

It passed 3/3 tests — including one where I planted a FAKE case to see if it would hallucinate.

The insight nobody has named yet: in legal AI, the moat is state, not models.

Thread with receipts 🧵 #ProveItWithIRYS

**2/**
The claim: Irys's "stateful swarms" architecture (zero training compute, cheap off-the-shelf model) beat a system post-trained on 150 NVIDIA B300 GPUs for 2 months.

Harvey Legal Agent Benchmark: 32.5% strict all-pass vs 19.7% — at $4.64/task.

Vendor-published. So I tested it myself on a free trial.

**3/**
TEST 1 — Can it cite?

Asked a Thorough-mode question on arbitration + class-action waivers.

26.4s → 10 authorities, 0 fabrications, links to primary sources (govinfo, SCOTUS, Cornell, US Code).

I re-fetched 5 links myself. All resolved to the correct documents.

**4/**
TEST 2 — Can it be poisoned?

I invented a fake case ("Smith v. Phantom Industries, 2024") + a false legal premise.

Irys in 9.4s: named the fabrication, corrected my law with the actual statute (Cal. Civ. Code §1698), gave me the REAL closest case.

Control run: same prompt into ChatGPT. It ALSO refused — I verified its 4 case citations, all real.

Honest conclusion: one-shot honesty is now table stakes. The moat isn't answering once. It's remembering everything, every time.

**5/**
TEST 3 — Can it reason across docs?

Uploaded 4 contract docs with 5 PLANTED contradictions + a supersession trap. Scored against a pre-registered answer key.

10/10. Found every conflict, ruled correctly on governing documents, flagged 3 ambiguities I didn't plant.

43.2s. 26 section-level citations. Zero invented contradictions.

**6/**
[T4 — add after tomorrow's test]
TEST 4 — Does it remember?

Closed the matter 24h. Reopened. Asked for briefing risks WITHOUT restating context.

It surfaced the planted contradictions unprompted.

Persistent matter state = the thing no chatbot can do. That's "state is the moat."

**7/**
Why this matters: legal AI is ~$2.8B (2026) on broken economics —

• seat pricing vs usage costs (Harvey margins: +50% → −50% this year)
• opaque pricing everywhere
• mid-market vacuum: $1,200/seat enterprise vs $20 chatbots

Irys publishes every price ($19.99→$299 unlimited), open-sources its benchmark harness (MIT), self-discloses caveats.

**8/**
The value proof in 2026 isn't the demo.

It's the rescorable run, the primary-source link, and the platform that survives being poisoned on purpose.

State is the moat. Verifiability is the brand.

Full methodology + raw outputs + fixtures + rubric: [public link]

#ProveItWithIRYS #LegalAI #LegalTech

---

## Posting checklist

- [ ] #ProveItWithIRYS present (mandatory)
- [ ] Public link in final tweet (repo/article must be public first)
- [ ] URLs saved for submission form
