# Learning path: 6 stages from builder to advanced AI FDE

Each stage lists **goals**, **resources**, and **a portfolio artifact**. By stage 4 you'll have something to show in interviews. Skill IDs match the [interactive skill tree](../site/index.html).

## Contents

- [Stage 1 · Foundations](#stage-1--foundations)
- [Stage 2 · Build](#stage-2--build)
- [Stage 3 · Prove](#stage-3--prove)
- [Stage 4 · Land](#stage-4--land)
- [Stage 5 · Harden](#stage-5--harden)
- [Stage 6 · Advance](#stage-6--advance)
- [Suggested timelines](#suggested-timelines)

---

## Stage 1 · Foundations

**Skills:** `py` Python & APIs · `sql` SQL & data modeling · `llm` LLM fundamentals · `prompt` Prompt & context engineering · `aicode` AI-assisted coding · `write` Technical writing · `domain` Domain fluency

**Goals**
- Explain where LLMs fail (hallucination, context limits, non-determinism) to a non-technical exec in 2 minutes.
- Call a model API with structured output, streaming, and retries.
- Use a coding agent (e.g. Claude Code) to scaffold, test, and refactor a small service.

**Resources**
- Anthropic Academy (free): *AI Capabilities and Limitations*, *AI Fluency for Builders*, *Claude Platform 101*, *Claude Code 101 / in Action*. See <https://anthropic.skilljar.com/>
- [Anthropic prompt engineering interactive tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [Claude docs](https://docs.claude.com/)

**Portfolio:** a one-page "LLM limits" brief written for a fictional customer exec.

## Stage 2 · Build

**Skills:** `tools` Tool use · `rag` RAG & hybrid retrieval · `agents` Agent orchestration · `mcp` MCP servers & skills · `integ` Enterprise integration · `pipe` Data pipelines · `sec` Security basics · `discover` Customer discovery · `decomp` Problem decomposition

**Goals**
- Build an agent that uses 3+ tools against a real (or realistic) API with OAuth.
- Build RAG over messy documents (PDFs, tables, permissions) with hybrid search.
- Wrap an internal system as an MCP server.
- Run a 30-minute discovery interview and write up the problem statement.

**Resources**
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/), plus Anthropic Academy *Introduction to MCP* and *Introduction to agent skills*
- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents)
- [LangGraph docs](https://langchain-ai.github.io/langgraph/) (if you go multi-vendor)
- Book: *The Mom Test* (Rob Fitzpatrick) for discovery interviews

**Portfolio:** "Support desk agent": RAG + tools + MCP, deployed in a container, with a README written for a customer.

## Stage 3 · Prove

**Skills:** `evals` Evals & LLM-as-judge · `obs` Observability · `cost` Cost & capacity engineering · `ft` Fine-tuning (optional)

**Goals**
- Build a golden set (50–200 cases) from real failures. Calibrate an LLM judge against human labels.
- Gate deploys on eval regressions in CI.
- Report cost per resolved task, and cut it with caching, routing, or batching.

**Resources**
- [Your AI product needs evals (Hamel Husain)](https://hamel.dev/blog/posts/evals/)
- [Patterns for building LLM-based systems (Eugene Yan)](https://eugeneyan.com/writing/llm-patterns/)
- Anthropic Academy: *Introduction to evals*
- Book: *AI Engineering* (Chip Huyen)

**Portfolio:** add an eval harness, CI gate, trace dashboard, and cost report to your Stage 2 project.

## Stage 4 · Land

**Skills:** `scope` Scoping, SoW & baselines · `pilot` Pilot design & first slice · `adopt` Enterprise adoption · `roi` ROI & exec storytelling · `workflow` Workflow redesign

**Goals**
- Write a pilot plan: use case, baseline, success measures, first slice, first users, champion, risks.
- Write a SoW with acceptance criteria tied to evals.
- Present a 5-slide ROI readout to a "CFO".

**Resources**
- Anthropic Claude FDE path: *Delivery Methodology*, *Driving enterprise adoption of Claude* (partner access)
- Interview Kickstart syllabus weeks 13–14 (as a checklist even if you don't enroll), see [curricula.md](curricula.md#interview-kickstart-fde-program)

**Portfolio:** **pilot plan + SoW + ROI deck** for your Stage 2 project. In FDE interviews this often counts for more than the code.

## Stage 5 · Harden

**Skills:** `prod` Production hardening · `comply` Compliance & governance · `rbac` Multi-tenant & RBAC · `handover` Handover & operations

**Goals**
- Pass a mock security review: data flow diagram, PII handling, prompt-injection defenses, tool scopes.
- Support multiple tenants with RBAC enforced down to tool calls.
- Write a runbook and incident drill. Hand over to a "customer ops team".

**Resources**
- [OWASP GenAI Security Project (LLM Top 10)](https://genai.owasp.org/)
- Your cloud's well-architected framework (AWS / GCP / Azure)

**Portfolio:** threat model + multi-tenant MCP server with RBAC + runbook.

## Stage 6 · Advance

**Skills:** `ontology` Ontology / semantic layer · `autonomy` Multi-agent & autonomy ladder · `mission` Mission-critical deployment · `loop` Field → product loop · `lead` Leading FDE programs

**Goals**
- Model a business domain as objects, links, and actions. Let agents act on it with permissions and audit.
- Design an autonomy ladder (suggest → draft → act-with-approval → act-and-report) with evals per rung.
- Plan a deployment for an air-gapped or regulated environment (self-hosted models, no egress).
- Turn three field engagements into one reusable product feature or template.

**Resources**
- [Palantir Foundry docs: Ontology](https://www.palantir.com/docs/foundry/ontology/overview/) and [AIP](https://www.palantir.com/docs/foundry/aip/overview/)
- [Palantir blog](https://blog.palantir.com/) (FDSE / Deployment Strategist posts)
- [Hugging Face Learn](https://huggingface.co/learn) (self-hosted / open models)

**Portfolio:** "Ontology-backed operations agent" design doc + prototype.

## Suggested timelines

| Starting point | Stages 1–2 | Stage 3 | Stage 4 | Stage 5 | Stage 6 |
|---|---|---|---|---|---|
| Experienced SWE | 3–4 wks | 3 wks | 3 wks | 2 wks | ongoing |
| SA / SE / consultant | 6–8 wks | 4 wks | 1–2 wks | 3 wks | ongoing |
| Domain expert / PM | 10–12 wks | 4 wks | 2 wks | 3 wks | ongoing |

At 8–10 h/week. Stage 6 is a career-long practice, not a course.
