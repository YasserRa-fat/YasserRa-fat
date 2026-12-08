<div align="center">
  <img src="./assets/profile-header.png" alt="Yasser Raafat — AI Systems Engineer" width="100%" />
  <br /><br />
  <a href="https://yasserra-fat.github.io/Portfolio/">PORTFOLIO ↗</a>
  &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/">LINKEDIN ↗</a>
  &nbsp; / &nbsp;
  <a href="https://github.com/YasserRa-fat">GITHUB ↗</a>
  &nbsp; / &nbsp;
  <a href="mailto:yasserwork123@gmail.com">CONTACT ↗</a>
</div>

<br />

<div align="center">
  <img src="./assets/icons/ink-icon.svg" width="32" alt="" />
  <br />
  <sub>THE STATEMENT &nbsp; / &nbsp; ./SINCE 2022</sub>
  <h2>THE DETAILS ARE THE ENGINEERING.</h2>
  <p>
    I’m <img src="./assets/icons/arrow-glyph.svg" width="22" alt="" /> Yasser, an AI systems engineer and software architect working across autonomous agents,
    model improvement, and the software that connects intelligence to real operations.
  </p>
  <p>
    I like following a problem down to the layer where it actually lives — then making the result reliable.
  </p>
  <img src="./assets/icons/star-glyph.svg" width="48" alt="" />
</div>

---

<div align="left">
  <img src="./assets/icons/file-log.svg" width="28" align="left" alt="" />
  <sub>01 / THE LOG</sub>
</div>

Over the years, I’ve shipped production automation for a legal-services operation, built software for commerce and internal operations, and worked on frontier-model programs focused on coding agents and post-training feedback.

| Period | Work | Focus |
|:--|:--|:--|
| **Jun 2025 — now** | **Senior AI Engineer · Alignerr** | Claude Code behavior, coding benchmarks, tool use, repository context and expert feedback |
| **2024 — 2025** | **LLM Post-Training Lead · G2i** | Distributed expert programs, RLHF / DPO / SFT, preference-data curation and evaluation operations |
| **Mar 2022 — now** | **Independent systems engineering** | Full-stack product engineering, AI automation, integrations and architecture |
| **Jan 2023 — now** | **Founder & Architect · CoreFusion** | Autonomous developer platform, repository intelligence, agent runtime and isolated execution |

<p align="center"><sub>THE AGENT DECIDES. THE BACKEND ONLY EXECUTES.</sub></p>

---

<div align="left">
  <img src="./assets/icons/folder.svg" width="30" align="left" alt="" />
  <sub>02 / SELECTED WORK</sub>
</div>

<img src="./assets/work-index.png" alt="Portfolio-style index of five selected projects" width="100%" />

### 01 / CoreFusion — an autonomous developer platform

<sub>LIVE · IN ACTIVE BUILD &nbsp; / &nbsp; FOUNDER & ARCHITECT · JAN 2023 — NOW</sub>

A developer platform that owns the loop from repository understanding to verified execution. Import a Git repository; the agent inspects, plans, edits, executes, verifies and iterates inside isolated environments.

- **Agent plane:** owns decisions and the tool loop. It is not a thin wrapper around a sequence of hard-coded prompts.
- **Executor plane:** exposes bounded, reusable primitives; it does not assume a project's language or framework.
- **Platform capabilities:** repository intelligence, scoped memory, versioned files, MCP integrations, approval gates, sandbox lifecycle management and real-time events.
- **Design boundary:** decisions stay with the agent; execution happens through controlled backend primitives.

<img src="./assets/corefusion-loop.svg" alt="Original CoreFusion two-plane architecture diagram from the portfolio" width="100%" />

<sub>GO · DOCKER · ELIXIR / PHOENIX · MCP · POSTGRESQL</sub>

<p><a href="https://yasserra-fat.github.io/Portfolio/#case-corefusion">OPEN THE COREFUSION CASE FILE ↗</a></p>

