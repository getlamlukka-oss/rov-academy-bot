# OpenHands Implementation Prompt

You are implementing the Multi-Agent Control System described in `docs/MULTI_AGENT_ARCHITECTURE.md`.

## Mandatory first actions
1. Inspect the entire repository and current branch.
2. Read `README.md`, `index.html`, `app.js`, `styles.css`, `sw.js`, and `manifest.webmanifest`.
3. Report the actual framework, runtime, current behavior, risks, and missing pieces.
4. Create a phased implementation plan with file-level changes and test commands.
5. Do not assume that a backend, database, AI provider, queue, or credentials already exist.

## Hard constraints
- Work only on branch `feature/multi-agent-control`.
- Do not modify `main`, force-push, delete existing files, or overwrite existing user data.
- Preserve the current PWA and its question-history behavior.
- Do not add fake agent statuses, fake model responses, or demo metrics presented as real.
- Do not place API keys or provider secrets in frontend code, commits, logs, or screenshots.
- Do not merge or deploy without explicit human approval.
- Do not automate login, bypass CAPTCHA, or evade Garena access controls.
- Avoid broad dependency upgrades. Explain each new dependency and pin compatible versions.

## Implementation sequence
### Phase 1 — Audit and design
- Map existing files and behavior.
- Identify the smallest safe backend addition.
- Propose API contracts, database schema, queue semantics, and agent adapter interfaces.
- List required secrets and external services; do not fabricate them.

### Phase 2 — Backend foundation
- Add server-side configuration validation and a health endpoint.
- Add authentication and authorization before exposing job-control endpoints.
- Add durable job/task records and explicit state transitions.
- Add structured logs with secret redaction.

### Phase 3 — Orchestration
- Implement a queue and worker abstraction.
- Start with deterministic mock agents for integration tests only; label mock mode clearly.
- Add bounded retries, timeouts, cancellation, idempotency, and concurrency limits.
- Add role-based tool allow-lists.

### Phase 4 — Control UI
- Add a mobile-first control view without replacing the existing question UI.
- Display only backend-reported job, task, and agent states.
- Add job submit, detail, logs, retry, cancel, and human approval actions.
- Add accessible loading, empty, error, and offline states.

### Phase 5 — Integrations
- Add provider adapters only after the user supplies/configures credentials.
- Add GitHub branch/PR workflow with least privilege.
- Require tests and a human approval gate before merge or deployment.

### Phase 6 — Verification
- Run lint, typecheck, unit tests, integration tests, and build.
- Test unauthorized requests, invalid payloads, retries, cancellation, and concurrent jobs.
- Verify that the original PWA still works and history remains available.
- Report exact commands, results, unresolved issues, and manual setup steps.

## Required output at each milestone
- Files changed and why.
- Commands executed and actual output summary.
- Tests passed/failed.
- Security and data-migration impact.
- Remaining blockers.
- Never say a phase is complete if it has not been run and verified.
