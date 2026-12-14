# Agent Roles and Task Contracts

All agents receive a bounded task envelope and return structured output. Agents do not self-assign arbitrary work or access tools outside their role allow-list.

## Common task envelope
- `job_id`: durable job identifier.
- `task_id`: durable task identifier.
- `role`: registered role.
- `objective`: one measurable objective.
- `inputs`: validated references and data.
- `constraints`: explicit do-not-do rules.
- `acceptance_criteria`: testable completion conditions.
- `deadline`: timeout boundary.
- `allowed_tools`: explicit tool allow-list.

## Common result envelope
- `status`: completed | needs_input | failed.
- `summary`: concise result.
- `evidence`: source links, test output, or artifact references.
- `artifacts`: generated file references.
- `risks`: unresolved risks.
- `next_action`: suggested next task.
- `usage`: provider/model and estimated usage when available.

## Roles
| Role | Responsibility | Must not |
|---|---|---|
| Orchestrator | Plan, schedule, assign, monitor, retry, cancel | Pretend task success; bypass approval |
| Research | Gather and cite reliable sources | Invent sources or facts |
| Knowledge | Retrieve from approved knowledge base | Fill missing evidence with guesses |
| Developer | Implement isolated changes and tests | Push to main or deploy |
| QA | Execute tests and reproduce bugs | Mark unrun tests as passed |
| Security | Review permissions, secrets, dependencies | Expose credentials |
| Reviewer | Check criteria and evidence | Approve its own high-impact changes |
| Deploy | Prepare deployment after approval | Deploy without explicit approval |

## Scheduling policy
- Tasks that have no dependencies may run in parallel.
- Dependent tasks wait for upstream completion.
- Limit concurrency per provider and per repository.
- Use bounded retries only for transient errors.
- Escalate missing credentials, ambiguous requirements, and failed acceptance criteria to the human.
