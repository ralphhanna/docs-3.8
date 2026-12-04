# Forms, data, and assignment

A workflow becomes useful when it makes the work and the information at each step explicit.

## Define data before the form

For each activity, identify:

- the values that enter the workflow;
- the values the user must provide;
- the values a service calculates;
- the values a decision reads; and
- the values the final outcome must preserve.

Use stable, meaningful names. Keep the data contract visible in the model and in the application that starts or completes the workflow.

## Design forms around a decision

A form should collect only the information needed to complete the activity or make the next decision.

For every field, document:

- its name and type;
- whether it is required;
- who may see or edit it;
- how it is validated; and
- what happens when the value is missing or invalid.

Do not hide business rules only in a form. The workflow and its tests must still explain what happens when data is incomplete or changed.

## Assign work deliberately

A user task should identify who is expected to act. Distinguish between:

- who may see the work;
- who may claim it;
- who may complete it; and
- what happens when the expected person is unavailable.

Use users, groups, roles, and candidate rules consistently with the host application's authorization model.

## Keep application and workflow data separate

The application may own customer records, identities, and permissions. The workflow should carry the values it needs to make progress and should refer back to the application when it needs authoritative data.

Avoid copying sensitive or rapidly changing records into every workflow instance unless the process requires a historical snapshot.

## Review checklist

Before testing, confirm:

- every user task has a usable form;
- required fields are validated;
- assignment rules are understandable;
- service tasks document their inputs and outputs; and
- the model and application use the same field names.

Continue with [Test and verify a workflow](test-workflow.md).