---

### 02 / Legal operations, orchestrated

<sub>PRODUCTION · CONFIDENTIAL &nbsp; / &nbsp; CLIENT SYSTEM</sub>

An end-to-end automation platform for a legal-services operation. It connects live case sources, internal administration, financial checks, reporting and staff communications in one coordinated workflow instead of making teams move information manually between disconnected tools.

- **Nine specialist agent roles** operate through a central coordinator, shared state and a registered, permission-checked tool layer.
- **Case intelligence:** retrieves and reconciles live external records against internal case boards, highlighting changes and inconsistencies.
- **Financial control:** compares collection records with financial statements, flags overdue items and prepares exception reports.
- **Deterministic documents:** validated inputs and application code generate schedules and reports; the model does not invent case facts, dates or financial figures.
- **Human approval boundaries:** outbound documents and messages remain drafts until a person explicitly approves delivery.
- **Team operations:** executive summaries, employee activity reviews, deadline tracking, deficiency reports and staff-facing chat with execution visibility.

<img src="./assets/legal-coordinator.svg" alt="Original legal operations coordinator and human approval architecture diagram from the portfolio" width="100%" />

<sub>PYTHON · FASTAPI · POSTGRESQL · WEBSOCKETS · MCP · DOCKER · PLAYWRIGHT · CHROMIUM · GOOGLE APIS</sub>

<p><a href="https://yasserra-fat.github.io/Portfolio/#case-legal">OPEN THE LEGAL OPERATIONS CASE FILE ↗</a></p>

---

### 03 / Improving model behavior

<sub>ONGOING · ALIGNERR &nbsp; / &nbsp; PREVIOUSLY G2i</sub>

The evaluation signal behind model improvement: expert feedback, coding benchmarks and post-training evaluation for reasoning and tool-using systems.

- At **Alignerr**, work focuses on Claude Code behavior: multi-step reasoning, tool-use reliability, repository-level context and coding benchmarks.
- At **G2i**, led distributed expert-contributor programs across **2,000+ contributors**, supporting RLHF, DPO and SFT workflows.
- The operational layer includes preference-data curation, annotation quality, benchmark campaigns and evaluation operations.

<img src="./assets/model-feedback-loop.svg" alt="Original model improvement cycle diagram from the portfolio" width="100%" />

<p align="center"><sub>A PLAUSIBLE ANSWER IS NOT A SIGNAL. THE LOOP IS ONLY AS GOOD AS WHAT IT MEASURES.</sub></p>

<p><a href="https://yasserra-fat.github.io/Portfolio/#case-models">OPEN THE MODEL BEHAVIOR CASE FILE ↗</a></p>

---

### 04 / Wakil — commerce & operations

<sub>PRIVATE BUILD · AUDITED &nbsp; / &nbsp; MULTI-TENANT COMMERCE SAAS</sub>

An Egypt-first, Arabic/RTL commerce and marketing platform structured as an agency product: onboard multiple businesses, give each its own storefront and operating workspace, and manage the portfolio through a separate owner console.

| Surface | Responsibility |
|:--|:--|
| **Customer storefront** | Tenant-branded Arabic/English storefront, discovery, cart, checkout and order tracking |
| **Merchant workspace** | Catalogue, inventory, purchasing, orders, customers, fulfillment, staff and marketing workflows |
| **Platform owner** | Tenant lifecycle, plans, billing, commission settlement, FinOps, audit and system governance |

The architecture is built around tenant isolation and a single controlled write path: PostgreSQL forced row-level security, transaction-scoped tenant context, schema-checked actions, permission scopes, budgets, idempotency and a hash-chained audit trail. Payment, courier, geocoding, ads, email, WhatsApp and e-invoicing are integration boundaries—not hard-coded assumptions.

<img src="./assets/wakil-three-surfaces.svg" alt="Original Wakil three-surface and controlled executor architecture diagram from the portfolio" width="100%" />

