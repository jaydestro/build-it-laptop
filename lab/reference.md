# Troubleshooting and cleanup

## Troubleshooting

| Problem | Fix |
|---|---|
| `docker run` fails or hangs | Make sure Docker Desktop is running. If the image is still downloading, pair up with a neighbor. |
| Port 8081 or 1234 is already in use | Another container is using it. Find it with `docker ps` and stop it with `docker stop <container-id>`. |
| Data Explorer won't load | Wait a few seconds after starting the emulator, then refresh. |
| The SDK can't connect | Use `http://localhost:8081` (http, not https) and check the emulator container is running with `docker ps`. |
| `copilot` asks you to sign in | Type `/login` and follow the prompts. |
| Copilot CLI is blocked for your work account | Your organization may have disabled it. Ask your admin, or use a personal account. |
| `demo.js` throws an error | Paste the error into your coding agent and ask it to fix it. |
| Your agent ignores the Azure Cosmos DB rules | Check the kit installed, and restart your agent from the project folder. |
| Your agent uses a feature the emulator doesn't support | Point it at `.github/copilot-instructions.md` and ask for the emulator-safe alternative. |
| `demo.js` breaks after the fix | The agent probably renamed a function. Ask it to keep `createRequest`, `getRequest`, `listOpenByBorough` and `closeRequest` unchanged. |

## Clean up

Stop and remove the emulator when you're finished. Its data isn't saved after the container is removed.

```bash
docker ps
docker stop <container-id>
docker rm <container-id>
```

Your `city-311` folder stays on your laptop.

## About the emulator

The Azure Cosmos DB vNext emulator supports the API for NoSQL in gateway mode, with a subset of features. A few things that matter for this lab:

- It doesn't enforce authentication, so use it only for development and testing on a trusted network.
- It doesn't report request units (RUs) and doesn't throttle, so you won't see cost numbers or 429 errors locally.
- Stored procedures, triggers and UDFs aren't supported. Full-text and hybrid search aren't supported; vector search works with DiskANN indexes.

See the [emulator documentation](https://learn.microsoft.com/azure/cosmos-db/emulator-linux) for the full feature list.

[Previous: Step 4](step-4.md) | [Table of contents](../README.md#table-of-contents)
