# Reference curricula

*Snapshot 2026-11-29. Both outlines may change, so check the original pages.*

## Contents

- [Anthropic Claude FDE path](#anthropic-claude-fde-path)
- [Interview Kickstart FDE program](#interview-kickstart-fde-program)
- [Side-by-side and gap analysis](#side-by-side-and-gap-analysis)

---

## Anthropic Claude FDE path

- **URL:** <https://anthropic-partners.skilljar.com/path/claude-fde> (partner login required)
- **Access:** Claude Partner Network members. Most courses are also free on the public Anthropic Academy.
- **Size:** ~11 self-paced items, ~575 min (~9.5 h). It shares 9 courses with the Claude Developer path, so if you've finished that, about 100 min is new.
- **Leads to:** Claude Certified Developer – Foundations exam (reported at $125/attempt), then Professional tiers. A separate, nomination-only *Frontier Academy* leads to Claude Resident Engineer → Claude Frontier Deployed Engineer badges.

> ⚠️ The path page is login-walled. The list below is reconstructed from three secondary write-ups ([nowucca](https://nowucca.com/research/anthropic-fde-learning-path/), [fdeinterviews](https://fdeinterviews.com/blog/anthropic-claude-forward-deployed-engineer-learning-path), [aicodex](https://www.aicodex.to/articles/claude-fde-learning-path)). They agree on titles and total time but differ on which courses are public.

| # | Course | Min | Block | Public? |
|---|---|---|---|---|
| 1 | AI Capabilities and Limitations | 60 | Core | ✅ |
| 2 | AI Fluency for Builders | 45 | Core | ✅ |
| 3 | Claude Platform and Model Foundations | 60 | Core | 🔒 partner |
| 4 | Choosing the right Claude model | 10 | Core | sources disagree |
| 5 | Claude Platform 101 | 90 | Building | ✅ |
| 6 | Claude Code 101 | 60 | Building | ✅ |
| 7 | Claude Code in Action | 60 | Building | ✅ |
| 8 | Introduction to Model Context Protocol | 60 | Building | ✅ |
| 9 | Introduction to agent skills | 30 | Building | ✅ |
| 10 | **Delivery Methodology** | 40 | Delivering the pilot | 🔒 partner |
| 11 | **Driving enterprise adoption of Claude** | 60 | Delivering the pilot | 🔒 partner |

**The two FDE-specific courses** (what makes it an *FDE* path rather than a developer path):

- *Delivery Methodology*: qualify the use case → agree on success measures and **capture a baseline before building** → ship a first slice → plan the first wave of users → manage risk.
- *Driving enterprise adoption*: activation → enablement → launch → scale → find the next workload.
- The output is a **written pilot plan** (use case, pilot design, ROI measurement, a champion who owns it), not a demo.

**Not covered (per the write-ups):** evals and failure diagnosis, security and data handling, cost forecasting, post-pilot operations, timed case/decomposition rounds, coding without an assistant. Suggested free add-ons: Anthropic Academy's *Introduction to evals* and *Tool use with the Messages API*.

## Interview Kickstart FDE program

- **URL:** <https://interviewkickstart.com/courses/forward-deployed-engineering>
- **Format:** 23 weeks, live, runs alongside a full-time job. One guided build per week. Taught by FDEs/AI engineers from Microsoft, AWS, Databricks, and others.
- **Audience:** SWEs, SAs/SEs/Customer Engineers, MLEs, data folks, TPMs and EMs who still code. Python is required. Prior ML experience is not.

| Block | Weeks | Modules (live project) |
|---|---|---|
| **AI Engineering Spine** | 1 | Agentic AI Foundations & Reflex Agents (CRM Lead Qualifier) |
| | 2–3 | RAG-Powered Knowledge Agents: LCEL, multi-turn RAG, Precision@K, groundedness (IT Support Assistant) |
| | 4 | Multi-Agent Systems, Planner–Executor–Critic, LangGraph (Travel Planner) |
| | 5 | Conversational & Multimodal Agents: STT→LLM→TTS, HITL (Voice e-commerce) |
| | 6 | Agent Communication Protocols: MCP, A2A, ACP (Negotiation Simulator) |
| | 7 | Hybrid Search & Retrieval: SPLADE + BGE + RRF, Qdrant, HNSW |
| | 8 | Observability, Evaluation & Safety: LangSmith, DeepEval, Guardrails, Presidio PII |
| | 9 | Fine-Tuning & Domain Adaptation: LoRA/QLoRA, TRL SFT (Healthcare Q&A) |
| | 10–11 | Capstone: Enterprise Multi-Agent System |
| **AI-Assisted Coding** | 12 | Pair Programming with Claude: Claude Code, Skills, Projects |
| **FDE Spine** | 13 | Customer Discovery & Scoping: FDE vs SWE/SA/MLE, 90-min discovery script, RACI |
| | 14 | SoW, Pricing & Solution Architecture: 4-milestone estimation, acceptance criteria, IP/data clauses |
| | 15 | Production Agents: OpenAI Agents SDK + AWS Bedrock AgentCore |
| | 16 | APIs, MCP Servers & RBAC: per-tenant MCP, OAuth 2.0 / Entra |
| | 17 | Evals, Observability & Handover: autonomy ladder, SOC 2/HIPAA/FedRAMP/GDPR, evals as CI gates, incident drill |
| **Interview Prep** | 18–21 | Agentic AI System Design (research agents, text-to-SQL, shared memory) |
| | 22 | Decomposition & Case Study: Palantir-style case round, AI pair-coding, architecture interrogation |
| | 23 | Behavioral & Procurement–Security: STAR+, 16 FDE prompts, security bank, recruiter plan |

**Capstone options:** ClaimSense AI (auto insurance claims), PriorAuth AI (hospital prior-authorization), AI Finance Assistant, Content Marketing Assistant, Call Center Intelligence, Multi-Agent Support, or bring your own. Alternate stacks: Google ADK + Vertex, Claude Agent SDK + Azure AI Foundry.

## Side-by-side and gap analysis

| Topic | Anthropic path | IK program | Covered in this repo |
|---|---|---|---|
| LLM fundamentals & model choice | ✅ | ✅ | [T1 skills](../site/index.html) |
| Tool use / agents / MCP / skills | ✅ (Claude-specific) | ✅ (multi-vendor) | T2 |
| RAG & hybrid retrieval | – | ✅ | T2 |
| **Evals** | ❌ | ✅ wk 8, 17 | T3 + [learning path stage 3](learning-path.md#stage-3--prove) |
| Fine-tuning | – | ✅ | T3 (optional) |
| Discovery, scoping, SoW | partial | ✅ | T2–T3 |
| Baseline / pilot / adoption | ✅ (the strongest part) | ✅ | T3 |
| Security, RBAC, compliance | ❌ | ✅ | T2–T3 |
| Cost engineering | ❌ | partial | T3 |
| Ontology / semantic layer (Palantir-style) | ❌ | ❌ | **T4** |
| Field → product feedback | ❌ | ❌ | **T4** |
| Interview drills | ❌ | ✅ 6 weeks | [interview.md](interview.md) |

**Takeaway:** use the Anthropic path for platform fluency and the delivery mindset (most of it is free). Use the IK outline as a syllabus, even if you don't enroll. Fill T4 with Palantir docs and real projects.
