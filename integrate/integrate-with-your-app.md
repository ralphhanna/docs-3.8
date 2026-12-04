# Integrate OWF with your application

OWF can run inside a Node.js application or as a separate workflow server that your application calls.

## Choose a deployment shape

### Embed the engine

Embed OWF when the application and workflow engine share a process, deployment, and data boundary. This is useful when you want direct access to the engine and your application controls the surrounding UI and services.

### Run a separate server

Run OWF separately when you want an independent workflow service, a dedicated web application, or multiple applications to use the same workflow runtime.

In both cases, define which system owns:

- users and authentication;
- business records;
- workflow data;
- persistence and backups; and
- the API contract between systems.

## Start and interact with workflows

An application typically:

1. starts an instance with validated input;
2. receives a case or instance identifier;
3. presents available user work;
4. completes tasks with validated data;
5. sends or receives messages and signals; and
6. reads current state, history, and outcome.

Use the OWF API or client library appropriate to the deployment. Keep application authentication and authorization explicit; do not treat a workflow identifier as permission to access a case.

## Integrate services

Service tasks may call application services, delegates, or connectors. Define:

- the input and output contract;
- timeout and retry behavior;
- idempotency and duplicate handling;
- authentication and secret ownership; and
- the failure or compensation path.

## Scale safely

OWF supports concurrent workflow execution and multi-server deployments. Use shared durable persistence and a deployment strategy that ensures all servers use compatible models, configuration, and authentication rules.

## Next

- [Connectors and services](connectors-and-services.md)
- [Monitor and analyze](../operate/monitor-and-analyze.md)
- [Production readiness](../operate/production-checklist.md)
