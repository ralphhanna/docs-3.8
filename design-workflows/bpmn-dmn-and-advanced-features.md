# BPMN, DMN, and advanced features

OWF supports BPMN 2.0 and DMN, with practical features for long-running and exception-heavy processes.

## BPMN 2.0

Use activities for work, gateways for routing, events for starts and interruptions, messages and signals for communication, timers for waiting and deadlines, and subprocesses for grouped behavior. Model the happy path first, then add business-critical exceptions.

## DMN decisions

Use DMN when a rule should be reviewed and tested as a decision rather than hidden in process code. Define inputs, outcomes, rules, and default behavior for missing or invalid data.

## Escalation

Use escalation when work needs attention without necessarily cancelling the current activity. Define the trigger, recipient, and whether the original work remains available.

## Transactions and compensation

Use transactions for a coordinated group of activities with an explicit failure path. Use compensation for a business action that offsets completed work, such as reversing a reservation or notifying another system. Compensation is not the same as a database rollback.

## Events and waiting

For every timer, message, or signal, document what starts the wait, what completes or interrupts it, how the case is correlated, and what happens if the event never arrives.

Keep business behavior visible in BPMN or DMN and keep technical integration in a connector or delegate contract.
