# Build with an AI agent

OWF can be explored and extended with help from an AI agent. Treat the workflow model as a business artifact that requires review.

## Start from the server guidance

Point the agent to the server's `/llms.txt` guidance, `/ai/key` and its permitted scope, and the versioned API description such as `/api/v3/openapi.json`. Use the paths exposed by the server you are actually using.

## A safe build loop

Ask the agent to inspect available models and constraints, describe the intended process, build or update BPMN and DMN artifacts, run structural checks, fix reported problems, save a named version, test representative paths, run a case with non-sensitive data, and report the resulting instance, activities, decisions, and rationale.

The human owner reviews data handling, assignments, integrations, and the release decision.

## Safety boundaries

- Use demo or synthetic data while exploring.
- Do not provide secrets the agent does not need.
- Require confirmation before publishing or deleting production models.
- Require confirmation before external side effects.
- Ask the agent to distinguish verified results from proposed commands.
- Preserve model versions and test evidence for review and rollback.

Try the online experience at [try.omniworkflow.com](https://try.omniworkflow.com).
