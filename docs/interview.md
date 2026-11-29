# FDE interviews

## Contents

- [Typical loop](#typical-loop)
- [Decomposition round](#decomposition-round)
- [AI system design round](#ai-system-design-round)
- [Customer / case round](#customer--case-round)
- [Behavioral](#behavioral)
- [Practice prompts](#practice-prompts)
- [Further reading](#further-reading)

---

## Typical loop

| Round | What it tests | Common at |
|---|---|---|
| Recruiter + hiring manager | motivation, travel tolerance, customer-facing history | all |
| Coding (sometimes **no AI assistant**) | practical coding, APIs, data wrangling, debugging | OpenAI, Palantir, startups |
| **Decomposition** | breaking an ambiguous real-world problem into a plan | Palantir (signature), many copycats |
| AI system design | agents/RAG/evals for an enterprise scenario | AI labs, AI startups |
| Customer / case role-play | discovery questions, pushback, scoping | Anthropic, OpenAI, strategist roles |
| Procurement / security sim | data handling, compliance answers, risk trade-offs | enterprise-facing teams |
| Behavioral | ownership, ambiguity, conflict with customers | all |

Palantir doesn't publish a fixed loop. Details come from candidate reports.

## Decomposition round

~60 minutes, little or no code. Example: *"A hospital network says nurses spend too much time on paperwork. Fix it."*

A structure that works:

1. **Clarify the outcome**: who is the customer, what does success look like, what's the metric today (baseline)?
2. **Map the workflow**: actors, steps, systems, data. Find where time or errors actually go.
3. **Slice**: pick the smallest valuable first slice. Say what you are *not* doing.
4. **Design**: data sources → processing → model/agent → human checkpoint → integration back into their tools.
5. **Risks**: data access, privacy (PHI), change management, failure modes, how you'd evaluate.
6. **Rollout**: pilot group, success measures, timeline, what happens at handover.

Narrate trade-offs out loud. Interviewers grade the *process*.

## AI system design round

Checklist to touch on:

- Retrieval strategy (hybrid search, chunking, freshness, permissions-aware retrieval)
- Agent pattern (single agent + tools vs. planner/executor, where the human approves)
- **Evals**: golden set, LLM-as-judge calibrated against SMEs, regression gate in CI
- Guardrails: PII redaction, prompt-injection defenses, tool permission scopes
- Cost and latency: caching, model routing, batch vs. interactive, cost per task
- Observability: traces, feedback capture, incident runbook
- Multi-tenancy and RBAC: per-tenant data isolation down to tool calls

## Customer / case round

- Lead with **questions**, not solutions (*The Mom Test* mindset).
- Push back on a bad use case politely, with a better alternative.
- Write the success metric and baseline down *before* proposing a build.
- Close with a concrete next step and owner.

## Behavioral

Use STAR, and add **what you learned and changed afterwards**. Have stories ready for:

- A customer who was wrong about what they needed
- Shipping something under hard constraints (security, legacy, deadline)
- A failed deployment and what you did next
- Turning field work into reusable product/tooling
- Disagreeing with your own company on behalf of the customer

## Practice prompts

1. A regional insurer wants to cut claim-processing time by 50%. Decompose.
2. Design an agent that answers HR policy questions for 40k employees across 12 countries.
3. The customer's CISO says "no data leaves our VPC". What changes in your architecture?
4. Your pilot hit 92% accuracy on evals but users stopped using it after two weeks. Diagnose.
5. Estimate the monthly LLM cost of a support agent handling 200k tickets/month, and cut it by 60%.
6. A manufacturing plant wants "AI for quality". You've never worked in manufacturing. Run the first 30 minutes of discovery.

## Further reading

- [FDE Interview: The Definitive 2026 Guide (Harvard FAS Career Services)](https://careerservices.fas.harvard.edu/blog/2026/08/01/forward-deployed-engineer-interview-the-definitive-2026-guide-fde/)
- [Exponent: Palantir FDE interview guide](https://www.tryexponent.com/guides/palantir-forward-deployed-engineer-interview)
- [Exponent: Palantir Deployment Strategist interview](https://www.tryexponent.com/guides/palantir-deployment-strategist-interview)
- [fdeinterviews: what the Claude FDE path doesn't cover](https://fdeinterviews.com/blog/anthropic-claude-forward-deployed-engineer-learning-path)
