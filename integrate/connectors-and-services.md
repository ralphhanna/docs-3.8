# Connectors and services

A connector is the boundary between a workflow and an external service.

## Prefer explicit contracts

For every connector, document:

- the operation it calls;
- required inputs and returned outputs;
- authentication method;
- timeout and retry policy;
- rate limits;
- idempotency behavior; and
- the workflow path for failure.

OWF can use connectors described by an OpenAPI document. Treat the document as the contract, and keep secrets in the application or deployment secret store rather than in the workflow model.

## Keep service tasks safe

A service task may be retried or repeated after a timeout. Design external operations so that a duplicate request is safe, or record an idempotency key with the business operation.

Do not assume that a timeout means the external service did nothing. The workflow must define how to reconcile an uncertain result.

## Delegate application-specific behavior

Use a delegate when the operation belongs to the host application or needs application-specific context. Keep the delegate small and test its inputs, outputs, and failure behavior.

## Observe the boundary

Record enough information to diagnose a failed service without logging secrets or unnecessary personal data. The workflow history should make clear which service path ran and what decision followed.

Continue with [Monitor and analyze](../operate/monitor-and-analyze.md).
