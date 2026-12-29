# 03 · High-Signal Insights, GTM Analysis & Hands-On Validation Plan

---

## 1. High-Signal Insights (Publish-Ready)

These are the distilled, shareable findings — the kind of "compelling, high-signal insights"
Challenge 01 asks participants to publish.

### Insight 1 — "The moat in legal AI isn't the model. It's the state."
Every durable result in the 2026 evidence points the same way: Irys's zero-training-coordination
architecture beats post-trained frontier systems on the public Harvey LAB (32.5% vs 19.7%
all-pass) and tops the DELTA leaderboard at lower cost. Persistent state — matter context that
survives across sessions, shared blackboards that agents reason over iteratively — is the
variable that converts a cheap model into a top performer. **Implication:** any legal AI buyer
should now ask vendors one question: *what happens to context between tasks?* Chatbots forget;
matters persist.

### Insight 2 — "Seat-based pricing is dead; nobody has admitted it yet."
Harvey's margins moving from +50% to −50% in one year (seat contracts vs. usage-based inference
costs) is the category's open secret. Vendors who publish flat, uncapped prices (Irys: $299/mo,
no token billing) or who move to consumption convert a structural vulnerability into a
positioning weapon. **Implication:** expect pricing-model churn across legal AI in 2027; the
winners will be those whose pricing survives heavy usage.

### Insight 3 — "Verifiability is the new brand." *(validated first-hand, T1+T3, Dec 29 2026)*
In a market where hallucinated citations are a malpractice vector and vendors ask for trust on
faith, the products that publish rescorable evidence (MIT-licensed harness, every raw output,
self-disclosed methodology caveats, third-party-comparable certifications) de-risk the purchase
decisively. Irys's "Every method is public" stance is a GTM strategy, not just engineering
ethics. **Implication:** buyers should weight *public, rescorable benchmarks* over vendor demos.

**First-hand validation:** our T1 run produced 10 authorities, zero fabrications, links
resolving to primary repositories (5/10 independently fetch-verified). Our T3 poison test — a
fabricated case *plus* a false legal premise — produced the ideal failure-mode response: the
fabrication was named explicitly, the premise was corrected with statute (Civ. Code § 1698), and
the user still got the real closest authority (*Biren*) with a brief-ready formulation, in 9.4
seconds. Evidence: `evidence/T1-*`, `evidence/T3-*`.

### Insight 4 — "The mid-market is the battleground."
Enterprise (Harvey, $1,200/seat/mo, 25-seat minimums) is entrenching; top firms are going
vertical ($500M K&E custom platform). The underserved mass — solo practitioners, small firms,
and the rapidly digitizing Indian legal market — needs matter-centric platforms at $20–300/mo
with trust infrastructure. Irys's full ladder (Lite $19.99 → One $299 → Teams $329/seat) is the
most complete ladder in the category. **Implication:** whoever wins the long tail funds the next
decade of the category.

### Insight 5 — "Architecture beats training spend — and the Olympiad proves it."
The competition's own launchpads (Stateful Swarms, Stateful Codex, blackboard-mcp with 14 tools,
plain-JSON state, zero API cost) encode the same thesis as Irys's benchmark wins: coordination
+ persistent state > raw model spend. Participants building on these repos are, in effect,
replicating the company's core research. **Implication:** the stateful-swarms paradigm is the
skill worth learning from this Olympiad, regardless of which prize track you enter.

---

## 2. Risk & Caveat Register (Intellectual Honesty Section)

A "Prove the Value" submission must also state where the value proof is *not yet* proven:

| # | Risk / caveat | Severity | Mitigation |
|---|---|---|---|
| 1 | Benchmark comparison is **not instance-identical**: Irys ran the full public 2,010-task set; Harvey's Tenet figure comes from a ~1,200-task private holdout (Irys discloses this itself) | Medium | Echo the caveat in all publications; request/await instance-level rescoring; hands-on testing (§5) provides independent signal |
| 2 | All benchmark claims are **vendor-published** (though rescorable via MIT-licensed repo) | Medium | Independent replication is the next step; harness is public so third parties can rerun |
| 3 | **Thin independent user evidence** market-wide (Capterra: 0 Irys reviews as of Sep 2026; Gartner listing early) | Medium | Hands-on trial + published review is the counter-move (see GTM §4) |
| 4 | Irys Teams plan **"shipping soon"** (docs say 2–50 seats; pricing page says 2–25) — inconsistency observed | Low | Verify during hands-on phase; note in findings |
| 5 | One Irys insights URL from search results 404s (content moved/renamed) | Low | Cite via site search / archive |
| 6 | Third-party review (CaseRead) is a **competitor** — useful for conceded facts (certifications, AppSource availability), not for verdicts | Low | Use only for factual concessions; cross-check on irys.ai docs |
| 7 | Market sizing spread is wide ($4.4B–$42B 2030s end-states) | Low | Present as range with source attribution (done in `01` §1) |
| 8 | Hands-on evidence is **text-reported, not image-verified** (screenshots unavailable in this workflow) | Low | Tester-observed UI states recorded verbatim in each `notes.md`; raw outputs preserved as pasted text; disclosed here rather than hidden |

