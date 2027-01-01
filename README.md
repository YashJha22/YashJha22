<div align="center">

<img src="./assets/logo.jpg" alt="Build with Yash logo" width="120" />

# Yash Jha

### Backend, Agentic AI & Forward Deployed Software Engineer (FDE)
**Founder, Build with Yash · India (IST · UTC+5:30)**

Building guardrailed AI agents, Python/FastAPI backends, and workflow integrations that ship to production. Through **Build with Yash**, I partner directly with founders and teams from scoping to deployment.

<p>
  <a href="mailto:iyashjha@gmail.com?subject=Engineering%20Role%20%2F%20Build%20with%20Yash%20Inquiry"><img src="https://img.shields.io/badge/Start%20a%20Build%20%2F%20Hire%20Me-iyashjha%40gmail.com-0a0908?style=for-the-badge&logo=gmail&logoColor=dfba73" alt="Email Yash Jha" /></a>
  <a href="https://courseforge-66rl.onrender.com/"><img src="https://img.shields.io/badge/Flagship%20AI-CourseForge-7f1d1d?style=for-the-badge&logo=fastapi&logoColor=ffffff" alt="CourseForge Live" /></a>
  <a href="https://buildora-studio.netlify.app/"><img src="https://img.shields.io/badge/Studio%20Showcase-Buildora-8f6b24?style=for-the-badge" alt="Buildora Live" /></a>
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>For Founders &amp; B2B Buyers (Build with Yash)</strong><br />
      Custom AI Agents &amp; Grounded RAG · Python Workflow &amp; Lead Automation · High-Performance Web &amp; 3D Builds. Direct engineer execution from scoping to launch—no account managers.<br /><br />
      → <a href="#studio-and-client-delivery">Studio &amp; Client Delivery</a> · <a href="#business-workflow-and-automation-systems">Automation Systems</a> · <a href="mailto:iyashjha@gmail.com?subject=Project%20Inquiry%20-%20Build%20with%20Yash">Email Scope</a>
    </td>
    <td width="50%" valign="top">
      <strong>For Engineering Recruiters (Backend / GenAI / FDE)</strong><br />
      Production FastAPI, LangGraph &amp; MCP systems with automated LLM evals, merged OSS PRs in 600–8.7k★ repos, and Docker/CI reliability.<br /><br />
      → <a href="#flagship-backend-and-ai-systems">Flagship Systems</a> · <a href="#open-source-contributions">Open Source PRs</a> · <a href="#core-engineering-stack">Core Stack</a>
    </td>
  </tr>
</table>

---

## Flagship Backend and AI Systems

<table>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://courseforge-66rl.onrender.com/"><img src="./assets/courseforge-preview.png" alt="CourseForge AI Platform" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://courseforge-66rl.onrender.com/">CourseForge</a> — Full-Stack AI Learning &amp; Grounded RAG Platform</h3>
      <p>Converts raw YouTube videos and multi-hour bootcamps into structured, paced courses with automated study notes, quizzes, SM-2 spaced-repetition flashcards, and a citation-grounded AI tutor.</p>
      <ul>
        <li><strong>Orchestrated LLM Pipeline:</strong> Multi-stage synthesis (metadata → transcripts with Whisper fallback → curriculum → notes → assessments) with schema validation and JSON repair retries.</li>
        <li><strong>Backend &amp; Data:</strong> FastAPI + SQLAlchemy 2.0 (<strong>23 relational models</strong>), lexical RAG tutor with clickable <code>[MM:SS]</code> source citations, and provider-agnostic local/cloud LLM support.</li>
        <li><strong>Reliability:</strong> <strong>52 pytest tests</strong>, multi-stage Docker build, demo-mode guardrails, and Render IaC deployment.</li>
      </ul>
      <p>
        <strong>Links:</strong>
        <a href="https://courseforge-66rl.onrender.com/">Live App</a> <sub>(free tier, ~30s cold start)</sub> ·
        <a href="https://github.com/YashJha22/courseforge">GitHub Repo</a>
      </p>
    </td>
  </tr>
</table>

