# Irys AI Olympiad — Complete Guide

> **Build. Research. Create. Get Noticed.**
> Great ideas go beyond writing code — they start with spotting the right problems, building meaningful solutions, and getting your work noticed.

---

## 1. About the Competition

The **Irys AI Olympiad** is a competition for builders, researchers, creators, and innovators to turn ideas into real-world impact. Whether you ship applications, publish deep-dive research, or contribute to open source — the goal is to show what you can create and how far you can take it.

### Irys Access

- **Explore & Compare:** The organizers provide the Irys interface — participants are encouraged to test it, compare it with other AI tools, and share their comparative findings.
- **No Coding Required** (for the research track).
- **Global Recognition** for outstanding submissions.

---

## 2. Problem Statement

### Identify Opportunities. Architect Solutions. Drive Impact.

AI has democratized execution, but true innovation requires vision. The market doesn't just need more code; it needs leaders who can:

1. **Pinpoint** vast opportunities
2. **Architect** transformative solutions
3. **Command** global attention

---

## 3. Challenges

### Challenge 01 — Research, Analysis & Product Insights

> *Decode the market.*

Leverage AI tools — including the provided Irys interface — to:

- Map out **systemic inefficiencies**
- **Analyse** industries, products, or regulations
- Publish **compelling, high-signal insights**

**Key points:**

| Aspect | Detail |
|---|---|
| Compare & Share | Test the provided Irys interface alongside other AI tools and share your comparative findings |
| Zero Coding Required | Bring sharp analytical vision, market intuition, and storytelling |
| Keywords | Research · Analyse · Publish |

---

### Challenge 02 — Open-Source Engineering & Building

> *Architect the future.*

Ship scalable applications, dismantle complex technical bottlenecks, or drive the open-source ecosystem forward. You may bring your own visionary project, or build upon the recommended technical frameworks.

**Recommended Launchpads for Impact:**

| Launchpad | Description |
|---|---|
| **Stateful Swarms** | Coordinate expansive multi-agent systems via shared state and autonomous reasoning |
| **Stateful Codex** | Harness persistent memory and deep tool integrations to supercharge coding agents |

**Optional Explorations:** Fractal Embeddings · Latent Space Reasoning · AI Moonshots

> **Note:** These repositories are *optional* starting points — bring your own project, explore the provided Irys interface alongside other AI tools, and share your findings.
>
> Keywords: Build · Experiment · Contribute

---

## 4. Evaluation Criteria

A great idea goes beyond just writing code. Submissions are judged on three pillars:

### 4.1 Product Sense — *Identify the right problems*

Judged on how well you frame the problem, the originality of your insights, and your ability to design a solution that creates genuine real-world value.

- Market research and opportunity sizing
- Clarity in framing the core problem
- User-centric approach to solutions

### 4.2 Engineering — *Build effective solutions*

Whether contributing to open-source, building applications, or utilizing no-code AI tools, execution matters. Evaluated on technical logic, creative use of AI capabilities, and overall functionality.

- Technical execution and workflow logic
- Creative implementation of AI tools
- Robustness, scalability, and usability

### 4.3 Go-To-Market (GTM) — *Get your work noticed*

Creating a great product is only half the challenge. Your ability to publish findings, clearly communicate value, and generate community engagement is crucial.

- Clear messaging and value proposition
- Community engagement and distribution
- Demonstrated traction or visibility

---

## 5. Who Can Participate?

> **Open to Everyone. Built for Every Kind of Innovator.**

Whether you're a developer, researcher, creator, marketer, analyst, product manager, or aspiring founder, there's a place for you. **If you can identify a problem and create value, you're eligible.**

- ✅ Open to participants across **India**
- ✅ **No coding experience required** (research track)
- ✅ Individuals with ideas, insights, or solutions are welcome

---

## 6. What to Work On — Technical Setup

### 6.1 Running Irys Stateful Swarms Locally

```bash
# clone irys-stateful-swarms
git clone https://github.com/dl1683/irys-stateful-swarms.git
cd irys-stateful-swarms

# Python 3.12+
pip install -e .

# API key for at least one provider
export GEMINI_API_KEY=...

# run a task folder (task.json + source_documents/)
python -m src.cli run <task_directory> --output-dir results/
```

