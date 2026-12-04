# Build workflows with an AI agent

OWF provides machine-readable guidance so an AI agent can work with a specific server without guessing its capabilities.

## Start with the server

Read the server's `/llms.txt` first. It describes the server's API, services, connectors, user groups, rules, and workflow-building guide.

For an authenticated server, use the person's temporary agent link, such as `/ai/key`. The agent acts with the permissions the person granted and never with more access than that person has.

## Use the server's contracts

Use the server's OpenAPI document for API operations:

```
GET https://<server>/api/v3/openapi.json
```

Use the API rather than assuming that a browser action or an invented route exists.

## Follow the build-and-test loop

1. Read `/llms.txt` and the guide it points to.
2. Write the model: steps, owners, forms, decisions, and exceptions.
3. Check the model with the server.
4. Fix what the server reports and check again.
5. Save the model.
6. Write scenarios and save them.
7. Run the tests in the engine.
8. When a test fails, inspect the case's rationale.
9. Fix the model or test, then repeat until the result is acceptable.
10. Give the user the model link and test results exactly as the server reported them.

A model that parses is not necessarily a model that behaves correctly.

## Safety boundaries

- Treat the HR demonstration as read-only.
- Do not put secrets in a model or prompt.
- Do not claim a test passed unless the server reported it.
- Confirm before making changes to a shared or public server.