### [Focus Day](https://github.com/YashJha22/focus-day) — Stateful LangGraph Daily Scheduling Microservice [![CI](https://github.com/YashJha22/focus-day/actions/workflows/ci.yml/badge.svg)](https://github.com/YashJha22/focus-day/actions/workflows/ci.yml)
Transforms unstructured natural-language brain dumps into deterministic, conflict-free daily execution schedules around fixed commitments.
- **Stateful Self-Correction Loop:** LangGraph agent (`extract_and_schedule` → `validate_constraints` → retry or deterministic fallback) paired with a Python overlap constraint solver that guarantees zero scheduling conflicts.
- **Persistent Multi-Day Memory:** SQLAlchemy 2.0 persistence (SQLite default, 1-line PostgreSQL switch via `DATABASE_URL`) incorporating prior unfinished tasks and logged distraction triggers.
- **Testing & Automated Evals:** `pytest` unit/integration suite, automated LLM evaluation benchmark (`evals/eval_scheduler.py`) measuring schema validity, zero-overlap compliance, commitment safety, and p95 latency, plus Docker & Render deployment.

<table>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://github.com/YashJha22/sift"><img src="./assets/sift-trailer-preview.gif" alt="Sift 90s Launch Trailer Preview" width="100%" /></a>
      <p align="center"><sub>Auto-playing trailer preview · <a href="https://github.com/YashJha22/sift/releases/tag/v1.0-demo">Full 90s HD Trailer (with audio)</a></sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/YashJha22/sift">Sift</a> — AI Compute Waste Auditor, AST Repo Scanner &amp; CI Gate</h3>
      <p>Identifies redundant prompt tokens, unnecessary GPU energy waste, and over-provisioned frontier model calls inside LLM codebases—shipped as a FastAPI web app, CLI, Python SDK, MCP server, and coding-agent skill.</p>
      <ul>
        <li><strong>Prompt Compression &amp; Model Routing:</strong> Counts tokens with <code>tiktoken</code> (<code>cl100k_base</code>), compresses via Gemini 2.5 Flash (with deterministic offline fallback), runs A/B output parity checks, and quantifies combined compression + model-tier savings.</li>
        <li><strong>AST Repo Scanner &amp; CI Gate:</strong> Audits hardcoded prompts across Python (<code>ast</code>), JS/TS, and YAML in local or public GitHub repos (with strict <code>github.com</code> SSRF guards) and generates <code>jq</code>-enforced GitHub Actions token-budget gates.</li>
        <li><strong>Security &amp; Observability:</strong> OWASP LLM 2025 hardened endpoints, SQLite audit log, <code>ruff</code>, and <code>pytest</code> coverage across API, CLI, MCP, optimizer, and scanner.</li>
      </ul>
      <p>
        <strong>Links:</strong>
        <a href="https://github.com/YashJha22/sift">GitHub Repo</a> ·
        <a href="https://github.com/YashJha22/sift/releases/tag/v1.0-demo">Full 90s Trailer</a>
      </p>
    </td>
  </tr>
</table>

---

## Studio and Client Delivery

*Delivered end-to-end through **Build with Yash**—direct engineer execution from requirements scoping to live launch:*

