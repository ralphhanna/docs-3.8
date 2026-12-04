# BPMN, DMN, and advanced workflow features

OWF uses industry standards to describe business processes and decisions.

## BPMN 2.0

BPMN describes the flow of work. Use it to show:

- activities performed by people or services;
- gateways and conditions;
- events, messages, and signals;
- timers and deadlines;
- subprocesses and transactions; and
- the paths that complete or compensate work.

Start with a simple happy path. Add advanced elements only when the business process has a defined reason to use them.

## DMN

DMN describes decisions separately from the process flow. Use a decision model when a rule has its own inputs, outcomes, and ownership, or when several processes use the same decision.

Keep the decision question, inputs, outcomes, and default behavior explicit. Test boundary values and the case where no rule matches.

## Escalation

Use escalation when work needs attention from another person or role without necessarily representing a technical failure. Document who receives the escalation and how the original work continues.

## Transactions and compensation

Use transactions when a group of activities must be treated as one business operation. Use compensation when completed work needs a defined business reversal.

Compensation is not the same as deleting history. The compensating action should be modeled, tested, and recorded as part of the case history.

## Events, timers, messages, and signals

A process may wait for a timer, message, or signal. Describe:

- what causes the event;
- which instance receives it;
- what state the instance is in while waiting; and
- what happens when the event never arrives.

## Design principle

A reader should be able to explain every path without reading implementation code. If a path cannot be explained, simplify the model or document the missing business rule before continuing.
