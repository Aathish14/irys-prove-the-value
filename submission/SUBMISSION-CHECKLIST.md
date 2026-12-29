# Submission Checklist — Challenge 01 "Prove the Value"
**Deadline: 01 Jan 2027, 11:59 PM IST (~3 days out) · Judging: Product sense / Research quality / GTM — equal weights**

---

## ✅ DONE (drafted & filed in this repo)

- [x] **Subject picked:** Industry — Legal AI (with Irys as the case study)
- [x] **Original insight:** *"State is the moat — verifiability is the brand"* (named, argued,
      and validated three ways: public benchmarks, market economics, first-hand adversarial tests)
- [x] **AI-tools research documented:** full analysis package
      (`../challenge-01-prove-the-value/` — market analysis, value proof, insights/GTM, sources)
- [x] **First-hand evidence:** T1 (citations), T2 (multi-doc, 10/10 vs pre-registered key),
      T3 (poison defense) — raw outputs + verification logs in `evidence/`
- [x] **AI tools list + what worked:** [`ai-tools-used.md`](./ai-tools-used.md) — paste into form
- [x] **Social post drafts (hashtag included):**
      [`social-post-linkedin.md`](./social-post-linkedin.md) · [`social-post-x-thread.md`](./social-post-x-thread.md)

## ⏳ TODO — in order, with owners

### TODAY (Dec 29) — you, ~20 min
- [ ] **Make the work publicly viewable** (form requirement: "all links and files publicly
      viewable"). Fastest safe option:
      1. Create a **public GitHub repo** (e.g. `irys-olympiad-prove-the-value`)
      2. Push this whole `d:\IRYS` folder to it (`git init` → commit → push) — the folder is
         currently NOT a git repo, so this is a 4-command job; I can run the init/commit for you
         if you give me the repo URL (or install/auth `gh` and I'll do it end-to-end)
      3. Alternative if you'd rather not publish raw files: paste the LinkedIn article as a
         **LinkedIn article** or publish on **dev.to/Medium** and link that instead — but the
         GitHub repo is what makes "raw outputs + fixtures + rubric in the comments" true
- [ ] Sanity-check the public repo renders (README at root pointing to
      `challenge-01-prove-the-value/README.md` as the entry point)

### TOMORROW (Dec 30) — you, ~10 min total
- [ ] **T4 statefulness test** (day 2 of trial): reopen `olympiad-test` matter, paste the
      pre-registered prompt from `../challenge-01-prove-the-value/evidence/hands-on-script.md`,
      send me the output → I score it, file it, and **fill the T4 bracket in both post drafts**
- [ ] *(Optional)* **Comparator runs**: T1 prompt + T3 poison prompt through ChatGPT/Claude
      (free tier OK) → send me outputs → I file the side-by-side. This directly serves the
      "compare against other AI tools" instruction and lifts Research quality
- [ ] **Publish the social post** (LinkedIn and/or X) with #ProveItWithIRYS — after T4 lands,
      so the headline stat is in it
- [ ] Set the post to **public** visibility; copy its URL

### DEC 31 — buffer day
- [ ] Verify every link in the submission form opens in a **logged-out / incognito** window
      (public-viewability check the organizers will do)
- [ ] Fill the submission form:
      - [ ] Insight summary (paste executive summary from
            `../challenge-01-prove-the-value/README.md`)
      - [ ] AI tools used (paste `ai-tools-used.md`)
      - [ ] Public links: social post URL + public repo URL (+ article URL if published)
      - [ ] Confirm marketing-use agreement
- [ ] **Submit before 01 Jan 11:59 PM IST**

## Submission-form mapping (how this package scores)

| Criterion (equal weight) | Where it's satisfied |
|---|---|
| **Product sense** | Industry analysis + 5 systemic inefficiencies + named original insight (`01-market-analysis.md`, `03-insights-and-gtm.md` §1) |
| **Research quality** | Independent verification of every claim (`sources.md`), controlled fixture experiment with pre-registered rubric (`evidence/T2-documents/answer-key.md`), adversarial testing (`evidence/T3-*`), honest limitations register (`03` §2) |
| **Go-to-market** | Public post with mandatory hashtag, publish-ready thread, distribution plan (`03` §4), public repo as the "file in the comments" artifact |

## Risk notes before you hit submit

1. **Nothing is public yet** — the single biggest blocker. Do the GitHub step today.
2. Post must carry **#ProveItWithIRYS** exactly (both drafts do — twice each).
3. If T4 fails (Irys doesn't retain state), the post still stands — we simply drop the T4 line
   and report the failure honestly in the repo. A disclosed negative result is still a
   high-quality research submission (and matches the submission's integrity tone).
4. Marketing-use consent: submitting means Irys may show your work publicly with attribution —
   keep the repo license permissive (MIT suggested) so attribution terms are clean.
