<div align="center">
  <img src="./assets/profile-header.svg" alt="Yasser Ahmed Raafat — AI systems engineer" width="100%" />
  <br />
  <a href="https://yasserra-fat.github.io/Portfolio/"><img src="https://img.shields.io/badge/PORTFOLIO-0B1B28?style=for-the-badge&logo=firefoxbrowser&logoColor=79D9C8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/"><img src="https://img.shields.io/badge/LINKEDIN-0B1B28?style=for-the-badge&logo=linkedin&logoColor=79D9C8" alt="LinkedIn" /></a>
  <a href="mailto:yasserwork123@gmail.com"><img src="https://img.shields.io/badge/CONTACT-0B1B28?style=for-the-badge&logo=gmail&logoColor=79D9C8" alt="Email" /></a>
  <br />
  <br />
  <img src="https://img.shields.io/badge/5_YEARS-SOFTWARE_ENGINEERING-173747?style=flat-square&labelColor=0B1B28" alt="5 years software engineering" />
  <img src="https://img.shields.io/badge/3%2B_YEARS-AI%2FML%2FGENAI-173747?style=flat-square&labelColor=0B1B28" alt="3 plus years AI ML GenAI" />
  <img src="https://img.shields.io/badge/2%2C000%2B-CONTRIBUTOR_NETWORK-173747?style=flat-square&labelColor=0B1B28" alt="Contributor network of 2000 plus" />
</div>

## The work, beyond the model

I work across **frontier-model evaluation and post-training, code-aware AI systems, and production automation**. My focus is the engineering between a model and a dependable outcome: selecting the right context, decomposing work, limiting tool authority, integrating real systems, and checking whether the result actually satisfies the task.

That means working at two levels: **understanding model behavior** and **engineering the surrounding system**. I am interested in the hard parts that appear after a prototype works—context quality, failure modes, state, integration boundaries, repeatability, and operational ownership.

---

## Three areas I build in

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>01 / MODEL QUALITY</h3>
      <p><strong>Evaluation · Post-training · Behavior</strong></p>
      <p>Assessing whether model behavior meets the actual task: instruction adherence, correctness under constraints, context use, and tool-use expectations. The goal is not a convincing response; it is a result that holds up against explicit criteria.</p>
    </td>
    <td width="33%" valign="top">
      <h3>02 / CODE INTELLIGENCE</h3>
      <p><strong>Retrieval · Dependency graphs · Agents</strong></p>
      <p>Building toward coding systems that reason about repository structure—not just similar chunks of text. This includes symbol-aware retrieval, dependency impact, scoped context, explicit change contracts, and bounded execution.</p>
    </td>
    <td width="33%" valign="top">
      <h3>03 / OPERATIONAL AI</h3>
      <p><strong>Orchestration · Integrations · Delivery</strong></p>
      <p>Connecting AI workflows to the systems where work happens: portals, databases, email, document stores, messaging, speech, and analytics. The product is the complete workflow, not the chat interface.</p>
    </td>
  </tr>
</table>

## Selected engineering work

### CoreFusion — code-aware AI development environment

<sub>PRIVATE R&D · ARCHITECTURE & EXPERIMENTATION</sub>

**The problem:** a coding agent can retrieve a file that looks relevant and still miss the symbol, dependency, or downstream behavior that makes a change safe. Similarity is useful, but it is not a model of a codebase.

CoreFusion explores a more structured approach to repository understanding and agent execution:

- **UniversalRAGIndex:** a shared retrieval foundation for source code and engineering documentation, built around FastAPI and SQLAlchemy.
- **Structural context:** symbol relationships, dependency links, and task-specific impact sets to narrow context to the code that can actually matter.
- **Change contracts:** explicit intent labels—`as_is`, `rename`, and `tweak`—to distinguish preservation, identity changes, and intentional behavior changes.
- **Specialist orchestration:** smaller agents coordinated around bounded responsibilities rather than one agent holding the entire task and tool surface.
- **Inspectable execution:** MCP integrations, sandbox boundaries, reusable project knowledge, and validation as parts of the workflow.

The surrounding R&D includes Book-RAG, symbol-graph retrieval, context/memory design, and integrations with Claude Code, Anthropic tooling, and OpenRouter. This is an evolving private engineering project, not a claim that every research direction is a shipped feature.

<p align="center">
  <img src="./assets/engineering-loop.svg" alt="Core engineering pattern from task scoping through context retrieval, decomposition, constrained execution, and verification" width="100%" />
</p>

### AI case-operations automation — client delivery

<sub>CLIENT SYSTEM · PRODUCTION WORKFLOW</sub>

Designed and delivered an AI-assisted operations platform for a legal-workflow environment. It brings external case information, internal records, staff communication, and AI-assisted processing into one connected workflow.

```text
Case identifiers
      │
      ▼
Scheduled portal collection ── twice daily; related incidents and reports
      │
      ▼
Normalized case context ────── PostgreSQL-backed application data
      │
      ▼
Task-specific AI workflows ─── model routing, tool use, orchestration
      │
      ├── Gmail / Google Drive / WhatsApp integrations
      ├── Conversational interface with streamed responses (SSE)
      ├── Image and speech capabilities (Gemini)
      └── Case activity and operational analytics
```