**Prerequisites:** Python 3.12+, an API key for at least one provider (e.g. Gemini).

### 6.2 Zero-Cost Start: Blackboard MCP Server

Use Irys Stateful Swarms **at no cost**. Install the MCP server in Claude Code or Codex and your agent gains **persistent typed state** — fourteen tools, no API calls, and no extra cost.

- State is stored as **plain JSON** in your project
- No database, no hosted service
- Any MCP-capable agent can continue work another one started

**Claude Code:**

```bash
# one-liner, from your project root
claude mcp add blackboard -- npx @iqidis/blackboard-mcp
```

Or add the server to `.mcp.json` yourself:

```json
{
  "mcpServers": {
    "blackboard": {
      "type": "stdio",
      "command": "npx",
      "args": ["@iqidis/blackboard-mcp"]
    }
  }
}
```

**Codex CLI** (add to `~/.codex/config.toml`):

```toml
[mcp_servers.blackboard]
command = "npx"
args = ["-y", "@iqidis/blackboard-mcp"]
```

**Or build it straight from the repo:**

```bash
cd packages/blackboard-mcp
npm install && npm run build
node dist/index.js
```

---

## 7. Prizes & Rewards

> **More Than a Competition. An Opportunity to Get Recognised.**

### 7.1 Prize Pool

| Category | Detail |
|---|---|
| **Total Prize Pool** | $2,000 (₹2 Lakh) |
| **Winners** | 50 winners share the pool |
| **Distribution** | A monthly prize pool of $2,000 (₹2 lakh) distributed across 50 winners |

### 7.2 Grand Bonus (1 Winner Only)

The most exceptional performer also receives, **in addition to their prize money**:

- 🎮 **PS5 + GTA 6** ("Ultimate Performer Drop")
  - *"Next-Gen Console, On Us"* — ship the most standout submission and upgrade your setup with a brand-new PlayStation 5, delivered to the #1 performer.
  - Awarded **on top of** the cash prize.
- **All tracks eligible** — Research or Engineering: best overall wins.

### 7.3 Other Benefits

- **Global Visibility** — Showcase your work to a global network of builders, investors, and accelerators
- **Build Your Network** — Connect with researchers, developers, creators, and future entrepreneurs
- **Access AI Resources** — Free access to the Irys Web platform and Irys Long-Context API
- **Turn Ideas into Impact** — Build, experiment, publish, and demonstrate real-world traction

---

## 8. FAQ

**Q: Who can participate?**
A: Anyone. The competition is open to developers, researchers, creators, marketers, analysts, and aspiring entrepreneurs.

**Q: Is coding required?**
A: No. You can choose the Research, Analysis & Product Insights challenge without any coding experience.

**Q: Can I use other AI tools?**
A: Yes. You can use other AI tools, platforms, and APIs and compare their strengths and limitations.

**Q: Are the suggested GitHub repositories mandatory?**
A: No. The suggested repositories are optional. You can contribute to any open-source project.

**Q: How are submissions judged?**
A: On **Product Sense**, **Engineering Ability**, and **Go-to-Market (GTM)**.

**Q: Does publishing/visibility matter?**
A: Yes. Publishing your work and generating visibility, engagement, community interest, and product adoption are important parts of the evaluation.

**Q: What is the prize structure?**
A: A monthly prize pool of **$2,000 (₹2 lakh)** distributed across **50 winners**, plus a Grand Bonus of **PS5 + GTA 6** for the single most exceptional performer.

**Q: When does it launch?**
A: The Irys AI Olympiad launches on **27 November 2026**.

---

## 9. Quick Reference

| Item | Detail |
|---|---|
| Competition | Irys AI Olympiad |
| Launch date | 27 November 2026 |
| Eligibility | Open to everyone (participants across India) |
| Tracks | Research/Analysis/Product Insights · Open-Source Engineering/Building |
| Judging | Product Sense · Engineering · GTM |
| Prize pool | $2,000 (₹2 Lakh) across 50 winners |
| Grand bonus | PS5 + GTA 6 (1 winner, all tracks eligible) |
| Key repos | [`irys-stateful-swarms`](https://github.com/dl1683/irys-stateful-swarms) (optional), `@iqidis/blackboard-mcp` (zero-cost MCP) |
| Extras | Free Irys Web platform + Irys Long-Context API access |
