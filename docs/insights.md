# Insights: what the FDE boom actually means

*As of 2026-11-29. Opinionated. PRs with counter-evidence welcome.*

## Contents

1. [The gap FDEs close](#1-the-gap-fdes-close)
2. [The role is a bundle of three axes](#2-the-role-is-a-bundle-of-three-axes)
3. [Curricula teach Build; interviews test Understand and Land](#3-curricula-teach-build-interviews-test-understand-and-land)
4. [Evals are the FDE's contract](#4-evals-are-the-fdes-contract)
5. [Good FDE vs. glorified services](#5-good-fde-vs-glorified-services)
6. [What "advanced AI FDE" means (Palantir-style)](#6-what-advanced-ai-fde-means-palantir-style)
7. [Career strategy by starting point](#7-career-strategy-by-starting-point)
8. [What to watch in 2027](#8-what-to-watch-in-2027)

---

## 1. The gap FDEs close

Every jump in model capability makes the distance between *what the model can do* and *what an enterprise actually runs in production* bigger. That distance is made of:

- **Context**: proprietary data, tribal knowledge, undocumented workflows
- **Plumbing**: SSO, legacy APIs, data residency, network boundaries
- **Trust**: evals, security reviews, compliance, change management
- **Proof**: a baseline, a measured delta, a budget owner who believes it

You can't buy these off the shelf. Someone has to sit in the customer's environment and build them. Palantir learned this in the 2010s with government and industrial customers. AI labs relearned it from 2024 to 2026, when enterprise pilots stalled at the "cool demo" stage. **The FDE is the human API between a general-purpose model and a specific organization.**

## 2. The role is a bundle of three axes

| Axis | Question it answers | Market title that specializes in it |
|---|---|---|
| **Build** | Can we make it work, reliably, in their stack? | FDE, FD AI Engineer |
| **Understand** | What does "good" mean in this domain? | FD SME / Domain Expert |
| **Land** | Will people use it, and can we prove value? | FD PM, Deployment Strategist, Technical Deployment Lead |

Palantir formalized the pairing early: an engineer ("Delta") and a strategist ("Echo") work as a two-person cell. Anthropic now pairs FDEs with Technical Deployment Leads. As the market grows, the bundle keeps splitting into separate titles. The career-relevant consequence:

> **You don't need all three axes. You need one primary axis that is excellent, a second that is credible, and enough of the third to avoid being a bottleneck.**

## 3. Curricula teach Build; interviews test Understand and Land

| | Build | Understand | Land |
|---|---|---|---|
| Anthropic Claude FDE path (~575 min) | ~475 min | ~0 | ~100 min |
| Interview Kickstart FDE (23 wks) | wks 1–12, 15–16 | partial (capstone domains) | wks 13–14, 17 |
| **What interviews test** | coding (often *without* AI help), system design | domain ramp-up, "become technical in a domain you've never touched" | decomposition, case rounds, procurement/security sim, behavioral under pressure |

Gaps that more than one write-up calls out as missing from the official path: **evals and failure diagnosis, security and data handling, cost forecasting, post-pilot operations, timed decomposition rounds, and live stakeholder pressure.** These gaps are your edge. Most candidates with the badge haven't practiced them.

## 4. Evals are the FDE's contract

In traditional software, the spec is the contract. In LLM deployments, **the eval suite is the contract**:

1. Capture a **baseline** before building, i.e. how the human process performs today. Both the Anthropic delivery course and the IK curriculum stress this.
2. Agree on **success measures** with the budget owner, written down.
3. Turn domain experts' judgment into **rubrics and golden sets** (this is the SME's leverage).
4. Wire evals into CI as **deploy gates**, then reuse them in the handover.

If you can only get great at one technical skill beyond "can build an agent", make it evals. It's where Build, Understand, and Land meet.

## 5. Good FDE vs. glorified services

The failure mode is real: FDE teams that never feed back into the product turn into low-margin consulting with a fancier title. Signals to check before joining:

| Healthy FDE org | Services in disguise |
|---|---|
| Field patterns become product features (Palantir: FDE work → Foundry/AIP primitives) | Every engagement is bespoke, forever |
| FDEs have a path to product/eng leadership | FDEs are measured only on billable hours/renewals |
| Reusable assets: templates, MCP servers, eval harnesses | Code lives in customer repos and is never generalized |
| Engagements are time-boxed, with a handover | FDE becomes the permanent ops team |

Ask in interviews: *"What's one product feature that started as an FDE hack?"*

## 6. What "advanced AI FDE" means (Palantir-style)

The frontier isn't "a better chatbot". It's **agents acting on governed enterprise data**:

- **Ontology / semantic layer**: model the business (objects, links, actions) once, then let humans *and* agents operate on it with permissions attached. Palantir's Ontology + AIP is the reference design. Semantic layers, MCP servers, and knowledge graphs are the open-stack equivalents.
- **Autonomy ladder**: suggest → draft → act with approval → act and report → fully autonomous. Each rung needs its own evals, audit trails, and rollback.
- **Mission-critical deployment**: on-prem, air-gapped, FedRAMP/IL-level environments, and OT/industrial networks, where you can't just call a hosted API.
- **Multi-tenant platforms**: per-tenant MCP servers, RBAC through to tool calls, and data isolation you can prove.
- **Economics**: cost per resolved task, caching and batching strategy, and model routing. This is where the gross margin of an AI product actually gets decided.

## 7. Career strategy by starting point

| You are… | Primary axis to lean on | Biggest gap to close | First portfolio project |
|---|---|---|---|
| Backend / full-stack SWE | Build | Land (discovery, scoping, ROI) | Agent + eval suite + a written pilot plan with baseline |
| ML / data engineer | Build (AI) | Integration + Land | RAG over messy enterprise data, with evals and cost per query |
| Solutions architect / SE | Land | Production Build | Ship a multi-tenant MCP server with RBAC |
| PM / consultant | Land | Enough Build to prototype | Claude Code-built prototype + eval rubric + adoption plan |
| Domain expert (clinician, finance, legal, manufacturing) | Understand | Build basics + evals | Golden set + rubric for your domain; LLM-judge calibrated to your judgment |

The scarcest profile, in Taiwan and globally, is **domain expert + can build + can run evals**. The tools have become easy enough that a strong SME can get to "credible builder" in months. A strong engineer usually takes years to get to "trusted domain voice".

## 8. What to watch in 2027

- **Certification layering**: vendor badges (Claude Certified Developer → Professional → Frontier Deployed Engineer) will become table stakes for partner firms, but won't separate candidates.
- **FDE at the SI layer**: Deloitte, Accenture, and others are already among the top hirers. Expect "FDE" to become an SI job family, with more volume and lower pay than at the labs.
- **Agents doing FDE work**: coding agents compress the Build axis, which pushes value further toward Understand and Land. The more AI writes the integration code, the more the human's job is judgment, trust, and adoption.
- **Pricing shifts to outcomes**: as deployments mature, more contracts will price on resolved tasks or outcomes, which makes evals and ROI measurement even more central.

---

Sources and data: see [jobs-2026-11.md](jobs-2026-11.md), [curricula.md](curricula.md), [resources.md](resources.md).
