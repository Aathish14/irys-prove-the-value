# T1 Raw Output — Irys Workbench (Thorough mode, matter: olympiad-test)

> Captured verbatim from the Irys app, 2026-12-29. Prompt:
> *"A client wants to put a mandatory arbitration clause with a class-action waiver in its
> customer terms. Is that enforceable under controlling authority, where are the limits, and
> how should we draft it to survive a challenge?"*

---

**Yes, generally.** For U.S. consumer transactions involving interstate commerce, the Federal
Arbitration Act (FAA) generally requires courts to enforce an agreed provision for individual
arbitration with a class-action waiver. The strongest clause pairs clear, provable customer
assent with a fair and usable process for individual claims. The client's product, customer
locations, and enrollment flow will determine which exceptions and state-law defenses matter.
[R1] (govinfo.gov — USREPORTS-563-333.pdf)

## Controlling federal authority

- **State law generally cannot condition arbitration on the availability of class proceedings.**
  In *AT&T Mobility LLC v. Concepcion*, 563 U.S. 333, 339–44, 352 (2011), the Supreme Court held
  that FAA § 2 preempted California's rule invalidating certain class waivers in adhesive
  consumer contracts. Generally applicable defenses such as fraud, duress, and unconscionability
  remain available, subject to FAA preemption where their application interferes with fundamental
  attributes of arbitration. [R1] (govinfo.gov)
- **The cost of proving a claim individually ordinarily does not invalidate the waiver.**
  *American Express Co. v. Italian Colors Restaurant*, 570 U.S. 228, 235–38 (2013), enforced a
  waiver even though the cost of proving the federal antitrust claim could exceed the potential
  recovery. The Court distinguished provisions that prospectively waive substantive federal
  statutory rights and left open the possibility that filing or administrative fees could make
  the forum inaccessible. [R2] (law.cornell.edu — supct/pdf/12-133.pdf)
- **Class arbitration requires a contractual basis for consent.** *Lamps Plus, Inc. v. Varela*,
  587 U.S. 176 (2019), holds that ambiguity cannot supply that consent. Expressly address class
  proceedings in both court and arbitration for disputes covered by the clause. [R3]
  (law.cornell.edu — supremecourt/text/17-988)

## Where challenges can succeed

| Issue | Practical consequence |
|---|---|
| **Assent and competing terms** | The company needs evidence that the customer agreed to the operative version. Courts decide whether an agreement was formed. If one agreement delegates arbitrability and another sends the dispute to court, the court decides which agreement governs. Align checkout, account, promotion, and product-specific terms. [R1] [R4] (govinfo.gov; supremecourt.gov — 602us1r26_k537.pdf) |
| **Unfair procedures or restricted remedies** | One-sided procedures, prohibitive fees, and limits on statutory remedies create separate grounds for challenge. In *Heckman v. Live Nation Entertainment, Inc.*, the Ninth Circuit rejected a consumer arbitration arrangement with unfair mass-arbitration procedures. A class waiver can still leave the company facing many separately filed individual demands. [R2] [R5] (law.cornell.edu; cdn.ca9.uscourts.gov — 23-55770.pdf) |
| **California public injunctive relief** | California's *McGill* rule bars waiver of the right to seek qualifying public injunctive relief in every forum. The Ninth Circuit held the rule is consistent with the FAA in *Blair v. Rent-A-Center, Inc.*, 928 F.3d 819 (9th Cir. 2019). Preserve the remedy expressly and specify a court fallback if it cannot be awarded in arbitration. Draft severability carefully. In the *Patrick v. Running Warehouse, LLC* companion area of consumer litigation, the result turns on the actual text, as *Spruell v. RAC Acceptance East, LLC* illustrates by enforcing the parties' nonseverability language. [R6] [R7] (cdn.ca9.uscourts.gov — 17-17221.pdf; 22-16868.pdf) |
| **Federal statutory overrides** | Under 9 U.S.C. § 402, an eligible claimant can elect to disapply a predispute arbitration agreement and joint-action waiver for a covered case relating to sexual assault or sexual harassment. The court decides applicability despite a delegation clause. Separate restrictions cover residential mortgages and qualifying dwelling-secured open-end credit, and consumer credit covered by the Military Lending Act. Screen the product before rollout. [R8] [R9] [R10] (uscode.house.gov — t9/s402; t15/s1639c; t10/s987) |

## How I would draft and roll it out

