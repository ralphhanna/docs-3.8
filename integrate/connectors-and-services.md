# Connectors and services

Connectors and delegates are the boundary between a workflow and an external API, database, queue, file service, or internal application service.

## Define a contract

Document the operation, request and response shape, authentication, timeout, retry policy, idempotency behavior, failure categories, and workflow response for each failure. Prefer a versioned contract; for HTTP services, publish an OpenAPI document or equivalent.

## Keep secrets out of models

Do not put passwords, tokens, private keys, or environment-specific URLs in BPMN or DMN. Resolve them through deployment configuration or a secret manager.

## Make retries safe

Retries are safe only when repeating the operation is safe. Use an idempotency key for operations such as creating an order, charging a customer, or sending a notification.

For each failure choose whether to retry, wait for an operator, take an alternate path, compensate, or fail with a clear reason.

## Delegates and observability

Keep delegates small and observable. Validate inputs, call the dependency, return structured results, and report failures with enough context to diagnose the case without leaking sensitive data. Record correlation IDs and monitor latency, retries, failures, and cases waiting on external systems.
