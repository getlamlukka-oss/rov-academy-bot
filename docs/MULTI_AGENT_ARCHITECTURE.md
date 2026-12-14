# Multi-Agent Control System — Architecture

## Goal
Build a real, observable multi-agent orchestration layer for the existing ROV Academy Bot. This is an additive design. Preserve the current static/PWA application and all existing user data. Do not modify `main` directly.

## Current repository baseline
The current `main` branch is a small static PWA with `index.html`, `app.js`, `styles.css`, `sw.js`, and `manifest.webmanifest`. The README explicitly says there is no AI backend or rune knowledge base yet. The browser app stores question history in localStorage. It does not directly read or control the Garena Academy tab.

## Target topology

```text
User / Mobile Web UI
        |
        v
API Gateway + Authentication + Rate Limits
        |
        v
Orchestrator (job state machine)
  |        |         |          |
  v        v         v          v
Research  Knowledge Developer  QA/Security
Agent     Agent     Agent      Agent
  |        |         |          |
  +--------+---------+----------+
                   |
                   v
        Shared Job Store + Artifact Store
                   |
          GitHub branch / PR workflow
                   |
                   v
        Human approval before deploy
                   |
                   v
       Monitoring, logs, metrics, alerts
```

## Components

1. **Web control plane**
   - Mobile-first interface for creating jobs, viewing agent status, reviewing artifacts, and approving or cancelling work.
   - Do not expose secrets or raw provider credentials to the browser.
2. **API gateway**
   - Server-side authentication, authorization, schema validation, rate limiting, request IDs, and audit events.
3. **Orchestrator**
   - Owns job lifecycle: queued → assigned → running → review → completed / failed / cancelled.
   - Creates a task plan, assigns bounded tasks, enforces timeouts and retry budgets, and handles cancellation.
   - Agents return structured results; they do not directly mutate production data.
4. **Agent workers**
   - Research: gathers source-backed information and records citations.
   - Knowledge: retrieves only from approved knowledge sources and flags missing evidence.
   - Developer: proposes code changes on an isolated branch.
   - QA: runs tests and reports reproducible failures.
   - Security: checks secrets, permissions, unsafe actions, and dependency risks.
   - Reviewer: checks acceptance criteria and evidence before human approval.
5. **Shared state**
   - Relational database for users, jobs, tasks, agent runs, approvals, and audit events.
   - Object storage for logs, test reports, screenshots, and generated artifacts.
   - Queue for asynchronous task delivery.
6. **GitHub integration**
   - Each code task uses a dedicated branch and pull request.
   - Never push to `main` from an agent.
   - Require tests and human approval before merge/deploy.
7. **Observability**
   - Track job ID, task ID, agent ID, status, start/end time, retry count, token/cost estimate, and artifact links.
   - Store structured logs with secrets redacted.

## Suggested implementation stack
- TypeScript + Node.js API (Fastify or Express).
- PostgreSQL for durable job state.
- Redis-backed queue (BullMQ) for worker scheduling.
- Provider adapter interface so models can be swapped without changing orchestration logic.
- SSE for live status updates; polling fallback for mobile networks.
- Docker Compose for local development.
- GitHub Actions for CI.

These are proposed choices, not existing dependencies. Confirm compatibility before installing packages.

## Safety and reliability rules
- Secrets stay in server-side environment variables or a secret manager.
- Least-privilege GitHub token; no broad admin token in agents.
- Agent tools are allow-listed per role.
- Validate every tool input and output against schemas.
- Use idempotency keys for job creation and external writes.
- Retry only transient failures, with bounded exponential backoff.
- Cancellation must stop queued work and signal active workers.
- Human approval required for merging, deployment, account changes, payments, and irreversible actions.
- Never bypass CAPTCHA, authentication, access controls, or site terms.
- Do not claim an answer is verified unless a trusted source supports it.

## Initial milestones
1. Repository audit and architecture approval.
2. Backend skeleton, health endpoint, configuration validation.
3. Database schema and job/task state machine.
4. Queue + worker runner with mock agents.
5. Agent registry and provider adapters.
6. Control UI with live status, logs, retry, cancel, and approval.
7. GitHub branch/PR integration.
8. Tests, security review, deployment guide.

## Definition of done
- A user can submit a job and receive a durable job ID.
- Orchestrator creates tasks and assigns them to workers.
- UI shows real persisted status, not hard-coded demo values.
- Failed tasks expose logs and support bounded retry.
- Cancellation is respected.
- Agents cannot deploy or merge without human approval.
- Automated tests cover state transitions, authorization, retries, and cancellation.
- Existing PWA functionality and local history remain intact.
