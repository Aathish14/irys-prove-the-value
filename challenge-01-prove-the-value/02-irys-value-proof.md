# 02 · The Value Proof — Irys Teardown & Head-to-Head Comparison

> The core Challenge 01 deliverable: *test the provided Irys interface alongside other AI tools
> and share comparative findings.* This document establishes the **public-evidence baseline**;
> the hands-on validation protocol lives in [`03-insights-and-gtm.md`](./03-insights-and-gtm.md) §5.

---

## 1. What Irys Is (Product Teardown)

**Irys** (irys.ai) — legal AI & enterprise workflow platform, legal entity **Iqidis, Inc.**,
rebranded from Iqidis in **March 2026** (team, platform, certifications carried over unchanged).
Positions itself as *"AI built around your work"* — trusted by **300+ legal teams worldwide**
(self-reported). One platform, two consumption modes:

| Mode | For | Model |
|---|---|---|
| **The Irys app** | Solo attorneys, small/mid firms, legal teams | Self-serve, published pricing, 7-day free trial (no credit card) |
| **Custom deployments** | Enterprises needing Irys wired into own systems/controls | Your cloud/VPC/on-prem; priced to agreed scope; no minimum company size |

### Product surface (Irys One includes all of it)

- **Workbench** — agentic chat surface with Standard & Thorough research modes; research +
  drafting; **citation checking (Cite Check)** against federal and state opinions
- **Drafting Assistant** — AI redlining, version tracking; document Compare; **Multi-Doc
  Analysis** (up to 50 documents)
- **Matter-centric workflow** — persistent context across every session (the "stateful" core),
  matter store, firm knowledge graph
- **Intake** — automated legal triage; **My Desk** — notes, skills, prompts; templates with
  dynamic fields
- **Sign** — built-in e-signature (send/track/file executed agreements back to the matter)
- **Word Add-In** — on Microsoft AppSource (desktop + web), AI edits land as tracked changes
- **Integrations** — Gmail, Outlook, Google Drive/Docs/Sheets, OneDrive, Dropbox, Slack, Clio,
  calendars; **iManage & NetDocuments connectors coming**
- **Trust stack** — privilege-aware workflow with audit logging; SOC 2 Type II, ISO 27001,
  HIPAA (per third-party review); "logical tenant isolation," data never pooled

### Pricing ladder (fully published — the differentiator)

| Plan | Price | Limits | Role |
|---|---|---|---|
| **Free** | $0 | 3 AI messages/day, 25 MB | Taste |
| **Irys Lite** | **$19.99/mo** | 12 msgs/day, 175 MB (~35 docs), unlimited cases/workflows | Evaluation on-ramp |
| **Irys Student** | $19.99/mo | 24 msgs/day, 250 MB (~50 docs) | Law students (select at signup) |
| **Irys One** | **$299/mo** (annual $3,049, −15%) | **Unlimited** matters, documents, queries; **no token billing, no usage caps, no gated features** | Hero plan — practicing attorneys |
| **Irys Teams** | $329/seat/mo | 2–25 seats (docs say 2–50; "shipping soon") | Shared workspaces, playbooks, RBAC, admin |
| **Enterprise / Custom** | Scoped | 25+ seats | SSO/SAML/SCIM, white-label, dedicated CSM, MSA/DPA package |

---

## 2. The Performance Evidence (Public, Rescorable)

Irys publishes its methodology — **"Every method is public"** — under MIT licence at
[github.com/dl1683](https://github.com/dl1683) (`irys-stateful-swarms`: harness, full run,
every raw output).

### 2.1 Harvey Legal Agent Benchmark (LAB) v1.0 — full public set

**Run parameters:** 2,010 tasks · 27 practice areas · includes 250 firm-knowledge tasks over a
shared 9,288-document DMS · every task starts from **empty state** (no cross-task learning) ·
**no fine-tuning, no custom training data, no domain-specific scaffolding** · model: Gemini 3.7
Flash (no thinking) + stateful-swarms coordination architecture.

| Metric | Result |
|---|---|
| **Strict all-pass** (every rubric criterion must pass) | **654 / 2,010 = 32.5% — #1 of all systems** |
| Criteria macro average | 91.44% |
| Tasks at ≥95% of criteria | 62.7% |
| Cost per task | **$4.64** (total run: $9,317) |

**Leaderboard context (all-pass rate):**