| Capability | What We Ship |
|---|---|
| **Agentic AI & Grounded RAG** | Multi-step LangGraph/tool-calling workflows, citation-grounded knowledge assistants, deterministic guardrails & automated eval harnesses. |
| **Production Backends & APIs** | FastAPI + Pydantic v2 + SQLAlchemy 2.0 microservices, normalized SQL schemas, containerized deployments & `pytest` coverage. |
| **Data Pipelines & Automation** | Resilient Playwright extraction/enrichment, deliverability-safe IMAP/SMTP engines & scheduled monitoring pipelines. |
| **High-Performance Web & 3D** | Conversion-focused commercial websites, interactive 3D showcases & full-stack product MVPs (95+ Lighthouse). |

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://buildora-studio.netlify.app/"><img src="./assets/buildora-preview.jpg" alt="Buildora" width="100%" /></a>
      <h4><a href="https://buildora-studio.netlify.app/">Buildora</a></h4>
      <p>Interactive 3D architectural showcase engineered for high performance (<strong>96</strong> Lighthouse Perf, <strong>100</strong> SEO) and accessibility.</p>
      <a href="https://buildora-studio.netlify.app/">Live Site</a> · <a href="https://github.com/YashJha22/buildora">Repo</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://anantarth.online"><img src="./assets/anant-arth-preview.jpg" alt="Anant Arth" width="100%" /></a>
      <h4><a href="https://anantarth.online">Anant Arth</a></h4>
      <p>Production business operations &amp; consulting website built for executive credibility, structured SEO, and lead capture.</p>
      <a href="https://anantarth.online">Live Site</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://holistic-facilities-v5-adik5.vercel.app/"><img src="./assets/holistic-facilities-preview.png" alt="Holistic Facilities" width="100%" /></a>
      <h4><a href="https://holistic-facilities-v5-adik5.vercel.app/">Holistic Facilities</a></h4>
      <p>Service showcase and quote/callback conversion website for a Gurgaon &amp; Delhi NCR facility management company.</p>
      <a href="https://holistic-facilities-v5-adik5.vercel.app/">Live Site</a>
    </td>
  </tr>
</table>

---

## Business Workflow and Automation Systems

Production Python automation systems built and operated to eliminate manual ops, lead sourcing, and outreach bottlenecks:

