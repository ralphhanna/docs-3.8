# Monitor and analyze workflows

Monitoring answers what is happening now. Analysis explains what happened and what should improve.

## Monitor current work

Track:

- active workflow instances;
- current activities and waiting states;
- assigned and unassigned user tasks;
- timers, messages, and signals waiting to be received;
- failed or escalated work; and
- instances approaching a deadline.

Use a business-facing case ID where people need to find a case, and retain the engine's instance identifier for technical support.

## Analyze history and rationale

Use execution history to understand the path a case took. Use rationale to explain which activity ran, which condition matched, and why the instance moved to its current state.

When investigating an issue, record:

- the model version;
- instance and case identifiers;
- current state;
- relevant data values;
- history and rationale; and
- external calls or messages involved.

## Measure outcomes

Useful measures include:

- time from start to completion;
- time spent waiting at each activity;
- volume by outcome;
- failure and escalation rates;
- rework or compensation frequency; and
- service latency and error rate.

Metrics should answer a business question. Avoid collecting numbers that nobody will use.

## Improve the process

Use findings to improve the model, forms, assignments, service boundaries, or tests. Every change that affects a business path should add or update a scenario.

Continue with [Production readiness](production-checklist.md).