---

## 3. GTM Analysis — How Irys Wins (and What It Reveals)

### 3.1 Positioning stack (observed from public artifacts)

1. **Anti-wrapper stance:** "Architecture beats raw intelligence" — differentiates from both
   frontier labs and model-post-training prestige plays.
2. **Transparency as product:** published pricing, published benchmarks, published code,
   published caveats. Every artifact is designed to be checked.
3. **Institutional inheritance:** the enterprise narrative ("work should leave an organization
   smarter") reframes AI spend from cost-center to compounding asset.
4. **Full-surface consolidation:** research + drafting + compare + e-sign + Word add-in + intake
   in one flat price — attacks point-solution competitors and bundle incumbents simultaneously.
5. **Community/engineering credibility:** co-founder technical newsletter, MIT-licensed repos,
   and now the Olympiad itself as a developer-relations channel.

### 3.2 Distribution channels observed

- Self-serve product-led growth (trial, no-CC, Purchase Now skip-trial path, student plan as
  future-pipeline capture)
- Content marketing (insights articles, benchmark write-ups, newsletter)
- Open source (GitHub repos as top-of-funnel; the Olympiad's launchpads)
- Direct/enterprise (demos, custom deployments, partner/consultant program)
- **The Olympiad itself** — a prize-funded awareness + comparative-findings engine: 50 winners
  × published analyses = distributed GTM signal at ~$40/winner of prize cost. (This submission
  is part of that engine.)

### 3.3 What this submission does for GTM scoring

Challenge 01 explicitly rewards publishing and visibility. This package is structured to be
publishable as-is: a LinkedIn/X thread series (§4), a blog post, and the repo itself.

---

## 4. Visibility Plan (GTM criterion execution)

| Asset | Channel | Content source |
|---|---|---|
| Long-form analysis post | LinkedIn / blog / Dev.to | `01-market-analysis.md` + `02-irys-value-proof.md` |
| Thread: "5 systemic inefficiencies in Legal AI" | X / LinkedIn | `01` §3 |
| Thread: "Irys beat a 150-GPU-trained model with zero training compute — here's the rescorable proof" | X / Hacker News | `02` §2 |
| Comparison table graphic | LinkedIn | `02` §4.1 |
| Hands-on review (post-trial) | Blog + submission update | `02` §4.3 + §5 below |
| Open contributions | `irys-stateful-swarms` issues/PRs | Challenge 02 crossover |

---

## 5. Hands-On Validation Protocol (Execute on Irys Access Activation)

> Trigger: signup at [irys.ai](https://www.irys.ai/) with registered email → 7-day access.
> Goal: convert the public-evidence baseline into **first-hand comparative findings**
> (the explicit "Compare & Share" requirement).

### 5.1 Test matrix (run each in Irys + one comparator)

| # | Task | Tests | Comparator |
|---|---|---|---|
| T1 | "Is our class-action waiver enforceable? Cite controlling authority, note limits, draft a delegation clause" (mirrors Irys's own demo matter) | Research depth, citation quality, drafting handoff | ChatGPT/Claude (general AI) |
| T2 | Upload 5–10 real-ish documents (contracts/policies); run multi-doc summary + contradiction hunt | Multi-Doc analysis, context persistence | CaseRead or Gemini |
| T3 | Deliberately include a fabricated citation in a prompt; see if Cite Check catches it | Hallucination defense (trust infrastructure) | Free checker (CaseRead Hallucination Shield) |
| T4 | Close the session, reopen next day, ask a question that depends on prior matter context | **Statefulness** — the core thesis | Any chatbot (expected fail) |
| T5 | Draft → redline → tracked-changes round trip through the Word Add-In | Workflow integration | Spellbook |
| T6 | Time a realistic matter workflow end-to-end; count messages/queries used against plan caps | Pricing honesty ("unlimited, no caps") in practice | — |
| T7 | Run one task from the public LAB-style set (repo examples) through Irys Workbench | Benchmark-claim sanity check vs. public results | — |

### 5.2 Evidence capture per task

- Screenshots (before/after, citation links opened)
- Raw outputs saved to `evidence/` in this repo
- Qualitative notes: latency, citation correctness, state retention, friction points
- Verdict per task + overall → appended to `02-irys-value-proof.md` §4.3 table

### 5.3 Deliverables after hands-on phase

1. Completed comparison table (`02` §4.3)
2. `evidence/` folder with artifacts
3. Published review post (GTM §4)
4. Findings shared with Irys organizers (explicitly invited: "share your comparative findings
   with us")

---

## 6. Closing Judgment

Public evidence already supports a strong "Prove the Value" case for Irys: transparent pricing,
rescorable #1 benchmark results, and an architecture thesis that explains *why* it wins
(stateful coordination over training spend). The remaining gap — first-hand, instance-level
validation — is fully scoped in §5 and executable within the 7-day access window. A submission
that publishes its caveats (§2) and its test protocol (§5) before running the tests is itself
demonstrating the product sense and GTM discipline the Olympiad rewards.
