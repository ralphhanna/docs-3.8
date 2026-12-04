# What is OWF?

OWF is a Business Process Management (BPM) system that follows industry standards, including BPMN and DMN. It lets you design, test, run, and analyze workflows while integrating them with your applications.

You use OWF when work must move through several steps, involve different people or systems, collect information, and follow rules. OWF gives that work a visible, repeatable path instead of leaving it scattered across email, screens, and application code.

## What OWF does—and how to see it in action

OWF takes a process through four connected stages:

- **Design** the work with BPMN workflow models and DMN decisions.
- **Test and verify** the model and its meaningful paths before it is put into use.
- **Integrate and deploy** the workflow with your application, services, users, and data.
- **Monitor and analyze** current state, data, execution history, rationale, and outcomes.

Across these stages, OWF coordinates people and systems through user tasks, forms, services, events, decisions, and application integrations.

The OWF Engine is lightweight while still providing a rich set of workflow capabilities. Its core component provides workflow persistence, with MongoDB support for durable, long-running cases. Database plugins also support SQLite and in-memory execution; SQLite suits lightweight deployments, while in-memory mode is intended for evaluation and testing and does not survive restarts.

OWF supports concurrent workflow execution and horizontal scaling across multiple servers, allowing applications to distribute work while sharing durable workflow state. It supports BPMN 2.0 and DMN standards, with advanced features including escalation, transactions, and compensation.

You can explore these capabilities in two ways:

1. **See a full integrated application**  
   Explore the live demonstration at [demo.omniworkflow.com](https://demo.omniworkflow.com). A demonstration video is coming soon.

2. **Design (model) a workflow**  
   Follow [Design your first workflow](../design-workflows/design-first-workflow.md) to learn the modeling approach, or watch the [workflow-modeling video](https://omniworkflow.com/videos/#1-modeling).

A model describes the process. An instance is one running case of that process.

## When OWF is useful

OWF is a good fit when a process has one or more of these characteristics:

- it has a clear beginning and end;
- different people or systems own different steps;
- decisions depend on information collected along the way;
- work can wait for a person, a service, a timer, or an event; or
- the business needs to see where each case is and what happened.

Examples include approvals, claims, onboarding, purchasing, service requests, and other case-based work.

## What you need to know

You do not need to learn every BPMN or DMN concept before using OWF. Start with the outcome you want, then describe the people, systems, information, decisions, and exceptions involved.

The rest of the documentation introduces those ideas when they become useful:

- [Run your first workflow](../get-started/run-first-workflow.md) shows the smallest end-to-end example.
- [Design your first workflow](../design-workflows/design-first-workflow.md) adds data, assignment, decisions, and exceptions.
- [Test a workflow](../design-workflows/test-workflow.md) shows how to verify behavior before release.

## Curious about the word “workflow”?

If you want the general background before continuing, read [What is a workflow?](what-is-a-workflow.md). It is optional; you can also go straight to the first tutorial.
