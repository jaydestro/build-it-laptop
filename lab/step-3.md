# Step 3: Add the context

**Time:** about 5 minutes. Start with the app you built in [step 2](step-2.md).

Context comes in three parts:

- **Rules:** how Azure Cosmos DB works. These come from the open-source [Azure Cosmos DB Agent Kit](https://github.com/AzureCosmosDB/cosmosdb-agent-kit).
- **Requirements:** your access patterns. Only you know these.
- **Reality:** what's actually running, written in a file Copilot reads automatically.

## Install the Agent Kit

Exit Copilot CLI (`/exit`), then install the Agent Kit in your `city-311` project folder:

```bash
npx skills add AzureCosmosDB/cosmosdb-agent-kit
```

Select your agent when prompted.

> **Alternative:** inside Copilot CLI, run `/plugin marketplace add AzureCosmosDB/cosmosdb-agent-kit`, then `/plugin install cosmosdb@cosmosdb-agent-kit`.

Start `copilot` again and paste **Prompt B** into your agent. It writes the "reality" file for this project. For other agents, use your tool's session controls instead of the Copilot CLI commands.

## Prompt B: Set the target environment

```text
Create .github/copilot-instructions.md with exactly this content:

# Target environment
This app runs against the Azure Cosmos DB vNext emulator in Docker at http://localhost:8081 (API for NoSQL, gateway mode). There is no Azure subscription.
Use only: create, read, replace, upsert and delete items; point reads; parameterized queries with projection and paging; queries scoped to one partition key; patch; single-path partition keys.
Do not use: stored procedures, triggers or UDFs; hierarchical partition keys; throughput or autoscale changes; full-text or hybrid search; Entra ID authentication; parallel cross-partition queries.
If the best production design needs one of these, say so in a code comment and use the emulator-safe alternative.
```

## Check the context

Exit and restart `copilot` so it loads the kit and the new file. If you're using Claude Code or Codex, explicitly ask it to read and follow `.github/copilot-instructions.md`, or copy its contents into its supported project instructions.

To check, ask:

```text
What environment does this project target?
```

It should describe the local emulator. Before continuing, also check that your agent can describe the kit's rules.

[Previous: Step 2](step-2.md) | [Table of contents](../README.md#table-of-contents) | [Next: Step 4](step-4.md)
