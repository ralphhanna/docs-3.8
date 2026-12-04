# Integrate OWF with your app

OWF can run inside an application or as a separate workflow service. Choose the boundary that fits deployment, ownership, and scaling needs.

## Define the boundary

When embedded, workflow execution stays close to application code. As a separate server, OWF can serve multiple applications and be operated independently.

Make ownership explicit:

- the application owns identity and authentication;
- OWF owns models, instances, activities, and execution state;
- applications and services own their business records;
- the integration contract defines exchanged data; and
- persistence determines what survives a restart.

## Case lifecycle

An integration normally selects a model version, starts an instance with validated input, shows or assigns current work, completes tasks or receives events, invokes services, inspects state and history, and reads the final outcome.

Treat the case ID and instance ID as durable references. Do not expose only a screen label or internal activity name.

## Service contracts

Document request and response data, timeout, retries, idempotency, error categories, correlation, and compensation. Keep credentials outside models. See [Connectors and services](connectors-and-services.md).

OWF supports concurrent execution and multi-server deployments. Shared durable state, compatible configuration and model versions, and deliberate event routing are required before adding servers.