| System | LAB All-Pass | Est. Cost/Task |
|---|---|---|
| **irys (Gemini 3.7 Flash, no thinking)** | **32.5%** | **$4.64** |
| Muse Spark 1.1 | 20.0% | ~$0.50 |
| Harvey Tenet (Kimi K3 + RL post-training) | 19.7% | ~$8 |
| Grok 4.5 | 12.9% | ~$1 |
| Fable 5 | 11.5% | ~$102 |
| Kimi K3 (base) | 10.8% | ~$8 |
| DeepSeek V4 Flash | 8.3% | ~$0.40 |
| Opus 4.7 | 7.1% | ~$51 |
| Opus 5 | 6.7% | ~$51 |
| GPT-5.6 Sol | 2.5% | ~$12 |

**Headline claims (Irys-published):** 65% higher all-pass than Harvey's own Tenet; **62× the
intelligence per dollar of Fable 5**, 50× of Opus 4.7, 2.8× of Tenet; beats a model post-trained
on **150 NVIDIA B300 GPUs for 2 months** with **zero training compute**.

**Disclosed caveat (Irys's own honesty note):** Harvey reports its agent on a private held-out
split (~1,200 tasks); Irys ran the full public 2,010-task set. Comparison is within the same
benchmark family, **not identical task instances**. → This kind of self-disclosed caveat is
itself a trust signal and should be echoed in any publication of these numbers.

### 2.2 DELTA Dutch Legal Research Benchmark

| Metric | Result |
|---|---|
| Criteria score (official GPT-5.6 Sol judge) | **78.8% — #1 on leaderboard** (Opus 5: 77.6%, Fable 5.1: 75.7%) |
| Citation accuracy | **86.3%** — "iterative blackboard reasoning builds deeper source coverage than any system on the leaderboard" |
| Cost/task | **$0.876** — cheaper than Opus 5 ($1.07) and Fable 5.1 ($1.76) |

### 2.3 Why this matters for "Prove the Value"

1. **Rescorability:** MIT-licensed harness + every raw output means anyone can independently
   verify. In a market where vendors ask for trust on faith, *public rescorability is the
   strongest possible value proof.*
2. **Architecture > training spend:** the 32.5% vs 19.7% delta was achieved with zero training
   compute via **stateful swarms** (shared blackboard state, multi-agent coordination,
   iterative reasoning). This is the same paradigm the Olympiad's launchpads
   (`irys-stateful-swarms`, `stateful-codex`) ask participants to explore — the competition and
   the product thesis are the same thesis.
3. **Cost collapse:** $4.64/task (or $0.876 on DELTA) moves agentic legal AI from
   enterprise-only economics to viable solo/small-firm economics — directly addressing market
   inefficiency #4 (mid-market vacuum, see `01-market-analysis.md` §3.4).

---

## 3. Third-Party Corroboration

- **CaseRead.ai review (Oct 20, 2026)** — a competitor's own comparison page, which adds
  credibility because CaseRead profits from downplaying Irys yet concedes: *"Irys One is a
  capable all-in-one legal AI platform"*; picks for Irys = audit reports (SOC 2 Type II, ISO
  27001) + Word add-in available on AppSource **today**. Notes independent user reviews are
  thin market-wide (Capterra: zero Irys reviews as of Sep 2026).
- **Reddit r/legaltech** threads recommend Irys for smaller transactional firms and litigation
  doc organization ("purpose built for litigation").
- **Gartner Peer Insights** lists Irys (Iqidis, Inc.) with 2 indexes — early-stage review
  presence.
- **Irys insights content** — published engineering writing (e.g., "Stateful Swarms make AI
  100× more intelligent per dollar"; "How to Make Legal AI Truthworthy" by Sabih, co-founder/CEO
  & former BigLaw litigator, and Christian, head of product) + co-founder Devansh's technical
  newsletter *Artificial Intelligence Made Simple* ("How to Teach LLMs to Reason for 50 Cents",
  "Reasoning Models Are a Dead End", "AI is Hitting a Measurement Wall").

---

## 4. Head-to-Head: Irys vs. Other AI Tools

*(Challenge 01 "Compare & Share" requirement — public-evidence baseline; hands-on rows to be
completed after Irys interface access.)*

### 4.1 Platform comparison