| System | Business Outcome &amp; Scope | Stack | Access |
|---|---|---|---|
| **Hiring & Opportunity Collector** | Aggregates, deduplicates, and scores multi-source feeds (GitHub, RemoteOK, Remotive) with scheduled Telegram/email alerts. | `Python` `SQLAlchemy` `SQLite` `APScheduler` | [Public Repo](https://github.com/YashJha22/hiring-intelligence-automation) |
| **B2B Lead Intelligence Pipeline** | Automated multi-region lead discovery &amp; enrichment (200+ qualified B2B records across US, UK, and India exported to 32-column structured datasets). | `Python` `Playwright` `Excel/CSV` | *Private · Production* |
| **Email Deliverability & Warmup Engine** | Keeps outbound domains out of spam via LLM-generated natural threads, automated IMAP spam rescue, and a 5 → 30/day ramp. | `Python` `LLM Integration` `IMAP/SMTP` | *Private · Production* |
| **Automated Outreach Sequencer** | Replaces manual follow-ups with multi-step email dispatch and per-lead status tracking. | `Python` `SMTP` | *Private · Production* |

---

## Open Source Contributions

| Repository | Domain | Merged Contribution | PR |
|---|---|---|---|
| **[repowise-dev/repowise](https://github.com/repowise-dev/repowise)** *(8.7k+ ★)* | `Go · Static Analysis` | Classified Go `//go:build ignore` and blank-import tools files as `tooling` in `code_origin` with full test coverage | [Merged #7178](https://github.com/repowise-dev/repowise/pull/7178) |
| **[kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew)** *(5.6k+ ★)* | `Python · Agent Memory` | Excluded provenance metadata from semantic conflict checks while preserving original session, transcript position, and revision on consolidation reaffirmations | [Merged #55808](https://github.com/kirodotdev/KiroCrew/pull/55808) |
| **[secfoo-com/secfoo](https://github.com/secfoo-com/secfoo)** *(1.1k+ ★)* | `Security Automation` | Fixed `pr-security-review` automation to scan outgoing files on `pre_shell` instead of returning an empty file list | [Merged #404](https://github.com/secfoo-com/secfoo/pull/404) |
| **[dreamshiftdev/dreamshift](https://github.com/dreamshiftdev/dreamshift)** *(600+ ★)* | `Email Parsing` | Escaped backslashes in `formatAddr` so `parseAddrs` preserves recipient lists intact | [Merged #7123](https://github.com/dreamshiftdev/dreamshift/pull/7123) |
| **[AryamanSi17/synthetic-consumer-research](https://github.com/AryamanSi17/synthetic-consumer-research)** | `Python · LLM Evals` | Implemented standard-library `scored.csv` export handling heterogeneous persona schemas + offline self-tests | [Merged #24](https://github.com/AryamanSi17/synthetic-consumer-research/pull/24) |
| **[saudademjj/factorio-ai-commander](https://github.com/saudademjj/factorio-ai-commander)** | `Python · AI Agents` | Added offline `pytest` suites for config precedence, Pydantic validation, BOM fallback, and L0 core utilities | [Merged #6](https://github.com/saudademjj/factorio-ai-commander/pull/6) · [Merged #7](https://github.com/saudademjj/factorio-ai-commander/pull/7) |

---

## Core Engineering Stack

<table>
  <tr>
    <td width="24%" valign="top"><strong>Languages</strong></td>
    <td width="76%">
      <img src="https://img.shields.io/badge/Python-0a0908?style=flat-square&logo=python&logoColor=dfba73" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-0a0908?style=flat-square&logo=typescript&logoColor=dfba73" alt="TypeScript" />
      <img src="https://img.shields.io/badge/SQL-0a0908?style=flat-square" alt="SQL" />
      <img src="https://img.shields.io/badge/C++-0a0908?style=flat-square&logo=cplusplus&logoColor=dfba73" alt="C++" />
    </td>
  </tr>
  <tr>
    <td valign="top"><strong>Backend &amp; AI</strong></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-0a0908?style=flat-square&logo=fastapi&logoColor=dfba73" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Pydantic-0a0908?style=flat-square&logo=pydantic&logoColor=dfba73" alt="Pydantic" />
      <img src="https://img.shields.io/badge/SQLAlchemy-0a0908?style=flat-square&logo=sqlalchemy&logoColor=dfba73" alt="SQLAlchemy" />
      <img src="https://img.shields.io/badge/LangGraph-7f1d1d?style=flat-square" alt="LangGraph" />
      <img src="https://img.shields.io/badge/Agentic_AI-7f1d1d?style=flat-square" alt="Agentic AI" />
      <img src="https://img.shields.io/badge/MCP-7f1d1d?style=flat-square" alt="MCP" />
      <img src="https://img.shields.io/badge/RAG-0a0908?style=flat-square" alt="RAG" />
      <img src="https://img.shields.io/badge/LLM_Evals-0a0908?style=flat-square" alt="LLM Evals" />
    </td>
  </tr>
  <tr>
    <td valign="top"><strong>Data, Testing &amp; Infra</strong></td>
    <td>
      <img src="https://img.shields.io/badge/SQLite-0a0908?style=flat-square&logo=sqlite&logoColor=dfba73" alt="SQLite" />
      <img src="https://img.shields.io/badge/PostgreSQL-0a0908?style=flat-square&logo=postgresql&logoColor=dfba73" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Docker-0a0908?style=flat-square&logo=docker&logoColor=dfba73" alt="Docker" />
      <img src="https://img.shields.io/badge/Playwright-0a0908?style=flat-square&logo=playwright&logoColor=dfba73" alt="Playwright" />
      <img src="https://img.shields.io/badge/pytest-0a0908?style=flat-square&logo=pytest&logoColor=dfba73" alt="pytest" />
      <img src="https://img.shields.io/badge/Git-0a0908?style=flat-square&logo=git&logoColor=dfba73" alt="Git" />
      <img src="https://img.shields.io/badge/GitHub_Actions-0a0908?style=flat-square&logo=githubactions&logoColor=dfba73" alt="GitHub Actions" />
    </td>
  </tr>
</table>

<sub>Additional codebases: <a href="https://github.com/YashJha22/DSA">DSA Practice (Java / C++)</a> · Early Android MVP prototypes: <a href="https://github.com/YashJha22/SkillBridge">SkillBridge</a>, <a href="https://github.com/YashJha22/Mnemo">Mnemo</a>, <a href="https://github.com/YashJha22/FlowLab">FlowLab</a></sub>

---

<div align="center">

**Have a workflow bottleneck, AI agent, or web build to scope?** Email your goals &amp; timeline → **[iyashjha@gmail.com](mailto:iyashjha@gmail.com?subject=Project%20Inquiry%20-%20Build%20with%20Yash)**

*Also open to Backend, GenAI / Agentic AI, and Forward Deployed Engineer (FDE) roles.*

</div>