<img src="./assets/delivery-adapters.svg" alt="Original Wakil canonical order and delivery adapter diagram from the portfolio" width="100%" />

<sub>ARABIC-FIRST / RTL · EGP · MULTI-TENANT · SUBSCRIPTION + COMMISSION</sub>

<p><a href="https://yasserra-fat.github.io/Portfolio/#case-wakil">OPEN THE WAKIL CASE FILE ↗</a></p>

---

### 05 / A receptionist that understands

<sub>AI PRODUCT IMPLEMENTATION</sub>

A business-aware assistant grounded in each company's services, FAQs, opening hours and appointment types. It understands intent, gathers missing details, validates availability, persists booking requests and escalates uncertain or complex interactions to staff.

The point is not to answer a customer and stop. It is to carry the request into the business workflow—with conversation history, booking state and operational visibility.

<img src="./assets/receptionist-flow.svg" alt="Original receptionist qualification and booking flow diagram from the portfolio" width="100%" />

<sub>NEXT.JS · VERCEL AI SDK · OPENROUTER · SUPABASE · POSTGRESQL</sub>

<p><a href="https://yasserra-fat.github.io/Portfolio/#case-receptionist">OPEN THE RECEPTIONIST CASE FILE ↗</a></p>

---

<div align="left">
  <img src="./assets/icons/waveform.svg" width="32" align="left" alt="" />
  <sub>03 / HOW I ENGINEER</sub>
</div>

| When the problem is… | I focus on… |
|:--|:--|
| An agent has the wrong context | Repository structure, live-source retrieval, scoped memory and explicit context boundaries |
| Model output is plausible but not trustworthy | Task-level evaluation, deterministic computation and evidence |
| An agent can trigger unsafe side effects | Registered tools, scoped permissions, budgets, idempotency and human approval |
| A workflow spans disconnected products | Shared state, explicit integration boundaries and operational visibility |
| A prototype has to survive real operations | Auditable data flow, failure boundaries, deployment, monitoring and recovery paths |

---

<div align="left">
  <img src="./assets/icons/star-glyph.svg" width="36" align="left" alt="" />
  <sub>04 / THE WORKING SET</sub>
</div>

<table>
  <tr>
    <td width="33%" valign="top">
      <sub>MODEL SYSTEMS</sub><br />
      RLHF · DPO · SFT<br />
      Coding benchmarks<br />
      Model evaluation<br />
      Agent orchestration<br />
      MCP & tool-use reliability
    </td>
    <td width="33%" valign="top">
      <sub>APPLICATION ENGINEERING</sub><br />
      Go · Elixir / Phoenix<br />
      Python · FastAPI<br />
      Java · Spring Boot<br />
      TypeScript · React / Next.js<br />
      Node.js · NestJS
    </td>
    <td width="33%" valign="top">
      <sub>DATA & OPERATIONS</sub><br />
      PostgreSQL · Redis · MongoDB<br />
      Docker · Linux · Caddy<br />
      WebSockets · SSE<br />
      Playwright · Chromium<br />
      GitHub Actions · Pytest
    </td>
  </tr>
</table>

---

<div align="center">
  <h2>LET’S MAKE IT WORK.</h2>
  <sub>AVAILABLE WORLDWIDE &nbsp; / &nbsp; AI SYSTEMS · MODEL BEHAVIOR · SOFTWARE ARCHITECTURE</sub>
  <br /><br />
  <a href="https://yasserra-fat.github.io/Portfolio/">EXPLORE THE PORTFOLIO ↗</a>
  &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/yasser-ahmed-raafat-592a2b164/">LINKEDIN ↗</a>
  &nbsp; / &nbsp;
  <a href="mailto:yasserwork123@gmail.com">EMAIL ↗</a>
  <br /><br />
  <img src="./assets/icons/ink-icon.svg" width="28" alt="" />
  <br />
  <sub>YASSER RAAFAT · THE DETAILS ARE THE ENGINEERING.</sub>
</div>