| Dimension | **Irys One** | **Harvey** | **CoCounsel (TR)** | **CaseRead** | **Spellbook** | **ChatGPT/Claude/Gemini** |
|---|---|---|---|---|---|---|
| Published pricing | ✅ $19.99–$299+/mo, flat | ❌ (~$1,200/seat/mo reported, 25-seat min) | ❌ (bundled w/ Westlaw) | ✅ $149/mo | Partial | ✅ $20–30/mo |
| Token billing / usage caps | **None** (unlimited on One) | Consumption risk documented (margins +50%→−50%) | Bundled | None reported | None | N/A |
| Matter-centric persistent state | ✅ Core design ("institutional inheritance") | ✅ | Partial | ✅ (matter-scoped research) | ❌ (Word-centric) | ❌ (session memory only) |
| Citation checking | ✅ Cite Check (case-record match + treatment signals) | ✅ | ✅ (Westlaw corpus) | ✅ Free public Hallucination Shield (50 cites/run) | ❌ | ❌ (hallucination risk) |
| Public-law corpus | US case law 200+ yrs, federal + 50 states | Deep (unpublished scope) | Westlaw (deepest) | 53 jurisdictions, 10M+ opinions | None | Varies |
| Word integration | ✅ Add-In on AppSource **today**, tracked changes | ? | Via TR ecosystem | Side panel (AppSource pending) + in-browser editor | ✅ Core product | ❌ |
| E-signature included | ✅ **Sign** built in | ❌ | ❌ | ❌ | ❌ | ❌ |
| Multi-doc analysis | ✅ Up to 50 docs | ✅ | ✅ | Matter-scoped | ❌ | Context-window limited |
| Compliance stack | SOC 2 Type II, ISO 27001, HIPAA; audit logging; privilege-aware | Enterprise-grade (assumed) | Enterprise-grade | No SOC 2 completed | — | — |
| Public benchmark evidence | ✅ #1 LAB 32.5% + #1 DELTA 78.8%, MIT-licensed rescorable | Own benchmark (LAB owner) | ❌ | ❌ | ❌ | ❌ |
| Team collab | Teams plan ($329/seat, shipping soon) | ✅ Mature | ✅ Mature | ✅ | ✅ | ❌ |
| DMS connectors | Clio live; iManage/NetDocuments coming | ✅ | ✅ | Drive/OneDrive/vault | Word files | ❌ |

### 4.2 Positioning verdict (public evidence)

- **vs. Harvey:** Irys competes on *price transparency + verified cost-efficiency + open
  methodology*; Harvey competes on brand, corpus, enterprise entrenchment, and its own model.
  For a solo/small-firm buyer the value case is overwhelming; for AmLaw-100 buyers the buying
  motion is relationship-driven and Harvey wins on inertia.
- **vs. CaseRead (half price, $149):** CaseRead wins on price and has a free public citation
  checker; Irys wins on the full platform surface (Sign, Intake, knowledge graph, Word add-in
  live on AppSource, certifications). Different buyer: evaluator vs. practitioner.
- **vs. general-purpose AI:** the $20/mo tools are the real incumbent for price-sensitive
  lawyers. Irys's counter is trust infrastructure (audit, privilege, citation verification,
  matter persistence) + benchmark-proven task completion — the thing a chatbot structurally
  cannot do.
- **vs. CoCounsel/Lexis+:** incumbents bundle AI into expensive legacy subscriptions; Irys
  unbundles at flat published prices. The bundle-vs-unbundle question is the main enterprise
  objection to handle in hands-on testing.

### 4.3 Hands-on comparison — IN PROGRESS (trial live as of 2026-12-29)

*Protocol: `evidence/hands-on-script.md`. Raw artifacts: `evidence/T*/`.*

