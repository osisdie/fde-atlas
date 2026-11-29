<div align="center">

# FDE Atlas

[![Deploy Pages](https://github.com/osisdie/fde-atlas/actions/workflows/pages.yml/badge.svg)](https://github.com/osisdie/fde-atlas/actions/workflows/pages.yml)
[![Skill Tree](https://img.shields.io/badge/skill_tree-live-2ea44f?logo=githubpages&logoColor=white)](https://osisdie.github.io/fde-atlas/)
[![Content: CC BY 4.0](https://img.shields.io/badge/content-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Languages](https://img.shields.io/badge/lang-EN_%7C_%E7%B9%81%E4%B8%AD-orange.svg)](README.zh-TW.md)
[![Updated](https://img.shields.io/badge/updated-2026--11-informational.svg)](docs/jobs-2026-11.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![GitHub stars](https://img.shields.io/github/stars/osisdie/fde-atlas?style=social)](https://github.com/osisdie/fde-atlas/stargazers)

**A field guide to Forward Deployed Engineering: tutorial, skill tree, roles, jobs, and where the role is heading (AI FDE, Palantir-style deployments).**

**English** · [繁體中文](README.zh-TW.md)

[🌳 Interactive Skill Tree](https://osisdie.github.io/fde-atlas/) · [Learning Path](docs/learning-path.md) · [Roles](docs/roles.md) · [Jobs (2026-11)](docs/jobs-2026-11.md) · [Insights](docs/insights.md)

</div>

---

## The map at a glance

Four levels, five skill branches. Arrows point from a skill to what it unlocks. This is a simplified view with 22 of the 35 skills.

```mermaid
flowchart LR
    subgraph L1["Level 1 · Foundations"]
        direction TB
        py["🐍 Python & APIs"]
        llm["🧠 LLM fundamentals"]
        prompt["💬 Prompt & context"]
        write["📝 Technical writing"]
        domain["🏭 Domain fluency"]
    end
    subgraph L2["Level 2 · Builder"]
        direction TB
        integ["🔌 Enterprise integration"]
        agents["🕹️ Agents & tool use"]
        rag["🔎 RAG & retrieval"]
        sec["🔐 Security & data"]
        discover["👂 Customer discovery"]
        decomp["🧱 Problem decomposition"]
    end
    subgraph L3["Level 3 · Deployer"]
        direction TB
        prod["🛡️ Prod hardening"]
        evals["🎯 Evals & LLM-judge"]
        cost["💰 Cost engineering"]
        comply["⚖️ Compliance"]
        scope["📐 Scope & baseline"]
        pilot["🚩 Pilot & first slice"]
        adopt["📣 Adoption & ROI"]
    end
    subgraph L4["Level 4 · Advanced AI FDE"]
        direction TB
        ontology["🕸️ Ontology layer"]
        autonomy["🪜 Autonomy ladder"]
        mission["🛰️ Mission-critical"]
        loop["♻️ Field → product"]
    end
    py --> integ
    llm --> agents
    prompt --> agents
    prompt --> rag
    llm --> sec
    write --> discover
    write --> decomp
    domain --> discover
    integ --> prod
    agents --> evals
    rag --> evals
    agents --> cost
    sec --> comply
    discover --> scope
    decomp --> pilot
    discover --> adopt
    integ --> ontology
    evals --> autonomy
    prod --> mission
    comply --> mission
    pilot --> loop
    adopt --> loop
    class py,integ,prod,ontology eng
    class llm,prompt,agents,rag,evals,cost,autonomy ai
    class sec,comply,mission trust
    class write,discover,decomp,scope,pilot,adopt,loop dlv
    class domain dom
    classDef eng fill:#DCE8F5,stroke:#2C5F8F,stroke-width:2px,color:#1E292D
    classDef ai fill:#E8E0F5,stroke:#6A4C9C,stroke-width:2px,color:#1E292D
    classDef trust fill:#F6DEDE,stroke:#A83636,stroke-width:2px,color:#1E292D
    classDef dlv fill:#D8EFE5,stroke:#1D7356,stroke-width:2px,color:#1E292D
    classDef dom fill:#F6E7CF,stroke:#B5700F,stroke-width:2px,color:#1E292D
    style L1 fill:#F4F6F2,stroke:#9AA8A0
    style L2 fill:#F4F6F2,stroke:#9AA8A0
    style L3 fill:#F4F6F2,stroke:#9AA8A0
    style L4 fill:#F4F6F2,stroke:#9AA8A0
```

<p align="center"><a href="https://osisdie.github.io/fde-atlas/"><img src="docs/assets/skill-map.png" alt="Interactive FDE skill map: pick a role route, click any skill for details" width="880"></a><br><sub>▶ <a href="https://osisdie.github.io/fde-atlas/">Open the interactive map</a> for all 35 skills, role routes, resources, and progress tracking.</sub></p>

## Contents

- [The map at a glance](#the-map-at-a-glance)
- [What is an FDE?](#what-is-an-fde)
- [The one-paragraph insight](#the-one-paragraph-insight)
- [The role family](#the-role-family)
- [Skill tree (4 tiers × 5 branches)](#skill-tree)
- [Learning path](#learning-path)
- [Reference curricula](#reference-curricula)
- [Job market snapshot (Nov 2026)](#job-market-snapshot-nov-2026)
- [Repo layout](#repo-layout)
- [Contributing](#contributing) · [License](#license)

## What is an FDE?

A **Forward Deployed Engineer** is a software engineer who works *inside the customer's environment*. They turn a general platform (Palantir Foundry/AIP, Claude, GPT, Databricks…) into a working production system that solves one customer's real problem. Then they feed what they learned back into the product.

| | Software Engineer | Solutions Architect / SE | **FDE** |
|---|---|---|---|
| Writes production code | ✅ | rarely | ✅ (in the customer's stack) |
| Talks to customers | rarely | ✅ (pre-sale) | ✅ (pre- *and* post-sale, daily) |
| Owns business outcome | ❌ | partly | ✅ (adoption, ROI) |
| Success metric | shipped features | closed deals | **workloads in production + measured value** |

Palantir created the role in the 2010s (FDSE, nicknamed "Delta"). Frontier AI labs brought it back from 2024 to 2026: LLM apps are non-deterministic and need a lot of context, so every enterprise deployment needs someone who can build, evaluate, and drive adoption on site.

## The one-paragraph insight

> **Model capability is growing faster than enterprises can absorb it. FDEs are the people who close that gap.** The role is a bundle of three axes: **Build** (engineering), **Understand** (domain), **Land** (delivery and adoption). The market is now splitting that bundle into separate titles (FDE, FD AI Engineer, FD PM, Deployment Strategist, FD SME). Official paths mostly teach *Build*: about 85% of Anthropic's Claude FDE path is tooling, and only about 100 minutes cover delivery. Interviews and real engagements mostly test *Understand* and *Land*: decomposition, evals as the contract with the customer, security reviews, cost, and stakeholder pressure. **Put your extra effort there.** Pick one axis as your primary, be credible on a second, and choose employers where field work feeds back into the product. Otherwise "FDE" can quietly become unscalable services work.

Full write-up: [docs/insights.md](docs/insights.md)

## The role family

Three axes, five specialties. Thick arrows show a role's primary axis, dotted arrows a strong secondary one.

```mermaid
flowchart LR
    B(["🛠️ Build"])
    U(["🧭 Understand"])
    L(["🚀 Land"])
    FDE["FDE / FDSE<br/>Palantir “Delta”"]
    AIE["FD AI Engineer<br/>Anthropic / OpenAI FDE"]
    PM["FD PM"]
    ST["Deployment Strategist<br/>Palantir “Echo”"]
    SME["FD SME<br/>Domain expert"]
    B ==> FDE
    B ==> AIE
    U ==> SME
    L ==> ST
    L ==> PM
    L -.-> FDE
    L -.-> AIE
    U -.-> ST
    U -.-> PM
    class B,FDE,AIE eng
    class U,SME dom
    class L,PM,ST dlv
    classDef eng fill:#DCE8F5,stroke:#2C5F8F,stroke-width:2px,color:#1E292D
    classDef ai fill:#E8E0F5,stroke:#6A4C9C,stroke-width:2px,color:#1E292D
    classDef trust fill:#F6DEDE,stroke:#A83636,stroke-width:2px,color:#1E292D
    classDef dlv fill:#D8EFE5,stroke:#1D7356,stroke-width:2px,color:#1E292D
    classDef dom fill:#F6E7CF,stroke:#B5700F,stroke-width:2px,color:#1E292D
```

| Role | Primary axis | Owns | Typical titles |
|---|---|---|---|
| **Forward Deployed Engineer (FDE / FDSE)** | Build | Technical execution on site, integrations, prod hardening | FDE, FDSE (Palantir "Delta"), Customer Engineer |
| **Forward Deployed AI Engineer** | Build (LLM-specific) | Agents, RAG, evals, prompt/context engineering, cost | FDE – Applied AI (Anthropic), FDE (OpenAI), AI Deployment Engineer |
| **Forward Deployed PM (FDPM)** | Land | Use-case selection, success metrics, roadmap feedback loop | Forward Deployed PM, FD AI PM |
| **Deployment Strategist** | Land + Understand | The "why/what", adoption, exec relationship | Deployment Strategist (Palantir "Echo"), Technical Deployment Lead (Anthropic) |
| **Forward Deployed SME** | Understand | Domain workflows, ground-truth labels, eval rubrics, compliance | Domain Expert, Clinical/Finance/Legal AI Specialist (titles vary) |

Details, day-in-the-life notes, and interview formats: [docs/roles.md](docs/roles.md)

## Skill tree

**▶ [Open the interactive skill tree](https://osisdie.github.io/fde-atlas/)** (or open `site/index.html` locally). It covers 35 skills in 4 tiers, with role filters, prerequisite links, curated resources, and progress tracking saved in your browser.

| Tier | Theme | Example skills |
|---|---|---|
| **T1 Foundations** | Can build and communicate | Python & APIs, SQL, LLM fundamentals, prompt/context engineering, technical writing, domain fluency |
| **T2 Builder** | Can build an AI system | Tool use, RAG & hybrid retrieval, agents, MCP, enterprise integration, discovery, decomposition, security basics |
| **T3 Deployer (FDE)** | Can land it at a customer | Evals, prod hardening, cost engineering, scoping & baselines, pilot design, adoption, ROI, compliance |
| **T4 Advanced AI FDE** | Can run mission-critical programs | Ontology / semantic layer (Palantir-style), multi-agent autonomy ladder, mission-critical (gov/air-gapped) deployments, field → product loop |

## Learning path

A 6-stage path that combines the [Anthropic Claude FDE path](docs/curricula.md#anthropic-claude-fde-path) (tooling plus delivery) with the [Interview Kickstart FDE program](docs/curricula.md#interview-kickstart-fde-program) (23-week build plus interview prep), and adds the gaps both leave open.

1. **Foundations**: LLM capabilities and limits, Python/API, prompt and context engineering
2. **Build**: tool use, RAG, agents, MCP, AI-assisted coding
3. **Prove**: evals, observability, safety, cost
4. **Land**: discovery, scoping, SoW, pilot, baseline, adoption, ROI
5. **Harden**: security review, compliance, RBAC, multi-tenant, handover
6. **Advance**: ontology-driven AI (Palantir AIP-style), autonomy ladder, field → product

Each stage has goals, resources, and a portfolio project: [docs/learning-path.md](docs/learning-path.md)

## Reference curricula

| | Anthropic · Claude FDE path | Interview Kickstart · FDE program |
|---|---|---|
| Access | Claude Partner Network members (most courses also free on Anthropic Academy) | Paid, live cohort |
| Length | ~11 courses, ~9.5 h self-paced | 23 weeks, ~10–14 h/week |
| Focus | Claude platform, Claude Code, MCP, Skills, **plus 2 delivery courses** | Agentic AI engineering → FDE delivery → 6 weeks interview prep |
| Leads to | Claude Certified Developer – Foundations exam | Portfolio and capstone (7 enterprise engagement options) |
| Gap | Evals, security, cost, timed case rounds | Vendor-neutral and broad, so less depth on any one platform |

Full breakdown: [docs/curricula.md](docs/curricula.md)

## Job market snapshot (Nov 2026)

- **Volume:** aggregators count about **1.2k open FDE roles at about 480 companies** (late Nov 2026). The most active hirers are OpenAI, Palantir, Databricks, Deloitte, and Scale AI.
- **Pay (US, posted base ranges):** Anthropic $200K–$320K · OpenAI $185K–$300K+ · Scale AI $184K–$293K · Ramp $189K–$330K · Glean $160K–$270K · Palantir FDSE $135K–$200K (plus RSUs). Medians: about $185K base, about $225K TC.
- **FD PM:** $150K–$255K in posted ranges. **Deployment Strategist:** about $110K–$190K.

Sources, caveats, and per-role tables: [docs/jobs-2026-11.md](docs/jobs-2026-11.md) · Interview formats: [docs/interview.md](docs/interview.md)

## Repo layout

```
fde-atlas/
├── README.md / README.zh-TW.md   # this page (EN / 繁中)
├── site/index.html               # interactive skill tree (single file, GitHub Pages)
├── docs/
│   ├── learning-path.md          # 6-stage path + portfolio projects
│   ├── roles.md                  # FDE / FD AI Eng / FDPM / Strategist / SME
│   ├── curricula.md              # Anthropic path vs Interview Kickstart, gap analysis
│   ├── jobs-2026-11.md           # market snapshot with sources
│   ├── interview.md              # decomposition, case, system design, behavioral
│   ├── resources.md              # curated links
│   └── insights.md               # the long-form take
└── .github/workflows/pages.yml   # deploys site/ to GitHub Pages
```

## Contributing

PRs welcome, especially new job snapshots, interview reports, Chinese translations of the docs, and new skill nodes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Code (`site/`, workflows): MIT. See [LICENSE](LICENSE).

> This repo isn't affiliated with Anthropic, Palantir, Interview Kickstart, or any employer listed here. Course outlines are summarized from public pages and secondary write-ups as of 2026-11-29 and may change.
