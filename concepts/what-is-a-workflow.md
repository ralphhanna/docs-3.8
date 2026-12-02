# What is a workflow?

A workflow is a description of work that moves through a known sequence.

It identifies:

- what starts the work;
- which activities must happen;
- who or what performs each activity;
- what information is needed;
- which decisions can change the path; and
- how the work finishes or handles an exception.

## Model and instance

A **workflow model** is the reusable definition of a process.

A **workflow instance** is one running case of that model. For example, the model may describe a leave application, while each employee's request is a separate instance.

```text
model  ->  start an instance  ->  activities become available
                                      |
                                      v
                             people and services act
                                      |
                                      v
                              the instance completes
```

## A workflow can wait

A workflow may pause while it waits for:

- a person to complete a user task;
- an application or service to respond;
- a timer or deadline;
- a message or signal; or
- a decision based on the instance data.

Waiting is not automatically an error. It is often the expected state of a process.

## Data and history

Workflow data is the information used by the process. A form can collect it, an expression can read it, a service can update it, and a gateway can use it to choose a path.

The instance also has a history. Its current state tells you what needs attention now; its history explains how it arrived there.

## In OWF

OWF represents workflows with BPMN models and runs instances of those models. It can coordinate human work, application work, and the transitions between them.

Return to [What is OWF?](what-is-owf.md) when you are ready to see how these ideas fit into OWF.