**Engineering scope:**

- Automated collection from external case portals using case numbers, with twice-daily refreshes and capture of associated incidents and reports.
- Connected Gmail, Google Drive, and WhatsApp workflows; MCP-based integrations provide structured access to external tools.
- Orchestrated task-specific AI workflows using multiple model providers, including GPT-5 and Gemini capabilities.
- Integrated image understanding and Gemini Flash speech-to-text / text-to-speech.
- Built the application layer with FastAPI, PostgreSQL, a conversational interface, and Server-Sent Events for streamed output; deployed on a VPS.

The difficult part was not adding a model call. It was making collection, context, model execution, integrations, and the staff-facing workflow behave as one operational system. Client-identifying details are intentionally omitted.

---

## How I approach engineering

<table>
  <tr><th align="left">When the problem is…</th><th align="left">I focus on…</th></tr>
  <tr><td>Agents lack the right context</td><td>Retrieval scope, symbols, dependencies, impact analysis, and durable project knowledge.</td></tr>
  <tr><td>Agents can make unsafe or broad changes</td><td>Explicit change intent, bounded roles, permissioned tools, and sandboxed execution.</td></tr>
  <tr><td>Model output looks right but may be wrong</td><td>Task-level criteria, failure analysis, deterministic checks, and evidence.</td></tr>
  <tr><td>A prototype has to become an operational product</td><td>Data flow, integrations, state, access boundaries, observability, and deployment.</td></tr>
</table>

## Technical toolkit

**AI & model systems**  
<img src="https://img.shields.io/badge/Model_Evaluation-173747?style=flat-square" alt="Model evaluation" />
<img src="https://img.shields.io/badge/Post--Training-173747?style=flat-square" alt="Post-training" />
<img src="https://img.shields.io/badge/RAG_%26_Retrieval-173747?style=flat-square" alt="RAG and retrieval" />
<img src="https://img.shields.io/badge/Agent_Orchestration-173747?style=flat-square" alt="Agent orchestration" />
<img src="https://img.shields.io/badge/MCP-173747?style=flat-square" alt="MCP" />
<img src="https://img.shields.io/badge/Tool_Use-173747?style=flat-square" alt="Tool use" />

**Languages & application engineering**  
<img src="https://img.shields.io/badge/Python-173747?style=flat-square&logo=python&logoColor=79D9C8" alt="Python" />
<img src="https://img.shields.io/badge/TypeScript-173747?style=flat-square&logo=typescript&logoColor=79D9C8" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript-173747?style=flat-square&logo=javascript&logoColor=79D9C8" alt="JavaScript" />
<img src="https://img.shields.io/badge/Java-173747?style=flat-square&logo=openjdk&logoColor=79D9C8" alt="Java" />
<img src="https://img.shields.io/badge/SQL-173747?style=flat-square&logo=postgresql&logoColor=79D9C8" alt="SQL" />
<img src="https://img.shields.io/badge/FastAPI-173747?style=flat-square&logo=fastapi&logoColor=79D9C8" alt="FastAPI" />
<img src="https://img.shields.io/badge/Spring_Boot-173747?style=flat-square&logo=springboot&logoColor=79D9C8" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Node.js-173747?style=flat-square&logo=nodedotjs&logoColor=79D9C8" alt="Node.js" />

**Data & infrastructure**  
<img src="https://img.shields.io/badge/PostgreSQL-173747?style=flat-square&logo=postgresql&logoColor=79D9C8" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MySQL-173747?style=flat-square&logo=mysql&logoColor=79D9C8" alt="MySQL" />
<img src="https://img.shields.io/badge/MongoDB-173747?style=flat-square&logo=mongodb&logoColor=79D9C8" alt="MongoDB" />
<img src="https://img.shields.io/badge/Redis-173747?style=flat-square&logo=redis&logoColor=79D9C8" alt="Redis" />
<img src="https://img.shields.io/badge/PySpark-173747?style=flat-square&logo=apachespark&logoColor=79D9C8" alt="PySpark" />
<img src="https://img.shields.io/badge/Databricks-173747?style=flat-square&logo=databricks&logoColor=79D9C8" alt="Databricks" />
<img src="https://img.shields.io/badge/Linux_%2F_VPS-173747?style=flat-square&logo=linux&logoColor=79D9C8" alt="Linux and VPS" />

## Leadership & credentials

- **G2i:** led engineering delivery across a contributor network of **2,000+**.
- **Independent engineering:** architecture and delivery across backend systems, integrations, AI automation, and product engineering with a team of software engineers.
- **Redis Certified Developer** · 2024.
- **HackerRank:** Software Engineer, Software Engineer Intern, SQL Advanced, and SQL Intermediate certifications.

---

<div align="center">
  <h3>Interested in the difficult parts of making AI work.</h3>
  <p>Frontier-model evaluation · Post-training · Code-aware agents · AI automation · Systems architecture</p>
  <a href="https://yasserra-fat.github.io/Portfolio/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:yasserwork123@gmail.com">Email</a>
  <br /><br />
  <sub>Building systems where model capability meets engineering discipline.</sub>
</div>
