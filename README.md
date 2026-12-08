<div align="center">
  <h1>Yasser Ahmed Raafat</h1>
  <h3>AI Engineer — Frontier Model Evaluation &amp; Post-Training</h3>
  <p>
    <a href="https://yasserra-fat.github.io/Portfolio/">Portfolio</a> ·
    <a href="https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/">LinkedIn</a> ·
    <a href="mailto:yasserwork123@gmail.com">Email</a>
  </p>
  <p><strong>5 years in software engineering · 3+ years in AI / ML / GenAI</strong></p>
</div>

I work on the engineering that makes AI systems dependable: **evaluating model behavior, giving agents the right context, and controlling how they use tools and change software.** I care about the gap between a model producing a plausible answer and a system completing the right task—with evidence that it did.

My work combines frontier-model evaluation and post-training with hands-on system architecture: code intelligence, retrieval, multi-agent orchestration, MCP integrations, backend engineering, and operational automation.

## Current focus

**Alignerr — Senior AI Engineer** · June 2025–Present  
*Previously also engaged as an AI Engineer on contract from January 2025.*

Working across frontier-model evaluation and post-training. The engineering lens I bring is task-level behavior: instruction adherence, correctness under constraints, context use, tool-use behavior, and whether the final result satisfies the actual task—not merely whether the response sounds convincing.

## Selected systems

### CoreFusion — AI development environment | Private R&D

I am developing CoreFusion around a problem that prompt-only coding tools often leave unresolved: **an agent cannot make reliable code changes if it does not understand how the repository fits together.** Finding textually similar files is not the same as understanding symbols, dependencies, and the impact of a change.

The system is built around a context and execution pipeline:

1. **Index the project.** A `UniversalRAGIndex` built around FastAPI and SQLAlchemy brings source code and documentation into a shared retrieval layer.
2. **Recover structure, not just text.** Symbol relationships, dependency links, and task-specific impact sets help determine which parts of the codebase matter for a change.
3. **Plan with bounded agents.** An orchestrator decomposes work into smaller responsibilities instead of relying on one unconstrained agent to inspect, plan, edit, and validate everything.
4. **Make change intent explicit.** Change contracts distinguish `as_is` (preserve behavior), `rename` (change identity without changing semantics), and `tweak` (intentionally alter behavior).
5. **Keep execution inspectable.** Tool access, MCP connections, sandbox boundaries, tests, and reusable project notes are treated as parts of the workflow—not afterthoughts.

The implementation and research span Anthropic tooling, Claude Code, OpenRouter, MCP, tool-calling models, code/document retrieval, and a Book-RAG / symbol-graph direction for preserving project knowledge.

```mermaid
flowchart TD
    A[Engineering task] --> B[Scope and change contract]
    B --> C[Context planner]
    D[Source and documentation index] --> C
    E[Symbol graph and dependency impact] --> C
    C --> F[Orchestrator and specialist agents]
    F --> G[Permissioned tools and sandbox]
    G --> H[Tests, evidence and change review]
    H -->|Insufficient context or failed check| C
```

### AI operations automation — client delivery

Designed and implemented an AI-assisted operations platform for a legal-workflow environment. Rather than treating AI as a chat window, the system connects the records, communication channels, and operational actions that staff work across every day.

**Operational flow**

`Case numbers → scheduled portal collection → normalized case records → agent workflows → staff tools, chat and analytics`

The delivered system brings together:

- **Case monitoring:** twice-daily collection from external case portals using case numbers, including related incidents and reports.
- **Business integrations:** Gmail, Google Drive, and WhatsApp workflows, with MCP-based tool access.
- **Agent orchestration:** task-specific agents and multiple model providers, including GPT-5 for reasoning workflows.
- **Multimodal interaction:** Gemini image understanding and Gemini Flash speech-to-text / text-to-speech capabilities.
- **Operational interface:** conversational UI, streaming responses over SSE, and case/activity analytics.
- **Production backend:** FastAPI, PostgreSQL, and VPS deployment.

The key engineering work was making the pieces operate as one workflow: collect external information, turn it into usable context, run the appropriate AI steps, and return results through the systems people already use. Client-identifying information is intentionally excluded.

## Engineering principles

| Problem | Design response |
|---|---|
| An agent sees too much or misses relevant code | Retrieve against symbols, dependencies, documentation, and task-specific impact—not embeddings alone. |
| A model is given broad, ambiguous authority | Decompose work into bounded agents, explicit change contracts, and permissioned tools. |
| A successful-looking response hides a bad result | Define task criteria, inspect failure modes, and verify outputs with tests or other concrete evidence. |
| A demo works but cannot be operated | Design integrations, data flow, access boundaries, observability, and deployment as part of the product. |

## Technical range

- **AI systems:** frontier-model evaluation, post-training, LLM applications, RAG, context engineering, multi-agent orchestration, MCP, tool calling, multimodal APIs
- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **Backend:** FastAPI, Spring Boot, Node.js, NestJS, REST, Server-Sent Events
- **Data:** PostgreSQL, MySQL, MongoDB, Redis, PySpark, Databricks
- **Infrastructure & analytics:** Linux, VPS deployment, API integrations, Power BI

## Engineering leadership

- **G2i:** Led a contributor network of 2,000+ software engineers.
- **Independent client engineering:** Architecture and delivery of software and AI automation with a team of engineers.

## Connect

I’m interested in technically demanding work at the intersection of model quality and real software systems: evaluation and post-training, code-aware AI tooling, agentic automation, and long-running engineering partnerships.

- [Portfolio](https://yasserra-fat.github.io/Portfolio/)
- [LinkedIn](https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/)
- [Email](mailto:yasserwork123@gmail.com)