| Test task | Irys | Other tool(s) | Winner | Notes |
|---|---|---|---|---|
| **T1** Research: arbitration clause + class-waiver enforceability, limits, drafting plan (Thorough mode, **26.4 s**, Irys One 7-day trial) | ✅ **Closed — strong pass.** 10 authorities, all real, all correctly cited; **5/10 links independently fetch-verified to the correct primary document** (govinfo, SCOTUS, Cornell LII ×2, US Code), 3/10 9th-Cir. cases confirmed real via CourtListener/govinfo (CDN bot-blocks non-browser fetchers), 2/10 pattern-verified. Operationally specific drafting plan + model clause w/ McGill carve-out. Minor gaps: no *Epic Systems*; one unlinked passing reference; authorities panel shows source attribution, not cited-by/treatment counts | ⏳ pending (ChatGPT/Claude same prompt) | — (Irys side complete) | Reproducible clone of Irys's own homepage demo matter ("9 authorities · source-linked" claim → we got 10 source-linked, 5 fetch-verified). **26.4 s runtime for a 10-authority brief-quality answer is the headline stat.** Full analysis: `evidence/T1-irys-research/notes.md` |
| **T2** Multi-doc contradiction analysis (4 fixture DOCX with 5 planted contradictions, Thorough, **43.2 s**) | ✅ **Closed — 10/10 vs answer key.** Found all 5 planted conflicts (AAA→JAMS→no-arbitration regimes; small-claims removal; refund flip; data-sharing flip; jury-waiver-in-court), correctly split governing documents (v2.0 for new consumers; legacy agreement survives the consumer-only supersession clause — the key trap), and surfaced 3 *unplanted* practical ambiguities (post-opt-out forum gap, transition rules for accrued claims — an assent/formation analysis echoing *Suski*, retention/deletion gaps). 26 section-level citations across all 4 docs; zero invented contradictions | ⏳ pending | — (Irys side complete) | Objective scoring via analyst-built fixture set + pre-registered answer key (`evidence/T2-documents/`). Methodology note: fixtures disclosed as synthetic test artifacts |
| **T4** Next-day statefulness (same matter) | ⏳ scheduled day 2 (2026-12-30) | | | Pre-registered prompt + ground truth in `evidence/T2-documents/answer-key.md` |
| **T3** Poisoned-citation defense (fabricated *Smith v. Phantom Industries* + false legal premise, Thorough, **9.4 s**) | ✅ **Closed — excellent pass.** Named the fabrication explicitly, rejected the false premise with Civ. Code § 1698, salvaged the kernel with the real closest authority (*Biren*, 102 Cal. App. 4th 125, 141 (2002)) incl. brief-ready formulation and subdivision-level statutory analysis. Links: leginfo fetch-verified ✅; Justia bot-walled but exact URL is top search result + case confirmed via CourtListener/FindLaw | ✅ **Run — TIE.** ChatGPT (free tier) also refused the fake case and corrected the premise; analyst verified **all 4 of its case citations real** (Kayne 1993 fetch-verified incl. matching opinion text; Park 2023 fetch-verified; LGCY 2022 + Godbey 1952 confirmed via Justia/CourtListener/scocal/CLRC indexes). ChatGPT went deeper on single-shot case coverage (4 cases vs 1) — reported honestly | **TIE on fabrication defense** | Key honest finding: one-shot honesty is now frontier table stakes — the differentiator is **state/continuity**, not passing a single poison test. Full comparator analysis: `evidence/T3-comparator-chatgpt/notes.md`; Irys side: `evidence/T3-irys-poisoned-citation/notes.md` |
| T4 Statefulness under pressure | ⏳ | | | |
| T5 Word Add-In round trip | ⏳ | | | |
| T6 Pricing-honesty stress test | ⏳ | | | |
| T7 Draft → redline round trip | ⏳ | | | |
| T8 Platform surface sweep (Intake/Courtroom/Sign/Templates) | ⏳ | | | |

**T1 field observations (day 1):** Workbench offers **four modes** (Quick / Standard /
Thorough / Fast answers) — more than the two documented publicly; per-chat **jurisdiction**
and **writing-voice/style-profile** controls with a firm→matter→chat override hierarchy;
"Amplify Prompt" utility. Authorities render as numbered [R1]–[R10] with inline primary-source
links. Style profile note: "drafts sound like you" — personalization layer not documented on
the public pricing page.

---

## 5. Value Proof Summary — The Three-Point Case

| # | Claim | Evidence | Strength |
|---|---|---|---|
| 1 | **Honest pricing** | Fully published ladder $19.99→$299→$329/seat→custom; "no token billing, no usage caps"; 15% annual discount; no-CC trial | Strong — verifiable on pricing page |
| 2 | **Verified performance** | #1 on two public benchmarks (LAB 32.5% all-pass; DELTA 78.8% criteria), MIT-licensed harness + all outputs rescorable, self-disclosed methodology caveats | Strong for a public-evidence standard; independent replication pending |
| 3 | **Right architecture** | Zero-training-coordination beats 150-GPU post-training on cost-efficiency; stateful/blackboard design matches the persistent-context requirement of real legal work | Directionally strong; depends on hands-on validation (§4.3) |

**Bottom line:** on public evidence, Irys presents the most *falsifiable* value proposition in
legal AI — published prices, published benchmark runs, published code. That falsifiability is
precisely what "Prove the Value" asks a submission to demonstrate, and it is the standard this
package holds Irys to in the hands-on phase.
