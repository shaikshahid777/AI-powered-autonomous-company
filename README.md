<div align="center">

<img src="./assets/hero-banner.svg" alt="AI-Powered Autonomous Company — a five-stage human-in-the-loop multi-agent workflow engine" width="100%" />

<br/>

[![n8n](https://img.shields.io/badge/Orchestration-n8n-111827?style=flat-square&logo=n8n&logoColor=EA4B71)](https://n8n.io/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-111827?style=flat-square&logo=supabase&logoColor=3ECF8E)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-111827?style=flat-square&logo=googlegemini&logoColor=8AB4F8)](https://ai.google.dev/)
[![Tavily](https://img.shields.io/badge/Research-Tavily%20API-111827?style=flat-square)](https://tavily.com/)
[![Human in the Loop](https://img.shields.io/badge/Governance-Human--in--the--Loop-111827?style=flat-square&logo=checkmarx&logoColor=22D3EE)](#risk-and-governance)
[![Credentials Scrubbed](https://img.shields.io/badge/Security-Credentials%20Scrubbed-111827?style=flat-square&logo=shieldsdotio&logoColor=34D399)](#security-and-privacy)

**A five-stage operating system prototype for turning executive intent into reviewed, approval-gated work.**

[Overview](#overview) · [Architecture](#architecture) · [Workflows](#workflow-catalog) · [Showcase](#showcase) · [Schema](#supabase-schema) · [Quick Start](#quick-start)

</div>

<img src="./assets/flow-divider.svg" alt="" width="100%" />

## Overview

**AI-Powered Autonomous Company** is a human-in-the-loop, multi-agent workflow engine built with n8n, Supabase, Google Gemini and Tavily. It accepts an executive task, routes it to a department, prepares an AI-generated deliverable, runs review and correction stages, and pauses for executive decisions before final completion.

The system is designed around a simple principle: **agents can research, draft and review; people retain authority over consequential decisions.**

| System surface | Current implementation |
| --- | --- |
| Pipeline | 5 n8n workflow exports |
| Department agents | Marketing, Sales and Development |
| Model layer | Gemini 3.5 Flash Lite; Gemini 2.5 Flash in the Development path |
| Research | Tavily Search API in the intake/research workflow |
| Persistence | Supabase PostgreSQL, `company_tasks` |
| Executive interface | Python-generated HTML dashboard served by n8n |
| Governance | Initial CEO approval and final CEO sign-off |

> **Project maturity:** This repository contains exported workflow configurations and implementation screenshots. Treat it as an engineering prototype until the deployment-specific credentials, database schema, webhook paths, error handling and end-to-end behavior have been validated in your own n8n instance.

## Architecture

The pipeline separates task intake, authorization, execution, final authorization and visibility. Department execution branches share a common task record and converge on a CEO sign-off state.

```mermaid
flowchart TD
    CEO["CEO / Client"] --> INTAKE["1 · Task Intake & Routing<br/>POST /ceo-task-intake"]
    INTAKE -->|research + classify| DB[("Supabase<br/>company_tasks")]
    DB --> APPROVAL["2 · CEO Approval Gate<br/>POST /ceo-task-approval"]
    APPROVAL -->|approved| EXEC["3 · Multi-Agent Execution<br/>POST /company-task-execution"]
    APPROVAL -->|rejected| HOLD["Rejected / held"]
    EXEC --> ROUTE{"Department"}
    ROUTE --> M["Marketing Agent"]
    ROUTE --> S["Sales Agent"]
    ROUTE --> D["Development Agent"]
    M --> MR["Review → Correction → Final QA"]
    S --> SR["Review → Correction → Final QA"]
    D --> DR["Technical Review → Correction → Final QA"]
    MR -->|awaiting CEO sign-off| DB
    SR -->|awaiting CEO sign-off| DB
    DR -->|awaiting CEO sign-off| DB
    DB --> SIGN["4 · CEO Final Sign-off"]
    SIGN -->|approved| DONE["Completed"]
    SIGN -->|not approved / held| HOLD
    DB --> DASH["5 · Live CEO Dashboard<br/>GET /ceo-dashboard"]
    DONE --> DB
```

<img src="./assets/flow-divider.svg" alt="" width="100%" />

### Pipeline breakdown

| Stage | Workflow export | Webhook / interface | AI model and tools | State / responsibility |
| --- | --- | --- | --- | --- |
| 1. Task intake and routing | [AI Company – Task Management System %282%29.json](./AI%20Company%20%E2%80%93%20Task%20Management%20System%20%282%29.json) | `POST /ceo-task-intake` | Gemini 3.5 Flash Lite; Tavily Search tool | Validates the request, enriches it with research, routes by department and creates a `company_tasks` row. |
| 2. CEO approval gate | [AI Company – CEO Approval System %281%29.json](./AI%20Company%20%E2%80%93%20CEO%20Approval%20System%20%281%29.json) | `POST /ceo-task-approval` | No model; deterministic webhook + Supabase operations | Records the CEO's approve/reject decision and feedback. Only approved work should proceed. |
| 3. Execution and QA | [AI Company – Task Execution System %281%29.json](./AI%20Company%20%E2%80%93%20Task%20Execution%20System%20%281%29.json) | `POST /company-task-execution` | Gemini 2.5 Flash (Development agent); Gemini 3.5 Flash Lite (Marketing, Sales and QA/correction agents) | Runs the selected department branch, reviewer feedback, correction and final QA; stores the deliverable and awaits CEO sign-off. |
| 4. Final sign-off | [CEO Final Sign-off.json](./CEO%20Final%20Sign-off.json) | Exported webhook path field: `=CEO Final Sign-off` | No model; deterministic Supabase update | Marks approved work as completed. **Normalize this webhook path in n8n** (recommended: `ceo-final-signoff`) before using it in a production URL. |
| 5. CEO dashboard | [AI Company – CEO Dashboard %281%29.json](./AI%20Company%20%E2%80%93%20CEO%20Dashboard%20%281%29.json) | `GET /ceo-dashboard` | Python code node; no LLM | Reads task records and returns an HTML dashboard with status totals, department counts and recent tasks. |

### Department execution model

| Department | Agent responsibility | QA path |
| --- | --- | --- |
| Marketing | Produces a structured campaign deliverable with themes, objectives, platforms, content and calls-to-action. | Independent review → correction agent → final review. |
| Sales | Improves sales strategy and prepares practical recommendations without executing outreach. | Independent review → correction agent → independent final audit. |
| Development | Reviews technical proposals and code-related work, including architecture, security and test considerations. | Technical review → correction agent → final quality review. |

**Execution boundary:** the exported agent instructions prohibit publishing content, spending money, contacting customers or modifying external systems. Those actions remain outside the autonomous execution boundary unless separately designed and explicitly authorized.

## Workflow catalog

All five n8n workflow exports are retained at the repository root. Import each JSON from **n8n → Workflows → Import from File**.

| File | Purpose |
| --- | --- |
| [Task Management](./AI%20Company%20%E2%80%93%20Task%20Management%20System%20%282%29.json) | Intake, research, department routing and task creation |
| [CEO Approval](./AI%20Company%20%E2%80%93%20CEO%20Approval%20System%20%281%29.json) | Human approval gate |
| [Task Execution](./AI%20Company%20%E2%80%93%20Task%20Execution%20System%20%281%29.json) | Department agents, QA and correction |
| [CEO Final Sign-off](./CEO%20Final%20Sign-off.json) | Final completion decision |
| [CEO Dashboard](./AI%20Company%20%E2%80%93%20CEO%20Dashboard%20%281%29.json) | Read-only executive dashboard |

## Showcase

The screenshots below are the repository's eight existing captures. They are grouped into a compact two-column gallery; filenames are URL-encoded so spaces resolve correctly on GitHub.

| Workflow and orchestration | Task processing and review |
| --- | --- |
| ![Workflow capture 1](./screenshots/Screenshot%202026-12-19%20125628.png) **Workflow canvas** — orchestration layout and node connections. | ![Workflow capture 2](./screenshots/Screenshot%202026-12-19%20125652.png) **Task intake** — request processing and routing configuration. |
| ![Workflow capture 3](./screenshots/Screenshot%202026-12-19%20125711.png) **Approval pipeline** — human decision stage. | ![Workflow capture 4](./screenshots/Screenshot%202026-12-19%20125731.png) **Agent execution** — department workflow configuration. |
| ![Workflow capture 5](./screenshots/Screenshot%202026-12-19%20125744.png) **Quality control** — review and correction path. | ![Workflow capture 6](./screenshots/Screenshot%202026-12-19%20125807.png) **Data and status** — persisted task state. |

<details>
<summary><strong>Additional implementation captures</strong> — dashboard and verification evidence</summary>

| Executive dashboard | Additional system view |
| --- | --- |
| ![Dashboard capture](./screenshots/Screenshot%202026-12-19%20125856.png) **CEO dashboard** — task overview and status visibility. | ![Additional capture](./screenshots/Screenshot%202026-12-19%20145222.png) **Implementation evidence** — supplementary project capture. |

</details>

## Risk and governance

The system uses human approval as a control boundary, not as a cosmetic workflow step. Autonomy should be proportional to reversibility, external impact and blast radius.

| Action class | Examples | Reversibility / blast radius | Default control |
| --- | --- | --- | --- |
| Read-only research | Market, competitor and industry research through Tavily | High reversibility; low direct external impact | May run automatically; cite sources and mark uncertainty. |
| Internal drafting | Campaign plans, sales strategy drafts, technical reviews | Reversible; limited to internal artifacts | May run automatically after task approval; retain agent output and QA feedback. |
| Internal record updates | Task status, report and review fields in Supabase | Usually reversible; shared operational state | Restrict to scoped workflow credentials; validate task identity and allowed transitions. |
| External communication | Sending email, contacting prospects, publishing posts | Difficult to reverse; potentially broad reputational impact | Explicit human approval required; not part of the current execution scope. |
| Financial or contractual action | Ad spend, purchases, refunds, contract acceptance | High impact; potentially irreversible | Never autonomous by default; require a separate approval and audit trail. |
| Production code or infrastructure changes | Deployments, schema migrations, access-policy changes | High blast radius | Human review, tested change plan, least-privilege credentials and rollback strategy. |

**Approval invariants**

1. A task must be identified by a stable task ID before an approval decision is applied.
2. Only an explicit, valid approval state should unlock execution.
3. Department agents produce recommendations and artifacts; they do not act as the CEO.
4. Final completion requires a separate CEO sign-off.
5. Rejected, failed or uncertain work must remain visible rather than being silently marked complete.

## Supabase schema

The following is a reference schema for the documented `company_tasks` fields. It uses flexible text status columns so the workflow can evolve without an immediate database enum migration. Review it against your existing Supabase table before running it; do not recreate an existing production table blindly.

```sql
create extension if not exists pgcrypto;

create table if not exists public.company_tasks (
    id                 uuid primary key default gen_random_uuid(),
    task_title         text not null,
    department         text not null,
    priority           text not null,
    assigned_to        text not null,
    created_by         text not null default 'CEO',
    created_at         timestamptz not null default now(),
    status             text not null default 'pending',
    approval_status    text not null default 'pending',
    approved_by        text,
    approved_at        timestamptz,
    approval_feedback  text,
    workflow_status    text not null default 'pending',
    execution_status   text not null default 'not_started',
    agent_report       text,
    execution_feedback text
);

create index if not exists company_tasks_created_at_idx
    on public.company_tasks (created_at desc);

create index if not exists company_tasks_department_status_idx
    on public.company_tasks (department, workflow_status);

create index if not exists company_tasks_approval_status_idx
    on public.company_tasks (approval_status);
```

| Column | Intended use |
| --- | --- |
| `id` | Stable task identifier used by approval and sign-off webhooks |
| `task_title`, `department`, `priority`, `assigned_to` | Task definition and routing metadata |
| `created_by`, `created_at` | Origin and creation timestamp |
| `status` | Intake/business status |
| `approval_status`, `approved_by`, `approved_at`, `approval_feedback` | Initial CEO decision and audit context |
| `workflow_status`, `execution_status` | Orchestration and execution lifecycle |
| `agent_report`, `execution_feedback` | Deliverable and QA/reviewer feedback |

> **Supabase security:** enable Row Level Security (RLS) and create policies appropriate to your access model before exposing the table to client applications. Keep service-role credentials inside n8n credentials or another trusted server-side secret store; never put them in browser code.

## Quick start

### 1. Import the workflows

Import the five JSON files from the [workflow catalog](#workflow-catalog) into your n8n instance. Keep the workflow names recognizable so the pipeline is easy to operate.

### 2. Bind credentials

Create and assign n8n credentials for:

- **Google Gemini** — model access for intake and department agents.
- **Tavily API** — research tool used by the intake workflow.
- **Supabase** — database access to `public.company_tasks`.

Do not paste credentials into workflow expressions or commit them to this repository.

### 3. Provision the database

Create or verify the `company_tasks` table using the schema above. Confirm that the column names and types match the fields configured in the Supabase nodes. Apply RLS and least-privilege access policies for your deployment.

### 4. Validate webhook paths and activate

Before activation, inspect every webhook node and confirm the production paths. In particular, change the final sign-off webhook path from the exported value `=CEO Final Sign-off` to a stable slug such as `ceo-final-signoff`, then use that same path in your client.

Also verify the department Switch rules and approval guard conditions in the imported exports. The current JSON snapshot contains values that should be normalized/validated in n8n before live use. Activate the workflows only after a test run confirms each stage and database transition.

### 5. Submit a test task

Replace the host with your n8n base URL. Use the production webhook URL after activation; for manual testing, use n8n's generated `/webhook-test/` URL while the workflow is listening for a test event.

```bash
curl -X POST "https://YOUR_N8N_HOST/webhook/ceo-task-intake" \
  -H "Content-Type: application/json" \
  -d '{
    "task_title": "Prepare a competitor research brief",
    "department": "Marketing",
    "priority": "high",
    "assigned_to": "Marketing Agent"
  }'
```

Expected high-level path:

```text
Task intake → Supabase record → CEO approval
→ Department execution → QA/correction → CEO final sign-off
→ Dashboard reflects the resulting state
```

Use the task ID returned by intake for the approval and final sign-off requests. The exact request body for those gates should match the fields configured in their webhook nodes (`task_id`, `approval_status`, and `final_decision`).

## Security and privacy

**Static repository audit note:** the five exported workflow JSON files were reviewed for embedded credential values. No literal API keys, access tokens or passwords were found in the committed workflow exports. The files do contain n8n credential references/metadata, which are not secret values but should still be reviewed when sharing exports.

- Store Gemini, Tavily and Supabase secrets in n8n's encrypted credential store or a managed secret manager.
- Use least-privilege Supabase credentials and enable RLS for exposed tables.
- Keep privileged database operations server-side.
- Treat task descriptions and agent outputs as untrusted input; validate before using them in downstream systems.
- Do not expose raw webhook endpoints without appropriate authentication, rate limiting and request validation.
- Keep external side effects behind explicit human approval.
- Re-run secret scanning whenever workflow exports or configuration files change.

## Repository layout

```text
.
├── assets/
│   ├── hero-banner.svg
│   └── flow-divider.svg
├── screenshots/
│   └── 8 PNG implementation captures
├── AI Company – Task Management System %282%29.json
├── AI Company – CEO Approval System %281%29.json
├── AI Company – Task Execution System %281%29.json
├── CEO Final Sign-off.json
├── AI Company – CEO Dashboard %281%29.json
├── LICENSE
└── README.md
```

## Operational validation checklist

Before describing a deployment as production-ready, verify the following in the target n8n/Supabase environment:

- [ ] All five workflows import without missing-node or version errors.
- [ ] All webhook paths are unique, stable and protected.
- [ ] Department routing matches exactly `Marketing`, `Sales` and `Development`.
- [ ] Approval checks validate the requested decision against the stored task state.
- [ ] Execution is idempotent or protected against duplicate webhook deliveries.
- [ ] Failed agent calls and QA failures have explicit error states and retry limits.
- [ ] Final sign-off rejects unknown task IDs and non-eligible task states.
- [ ] Supabase RLS, credential scopes and retention policies are reviewed.
- [ ] Dashboard output is tested with empty, malformed and large task sets.

## License

Distributed under the MIT License. See [LICENSE](./LICENSE) for details.

---

<div align="center">

**Human judgment at the gates. Agent execution in the loop.**

Built as an applied AI engineering project.

</div>
