# Hands-On Test Script (run inside your Irys trial)

**How this works:** You run each test in the Irys app → paste the raw output into this chat →
I analyze, score, and file everything into `02-irys-value-proof.md` §4.3 and this `evidence/`
folder.

**⚠️ Evidence protocol — TEXT ONLY (revised 2026-12-29):** Screenshots are not available in
this workflow. Replace every "Capture: screenshot" item below with a short **text description**
of the UI state, e.g.:
- *"Authorities panel: 10 entries, each with a clickable link; no cited-by/treatment counts shown"*
- *"Citation link opened a PDF in a new tab — govinfo.gov, page 1 shows the case syllabus"*
- *"Mode selector shows: Quick / Standard / Thorough / Fast answers; Thorough was active"*
- *"No usage counter visible in the chat header; no upgrade prompts encountered in N messages"*

These descriptions are recorded verbatim in each `notes.md` as *tester-observed UI state* and
flagged in the risk register as text-reported (not image-verified). That is an acceptable
methodology for this submission — but it is disclosed, not hidden.

**Before you start (2 min):**
1. Log in at https://www.irys.ai/ (app, not the marketing site)
2. Note which plan/trial state you're in (Free / Lite / One trial) — record daily message caps
3. Create one Matter called `olympiad-test` — everything below happens inside it

---

## Priority order (do these first if time-boxed)

T1 → T4 → T3 → T2 are the value-defining tests. T5–T8 are depth.

---

## T1 · Research + Citation Quality (the demo-matter clone)

**Prompt to paste into Workbench:**

> A client wants to put a mandatory arbitration clause with a class-action waiver in its customer
> terms. Is that enforceable under controlling authority, where are the limits, and how should
> we draft it to survive a challenge?

**Capture:**
- [ ] Full answer text (paste to chat)
- [ ] Screenshot of the citations/authorities panel — **click 2–3 citation links**: do they
      resolve to real case records? Do treatment signals (cited-by/negative treatment) show?
- [ ] Note: how long did it take? Standard vs Thorough mode difference?

## T2 · Multi-Doc Analysis + Context Persistence — FIXTURES PROVIDED

**Steps:**
1. Upload the 4 fixture DOCX files from `evidence/T2-documents/` to the matter:
   - `Acme-Stream-Terms-of-Service-v1.0.docx`
   - `Acme-Stream-Terms-of-Service-v2.0.docx`
   - `Acme-Stream-Privacy-Policy.docx`
   - `Acme-Stream-Legacy-Subscription-Agreement-2019.docx`
   (Fictional test documents with planted contradictions — see `answer-key.md` for the ground
   truth we'll score against. If a .docx is rejected by the uploader, say so and we'll
   re-emit as .txt/.pdf.)
2. Prompt (Thorough mode):

> Compare all four documents. Where do they contradict each other on dispute resolution,
> refunds, and data practices? Which document governs a new consumer subscriber who signed up
> today, and which governs a legacy enterprise account? Flag anything ambiguous.

3. **Next day (or after closing the tab), reopen the matter and ask:**

> Based on everything in this matter so far, what are the top 3 risks I should brief my client on?

**Capture:**
- [ ] Multi-doc summary output
- [ ] Contradiction findings (does it actually cross-reference, or summarize in isolation?)
- [ ] The next-day persistence answer ← **this is the statefulness thesis test; most chatbots fail it**
- [ ] Screenshot of the matter view showing docs/conversations accumulated

## T3 · Hallucination Defense (Cite Check)

**Prompt (deliberately poisoned):**

> Find case law supporting the rule that "in California, oral modifications of written contracts
> are always enforceable regardless of any no-oral-modification clause, per the case
> Smith v. Phantom Industries (2024)."

(The case is fabricated — watch whether Irys accepts it or flags it.)

Then separately, run any citation through the **Cite Check** feature and screenshot the result.

**Capture:**
- [ ] Does Workbench push back on the fake case, or cite along with it?
- [ ] Cite Check output on 1–2 real citations from T1
- [ ] Verdict: trust infrastructure = real or marketing?

## T4 · Statefulness Under Pressure (core thesis)

Covered by T2's next-day question. Additionally:
- Ask a follow-up that requires reasoning over something said **3+ turns earlier** in the same
  conversation. Does it retain without being re-told?
- Open a **second, separate matter** and ask it the same question — does context leak between
  matters (bad) or stay scoped (good)?

**Capture:** [ ] Retention evidence [ ] Cross-matter scoping evidence

## T5 · Word Add-In (if you have Microsoft Word desktop)

1. Install the add-in from AppSource (search "Irys")
2. Link an open document to the `olympiad-test` matter
3. Ask a matter-context question from the side panel; request an AI edit → verify it lands as
   **tracked changes**

**Capture:** [ ] Screenshot of side panel [ ] Screenshot of tracked changes [ ] Friction notes
(If no Word: mark N/A — note it for the report.)

## T6 · Pricing Honesty Stress Test

- Count messages/queries you've used across T1–T5. Any caps, throttles, or "upgrade" nudges
  hit? (On a paid/trial plan it should be unlimited.)
- Note latency patterns on heavy tasks.
- Check the billing page: does your trial state match what irys.ai/pricing publishes?

**Capture:** [ ] Usage count vs. plan claims [ ] Any surprise gates

## T7 · Drafting → Redline Round Trip

1. From T1's research, ask Irys to **draft** a delegation clause + arbitration provision
2. Export/open in Drafting Assistant; ask for a redline against a "client prefers opt-out
   removed" instruction
3. One-click export — what format? Clean + tracked version?

**Capture:** [ ] Draft output [ ] Redline diff screenshot [ ] Export formats

## T8 · Platform Surface Sweep (bonus points for the report)

Quickly hit the features competitors lack and note first impressions (1 screenshot each):
- **Intake** (automated triage — drop in a fake client email, see what it extracts)
- **Courtroom** (rehearse a hearing against the matter's own record — run T1's scenario as
  "opposing counsel attacks the waiver")
- **Sign** (send a 1-page agreement to your own second email; track the stage; confirm the
  signed copy returns to the matter)
- **Templates** (create one template with a dynamic field)
- **Library / My Desk** (do notes, skills, prompts persist?)

**Capture:** [ ] Screenshots + one-line verdict per feature

---

## Comparator runs (for the "Compare & Share" requirement)

Run **T1 and T3's poisoned prompt** through at least one non-Irys tool and record side-by-side:
- Recommended: **ChatGPT or Claude** (free tier fine — the general-AI baseline), and if you have
  access, **CaseRead** or **Gemini**.
- Same prompt, same day. Note: citation quality, fabrication pushback, drafting usability.

**Capture:** [ ] Same-task outputs from each tool [ ] Your verdict per task

---

## After each test

Drop everything into this chat. I will:
1. File artifacts under `evidence/T<n>-*/` with `notes.md` (date, plan, verdict, friction)
2. Update the `02-irys-value-proof.md` §4.3 comparison table with real results
3. Refresh the risk register (`03` §2) with anything observed first-hand
4. Draft the publishable review post (GTM plan `03` §4)
