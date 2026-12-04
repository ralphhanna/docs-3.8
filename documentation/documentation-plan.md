# Editorial standards and documentation plan

This document defines how the OWF 3.8 documentation should be maintained.

## Information architecture

The user journey is organized around:

1. **Get Started** — what OWF is, how to try it, and how to run a first workflow.
2. **Design Workflows** — BPMN modeling, forms, data, decisions, timers, and verification.
3. **Integrate Applications** — APIs, connectors, delegates, embedded UI, messaging, and agents.
4. **Operate OWF** — installation, configuration, deployment, monitoring, security, and maintenance.
5. **Reference** — terminology and version-specific API, CLI, and configuration details.

The online demo, local installation, and application integration are the primary A/B/C entry points. Internal architecture and development material should remain separate from the user journey.

## Progressive examples

Use the same examples throughout the documentation:

- **Hello** — start and complete the smallest workflow.
- **Leave Application** — forms, assignments, decisions, rules, deadlines, and tests.
- **HR Application** — integration, connectors, security, embedded UI, and operational concerns.

Readers should gain complexity without having to learn a new business domain on every page.

## Writing rules

- Start with the user's goal.
- Explain the concept before the mechanics.
- Use one authoritative page for each subject.
- Prefer short procedures and verified examples.
- Define a term the first time it appears.
- Use the same name for a concept in the UI, model, API, and tests.
- State prerequisites and expected results.
- Distinguish OWF behavior from host-application behavior.
- Mark draft or version-specific behavior clearly.
- Do not imply that an example was executed unless it was executed.

## Verification workflow

The initial documentation package is now structured. Before publishing it as final:

- verify commands and API examples against OWF 3.8;
- verify navigation and labels against the actual application;
- test every tutorial from a clean environment;
- check links and code blocks during the documentation build;
- add screenshots and video links only after the UI is stable; and
- record unresolved assumptions rather than silently guessing.

