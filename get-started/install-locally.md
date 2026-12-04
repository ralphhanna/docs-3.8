# Install OWF locally

Use a native Node.js setup for development or Docker for a repeatable packaged environment.

## Choose a persistence mode

- **In-memory** is convenient for evaluation and tests, but state is lost when the process stops.
- **SQLite** suits a lightweight local installation.
- **MongoDB** is the durable option for long-running cases and shared deployments.

## Native setup

Prerequisites: Node.js 20 or later, npm, and a browser.

```bash
npx bpmn-server init my-owf-app --memory
cd my-owf-app
npm run setup
npm start
```

Open the local URL printed by the application. Before using the installation for real work, configure durable persistence.

## Docker setup

Use the Docker files supplied for the OWF release you are running. A typical setup is:

```bash
curl -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/master/docker/docker-compose.yml
curl -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/master/docker/setup.sh
sh setup.sh
```

On Windows, use `curl.exe` and the release's Windows startup script:

```powershell
curl.exe -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/master/docker/docker-compose.yml
curl.exe -fLO https://raw.githubusercontent.com/bpmnServer/bpmn-server/master/docker/up.cmd
.\up.cmd
```

Review database, authentication, secrets, network, and logging settings before exposing a deployment publicly.

## Next

- [Run your first workflow](run-first-workflow.md)
- [Integrate OWF with your app](../integrate/integrate-with-your-app.md)
- [Production readiness](../operate/production-checklist.md)
