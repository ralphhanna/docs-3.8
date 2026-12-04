# Install OWF locally

Choose a local installation when you want to build and run your own application.

## Prerequisites

- Node.js 20 or later.
- A terminal.
- A browser for the local web application.

For a first evaluation, use in-memory storage. It needs no database server, but its state is lost when the process stops.

## Native Node.js installation

Create a sample application:

```sh
npx bpmn-server init my-app --memory
cd my-app
npm run setup
npm start
```

Open the address printed by the server, normally `http://localhost:3000`. The first setup creates an administrator and a generated password or setup token. Store those credentials securely.

The generated application includes sample workflows and the scripts needed to start, test, and operate it.

## Durable local storage

Use a durable database when you need workflow instances to survive restarts.

- **MongoDB** is suitable for durable, long-running cases.
- **SQLite** is useful for a lightweight local deployment.
- **In-memory storage** is for evaluation and tests; it is not durable.

Follow the generated application's configuration and the current OWF installation guide when choosing the database connection.

## Docker

The Docker setup can run OWF with a memory database or MongoDB:

```sh
# Linux or macOS
curl -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/main/docker/docker-compose.yml
curl -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/main/docker/setup.sh
sh setup.sh

# Windows PowerShell
curl.exe -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/main/docker/docker-compose.yml
curl.exe -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/main/docker/up.cmd
.\up.cmd
```

Then use the OWF command-line helpers to check status, read logs, and open the console.

## Before exposing a server

A public deployment needs more than a running process:

- HTTPS;
- authentication and authorization;
- durable storage;
- backups;
- a controlled administrator account; and
- monitoring and useful logs.

Never put an unauthenticated workflow server on a public address.

## Next

- [Run your first workflow](run-first-workflow.md)
- [Integrate OWF with your app](../integrate/integrate-with-your-app.md)
- [Production readiness](../operate/production-checklist.md)
