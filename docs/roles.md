# The FDE role family

## Contents

- [Overview](#overview)
- [Forward Deployed Engineer (FDE / FDSE)](#forward-deployed-engineer-fde--fdse)
- [Forward Deployed AI Engineer](#forward-deployed-ai-engineer)
- [Forward Deployed PM (FDPM)](#forward-deployed-pm-fdpm)
- [Deployment Strategist / Technical Deployment Lead](#deployment-strategist--technical-deployment-lead)
- [Forward Deployed SME / Domain Expert](#forward-deployed-sme--domain-expert)
- [Adjacent roles](#adjacent-roles)
- [How the roles pair up](#how-the-roles-pair-up)

---

## Overview

| Role | Build | Understand | Land | Key T3–T4 skills |
|---|:-:|:-:|:-:|---|
| FDE / FDSE | ●●● | ●○○ | ●●○ | prod hardening, integration, decomposition |
| FD AI Engineer | ●●● | ●○○ | ●●○ | evals, agents, cost, security |
| FD PM | ●○○ | ●●○ | ●●● | scoping, baselines, ROI, field → product |
| Deployment Strategist | ●○○ | ●●○ | ●●● | discovery, adoption, exec storytelling |
| FD SME | ●○○ | ●●● | ●●○ | workflow redesign, eval rubrics, compliance |

## Forward Deployed Engineer (FDE / FDSE)

- **Origin:** Palantir's *Forward Deployed Software Engineer*, nicknamed "Delta".
- **Owns:** the *how*, meaning technical execution in the customer's environment: data integration, pipelines, apps, production hardening.
- **Day to day:** on-site or embedded in the customer's Slack. Writes code in whatever stack the customer has. Debugs auth, networking, and data quality. Demos weekly.
- **Interview signature:** the decomposition round (60 min). You get a vague real-world problem and break it into parts, with little or no code.
- **Who hires:** Palantir, OpenAI, Databricks, Scale AI, Ramp, Glean, Deloitte, many vertical-AI startups.

## Forward Deployed AI Engineer

- **Examples:** *Forward Deployed Engineer, Applied AI* (Anthropic), *Forward Deployed Engineer* (OpenAI).
- **Owns:** production applications built on frontier models for strategic customers: agents, RAG, tool/MCP integration, evals, guardrails, cost.
- **Anthropic posting signals:** "embeds directly with our most strategic customers", 4+ years in a technical customer-facing role or SWE with consulting experience, ~25% travel, paired with a Technical Deployment Lead.
- **The difference from a classic FDE:** you work with non-deterministic systems, so evals and failure diagnosis replace a lot of traditional QA.

## Forward Deployed PM (FDPM)

- **Owns:** which problem to solve, how to measure success, and getting field learnings into the product roadmap.
- **Postings describe it as:** "part product manager, part implementation consultant, part pre/post-sales engineer" (Talkdesk). Some are consulting-style, embedded in client product teams (Caylent, 7+ yrs PM).
- **Who hires:** Fireworks AI, Intercom, Hightouch, OneSchema, Doss, Raydar, Talkdesk, Caylent, and others (see [jobs](jobs-2026-11.md)).
- **Edge:** PMs who can prototype with coding agents and write eval rubrics.

## Deployment Strategist / Technical Deployment Lead

- **Origin:** Palantir's *Deployment Strategist*, nicknamed "Echo". It pairs with the Delta: Echo owns **adoption** and the *why/what*, Delta owns the *how*.
- **Interview signature:** tests whether you can **become technical inside a domain you've never touched**, through case studies, stakeholder role-play, and written exercises.
- **Anthropic equivalent:** *Technical Deployment Lead*, paired with FDEs in Applied AI.
- **Background:** consulting, ops, product, military/government, domain specialists.

## Forward Deployed SME / Domain Expert

- **Titles vary:** "Domain Expert", "AI Specialist – Healthcare/Finance/Legal", "Clinical AI Lead", "Solutions Consultant (Industry)".
- **Owns:** what "correct" means. Builds golden sets, eval rubrics, workflow maps, and compliance interpretation. Translates between practitioners and engineers.
- **Why it's growing:** LLM output quality can only be judged by people who know the domain. Every serious eval program needs SMEs, and labs and vertical-AI startups hire them directly.
- **Fastest upgrade path:** learn enough Build (Python, prompt and context engineering, LLM-as-judge) to turn your judgment into automated evals.

## Adjacent roles

| Role | Overlap with FDE | Key difference |
|---|---|---|
| Solutions Architect / Sales Engineer | customer-facing technical | mostly pre-sale, rarely owns prod code |
| Customer Engineer (Google etc.) | customer-facing technical | broader portfolio, less embedded |
| Applied AI / AI Engineer | builds LLM apps | internal product focus, less customer time |
| Implementation / Professional Services | delivers at customer | config over code, less product influence |
| Solutions Consultant (SI firms) | domain + delivery | billable-hours model, less product feedback |

## How the roles pair up

```
          ┌──────────────── Customer org ────────────────┐
          │  Exec sponsor   Budget owner   Practitioners │
          └────────▲──────────────▲───────────────▲──────┘
                   │              │               │
      Deployment Strategist ── FD PM ────── FD SME
        (why / adoption)   (what / metrics) (what "good" means)
                   │              │               │
                   └──── FDE / FD AI Engineer ────┘
                          (how / build / evals)
                                  │
                         Product & research teams  ◀── field feedback loop
```

Sources: [jobs-2026-11.md](jobs-2026-11.md#sources).