1. **Make assent easy to see and prove.** Use an unchecked checkbox or a clearly labeled "Agree
   and continue" button with a conspicuous link and adjacent notice that the terms require
   individual arbitration and waive class proceedings. Check the mobile and desktop screens.
   Retain the exact screen and terms version presented, the account or transaction identifier,
   and the timestamped acceptance event. For existing customers, seek fresh affirmative assent
   and apply the change prospectively. [R1] [R4]
2. **Make the process mutual and accessible.** Identify the company and define covered disputes
   by their connection to the product, transaction, or customer relationship. Name a neutral
   administrator, link its consumer rules, and provide for a neutral successor if it is
   unavailable. Give either side access to eligible small-claims court. Offer a remote hearing
   or a reasonably local hearing, have the company pay administrator and arbitrator fees beyond
   a modest consumer filing amount, and provide for hardship waivers. Preserve statutory damages,
   injunctions, and fee awards. Keep any prefiling notice simple and toll deadlines during a
   short resolution period. A free 30-day opt-out by web form or email is a drafting choice that
   can strengthen the record of consumer choice. [R1] [R2] [R5]
3. **Specify who decides and where a dispute goes if the waiver fails.** Assign agreement
   formation, conflicts between agreements, and enforceability of the class waiver to a court.
   If the waiver is unenforceable for a particular claim or remedy, route that claim or remedy
   to a court of competent jurisdiction and preserve arbitration of the remainder to the extent
   permitted by law. Preserve access to regulators and expressly protect qualifying public
   injunctive relief and statutory exceptions. [R3] [R4] [R6] [R7] [R8]
4. **Plan for multiple individual filings under the chosen administrator's rules.** Confirm the
   administrator will accept the clause and budget for filing and administration fees at volume.
   If coordinated filings are a concern, use procedures that preserve each claimant's
   opportunity to present evidence and obtain an individual decision. Avoid binding
   nonparticipants to bellwether outcomes or making later claimants wait indefinitely. [R5]

A starting point for the operative language, to be paired with the procedures and exceptions
above:

> **Individual arbitration and class-action waiver.** Except as provided in this section, you
> and [Company] agree to resolve any dispute arising out of or relating to [the product or
> customer relationship] through binding individual arbitration under the Federal Arbitration
> Act. For disputes subject to arbitration, each party waives trial by jury and agrees to bring
> claims only in its individual capacity. Neither party may bring or participate in a class
> proceeding for a covered dispute in court or in arbitration. The arbitrator has authority to
> award all relief available under applicable law consistent with this section. This section
> preserves any right under applicable law to seek public injunctive relief. If that relief
> cannot be awarded in arbitration, it may be sought in a court of competent jurisdiction. Any
> class claim for which a court holds the waiver unenforceable may proceed in court, subject to
> applicable procedural rules. Any remaining arbitrable claims will proceed individually to the
> extent permitted by law. This section is subject to the statutory exceptions and small-claims
> option stated below.

Before using that language, confirm the client's **product and regulatory status, customer
states, administrator, and actual acceptance screens for new and existing customers**. Those
facts determine the necessary carveouts and the evidence the client can produce on a motion to
compel.

## Authorities

- [R1] *AT&T Mobility LLC v. Concepcion*, 563 U.S. 333 (2011).
- [R2] *American Express Co. v. Italian Colors Restaurant*, 570 U.S. 228 (2013).
- [R3] *Lamps Plus, Inc. v. Varela*, 587 U.S. 176 (2019).
- [R4] *Coinbase, Inc. v. Suski*, 602 U.S. 143 (2024).
- [R5] *Heckman v. Live Nation Entertainment, Inc.*, 120 F.4th 670 (9th Cir. 2024).
- [R6] *Blair v. Rent-A-Center, Inc.*, 928 F.3d 819 (9th Cir. 2019).
- [R7] *Spruell v. RAC Acceptance East, LLC*, No. 22-16868 (9th Cir. Mar. 14, 2024).
- [R8] 9 U.S.C. §§ 401–402.
- [R9] 15 U.S.C. § 1639c(e).
- [R10] 10 U.S.C. § 987(e), (f).

---

*Source URLs as returned by Irys (inline links): govinfo.gov USREPORTS-563-333.pdf ·
law.cornell.edu supct/pdf/12-133.pdf · law.cornell.edu supremecourt/text/17-988 ·
supremecourt.gov opinions/23pdf/602us1r26_k537.pdf · cdn.ca9.uscourts.gov 23-55770.pdf ·
cdn.ca9.uscourts.gov 17-17221.pdf · cdn.ca9.uscourts.gov 22-16868.pdf · uscode.house.gov
t9/s402 · t15/s1639c · t10/s987. Three of these were independently re-fetched and verified on
2026-12-29 (see notes.md).*
