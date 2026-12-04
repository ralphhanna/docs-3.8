# Production readiness

Before running a workflow in production, confirm the process, application, and runtime are ready together.

## Workflow readiness

- The model passes structural verification.
- Every meaningful path has a scenario.
- Decisions, forms, assignments, timers, escalations, and compensation are documented.
- Service tasks have timeout, retry, duplicate, and failure behavior.
- Model changes have a review and migration plan.

## Runtime readiness

- Use MongoDB or SQLite when state must survive restarts; use in-memory storage only for evaluation and tests.
- Configure backups and verify that restoration works.
- Use HTTPS, authentication, and least-privilege authorization.
- Store credentials and service secrets outside models and source code.
- Set up logs, health checks, and useful metrics.
- Confirm all server instances use compatible configuration and model versions.

## Multi-server readiness

OWF supports concurrent execution and horizontal scaling across multiple servers. A multi-server deployment needs:

- shared durable workflow state;
- a clear strategy for routing work and events;
- compatible application and model versions;
- coordinated configuration and secrets; and
- a plan for upgrades and rollback.

Test failover and duplicate delivery before relying on the deployment.

## Operational readiness

Document who responds to:

- a failed service;
- an overdue task;
- an escalation;
- a stuck message or timer;
- a failed deployment; and
- a data restoration event.

A workflow is production-ready when people know what to do when the normal path does not work.
