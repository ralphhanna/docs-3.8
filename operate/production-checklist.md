# Production readiness

Use this checklist before exposing an OWF deployment to real business work.

## Workflow

- Happy path and important exception paths are modeled.
- Inputs, outputs, assignments, deadlines, and escalation behavior are documented.
- BPMN and DMN models are checked.
- Representative scenarios include invalid data and dependency failure.
- Model versions and migration expectations are recorded.
- Compensation and manual recovery paths are understood.

## Runtime

- Use MongoDB or another supported durable configuration for long-running cases.
- Use SQLite only when its deployment limits fit the workload.
- Do not use in-memory persistence for business-critical cases.
- Protect the runtime with HTTPS and application authentication.
- Store secrets outside models and source control.
- Configure logs, metrics, retention, alerting, backups, and restore tests.
- Pin compatible OWF, database, connector, and application versions.

## Multiple servers

Use shared durable state, compatible configuration and model versions, consistent event routing, idempotency for retried work, tested health checks, and a documented upgrade and rollback sequence.

## Ownership

Name owners for workflow releases, application integration, runtime and database, security and secrets, business escalation, and incident response. The team should be able to detect a problem, protect the case, recover safely, and learn from the outcome.
