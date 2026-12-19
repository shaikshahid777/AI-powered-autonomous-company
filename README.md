<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:06b6d4&height=190§ion=header&text=AI-Powered%20Autonomous%20Company&fontSize=34&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=5-Stage%20Multi-Agent%20Workflow%20Engine%20%E2%80%A2%20n8n%20%2B%20Supabase%20%2B%20Gemini%20%2B%20Tavily&descAlignY=60&descAlign=50" width="100%" />

<br/>

<a href="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=38BDF8¢er=true&vCenter=true&width=760&lines=Autonomous+Task+Intake+%26+Department+Routing;Human-in-the-Loop+CEO+Approval+Gate;Multi-Agent+Execution+%2B+QA+Correction+Loops;Live+Executive+Dashboard+in+HTML+%26+PostgreSQL">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=38BDF8¢er=true&vCenter=true&width=760&lines=Autonomous+Task+Intake+%26+Department+Routing;Human-in-the-Loop+CEO+Approval+Gate;Multi-Agent+Execution+%2B+QA+Correction+Loops;Live+Executive+Dashboard+in+HTML+%26+PostgreSQL" alt="Typing SVG" />
</a>

<br/><br/>

[![n8n](https://img.shields.io/badge/Workflows-n8n%20(5%20Pipelines)-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](#pipeline-architecture)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](#database-schema)
[![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](#pipeline-architecture)
[![Tavily](https://img.shields.io/badge/Search-Tavily%20API-0EA5E9?style=for-the-badge)](#pipeline-architecture)
[![Security](https://img.shields.io/badge/Security-Credentials%20Scrubbed-10B981?style=for-the-badge)](#security--privacy)

</div>

---

## Overview

**AI-Powered Autonomous Company** is a turnkey, human-in-the-loop multi-agent operating prototype. It turns executive directives into researched deliverables, runs automated QA review + correction cycles, enforces CEO sign-off gates, and renders a live HTML dashboard backed by Supabase.

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Pipeline Stages** | `5` | Intake, Approval, Execution/QA, Sign-off, Dashboard |
| **Departments Routed** | `3` | Marketing, Sales, Development |
| **Exported Workflows** | `5 JSONs` | Ready for n8n import |
| **Portfolio Captures** | `8 PNGs` | Workflows, DB state, dashboard, CLI checks |

---

## System Architecture

```mermaid
flowchart LR
    CEO["CEO / Client Webhook"] --> INTAKE["1. Task Management<br/>ceo-task-intake"]
    INTAKE --> DB[(Supabase<br/>company_tasks)]
    DB --> APR["2. CEO Approval Gate<br/>ceo-task-approval"]
    APR -->|approved| EXEC["3. Execution & QA Loop<br/>company-task-execution"]
    EXEC --> QA["Agent + Reviewer +<br/>Correction + Final QA"]
    QA -->|awaiting_ceo_final_signoff| DB
    DB --> SIGN["4. Final Sign-off<br/>CEO Final Sign-off"]
    SIGN -->|completed| DB
    DB --> DASH["5. Live CEO Dashboard<br/>ceo-dashboard"]
