# Forms, data, and assignment

A useful workflow makes information and ownership explicit.

## Define the data

Identify inputs at case start, values collected by user tasks, calculated values, decision inputs, and final outputs. Use stable names and document the meaning, type, and required status of important values.

## Design forms around decisions

Collect only what the next step needs. For each field define its label, type, allowed values, validation, required status, visibility, and owning activity. Keep routing rules in a decision or application service so they can be tested independently.

## Make assignment visible

For every user task, answer:

1. Who may see it?
2. Who may claim or receive it?
3. Who may complete it?
4. What happens if it is not completed on time?
5. What data is written when it completes?

Assignment may use a user, role, group, queue, or application rule. The host application owns authentication and authorization; the workflow describes work and ownership.

## Keep the boundary clear

OWF stores workflow state according to its persistence configuration. Your application remains the source of truth for identity, customer records, billing, and access policy unless you intentionally model those concerns in the workflow.

Before testing, confirm that every input has an owner, every user task has an assignment rule, invalid data has a defined path, and sensitive data follows your application's policy.
