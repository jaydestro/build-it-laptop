# Step 2: Build it with one prompt

**Time:** about 7 minutes, plus 3 minutes to check the code.

## Start your agent

In the `city-311` folder from [step 1](step-1.md), start Copilot CLI:

```bash
copilot
```

If you're using VS Code, Claude Code or Codex, open your agent session in that folder instead.

If it asks whether to trust the folder, say yes. Then paste **Prompt A** into your agent. On purpose, it says nothing about how the app is used or how Azure Cosmos DB works.

## Prompt A: Build the first version

```text
Build a Node.js API for 311 service requests on Azure Cosmos DB.
Use the @azure/cosmos SDK and the local emulator at http://localhost:8081 with the well-known emulator key.
Create requestService.js that exports createRequest, getRequest, listOpenByBorough and closeRequest.
Create demo.js that files three requests (two in Brooklyn, one of them a heat complaint), closes the heat complaint, then prints the open Brooklyn requests.
Run demo.js.
```

Approve the file writes and the command when your agent asks. When it's done, check two things:

- **The `demo.js` output.** Did the closed heat complaint disappear from the open Brooklyn list?
- **Data Explorer.** Open [http://localhost:1234](http://localhost:1234), then the database and container the agent created. How many items are there for the heat complaint?

## Check what you built

Open `requestService.js` and look for these four things. Your version may differ from your neighbor's, and that's part of the point.

| Look for | What it tells you |
|---|---|
| **The partition key** | If it's `/status`, closing a request can't move the item, because a key value can't change in place. An upsert writes a second copy and the original stays Open. A key with few values, like status, also sends most writes to one partition. |
| **How `getRequest` reads an item** | A query such as `SELECT * FROM c WHERE c.id = ...` searches for the item. A point read (id + partition key) goes straight to it. |
| **Where the client is created** | A new `CosmosClient` on every call wastes connections. One shared client is the norm. |
| **How queries are built** | Pasting values into SQL strings is an injection risk. Parameterized queries avoid it. |

It runs. The question is whether it does the job.

[Previous: Step 1](step-1.md) | [Table of contents](../README.md#table-of-contents) | [Next: Step 3](step-3.md)
