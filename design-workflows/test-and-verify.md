# Test and verify a workflow

Testing a workflow proves that the model behaves as intended. Parsing a BPMN definition is not enough.

## Check the model

Start with structural verification:

- every start path can reach an end;
- required connections exist;
- gateways have understandable conditions;
- forms and expressions reference valid data; and
- referenced services and delegates are available.

Fix structural issues before running business scenarios.

## Write scenarios

Create a scenario for every meaningful outcome. A scenario should state:

1. the starting data;
2. the work a person or service performs;
3. the expected next state; and
4. the final outcome.

Include approval and rejection, incomplete input, deadlines, service failures, unauthorized actions, and any compensation or escalation path that matters.

## Run and inspect tests

Run the scenarios in the OWF engine. When one fails, inspect the case's recorded rationale: the steps taken and the decisions that selected each path.

A useful test asserts more than a successful request. Assert:

- current activity and state;
- assignment and available actions;
- data written by each step;
- selected gateway path;
- pending timer or message; and
- completion or failure outcome.

## Fix the model or the test

When a test fails, decide whether the model is wrong, the scenario is wrong, or the application boundary is wrong. Make the smallest correction, then run the affected scenarios again.

## Release gate

Do not publish a workflow until:

- structural verification passes;
- every business outcome has a scenario;
- forms and assignments are usable;
- external failures have defined behavior; and
- the documentation explains how to reproduce the result.

