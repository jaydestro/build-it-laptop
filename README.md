# Build It On Your Laptop: Azure Cosmos DB + GitHub Copilot CLI

In this hands-on lab you build a small API on [Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/overview), starting from an empty folder, with [GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) writing the code.

**Prefer another coding agent?** You can also do this lab in **VS Code with GitHub Copilot Chat (agent mode)**, or with **Claude Code** or **OpenAI Codex**. The walkthrough uses Copilot CLI, but the prompts, app and emulator are the same.

You build it twice. First from a one-line prompt, the way most tickets start. Then again after giving the agent context: the rules of how Azure Cosmos DB works, how your app is actually used, and what environment it runs in. You run the same test against both versions and compare.

Everything runs on your laptop against the free Azure Cosmos DB emulator. You don't need an Azure subscription, and there's no sample code to download.

**Time:** about 30 minutes once the prerequisites are installed.

---

## Prerequisites

Install and check everything below **before** the session. Venue Wi-Fi is rarely fast enough to download container images and runtimes for a whole room.

If you're using another agent, use its account and setup instead of the Copilot-specific prerequisites in items 1 and 4. Docker, Node.js and the emulator are still required.

### 1. A GitHub Copilot plan (Copilot users)

GitHub Copilot CLI works with all Copilot plans. If you get Copilot through your organization, an admin must have the Copilot CLI policy enabled in the organization's settings. If you can't start Copilot CLI with your work account, check with your admin or use a personal account.

### 2. Docker

Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (Windows, macOS or Linux). Podman also works if you already use it.

Check that it's running:

```bash
docker version
```

### 3. Node.js 22 or later

Install [Node.js](https://nodejs.org/) 22 or later (the LTS release is fine). Version 22 is needed if you install Copilot CLI with npm, and it covers everything else in this lab.

Check the version:

```bash
node --version
npm --version
```

### 4. GitHub Copilot CLI (default walkthrough)

Install it with **one** of these:

```bash
# Any platform (needs Node.js 22+)
npm install -g @github/copilot

# Windows
winget install GitHub.Copilot

# macOS or Linux
brew install --cask copilot-cli
```

Platform notes from GitHub's install docs:

- **Windows:** PowerShell (Windows PowerShell 5.1 also works)
- **macOS:** macOS 14 or later
- **Linux:** OpenSSL 3 runtime libraries (libssl and libcrypto)

Then sign in. Start it once, type `/login` and follow the prompts:

```bash
copilot
```

Type `/exit` when you're done.

### 5. The Azure Cosmos DB emulator image

Pull it ahead of time. This is the biggest download in the lab:

```bash
docker pull mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-latest
```

### 6. A terminal and a browser

Any terminal works. You'll use the browser for Data Explorer, the emulator's built-in data viewer.

### Pre-flight checklist

- [ ] `docker version` shows a running server
- [ ] `node --version` shows v22 or later
- [ ] Your chosen coding agent starts and you're signed in (`copilot` for the default walkthrough)
- [ ] The emulator image is pulled

---

## Using VS Code, Claude Code or Codex

Open the `city-311` folder you create in step 1 in your chosen tool. In VS Code, use GitHub Copilot Chat in **agent mode**. For Claude Code or Codex, start a session in that folder. Paste Prompts A through D in the same order, and approve file edits and terminal commands as needed. Instructions to start, exit or restart `copilot` apply only to the CLI walkthrough; use your tool's session controls instead.

In step 3, run `npx skills add AzureCosmosDB/cosmosdb-agent-kit` from the project folder and select your agent when prompted. The `/plugin` alternative shown there is specific to Copilot CLI. Prompt B writes `.github/copilot-instructions.md`, which Copilot reads automatically. For other agents, explicitly ask them to read and follow that file, or copy its contents into their supported project instructions. Before continuing, check that your agent can describe both the kit's rules and the local emulator constraints. Keep Prompt D's instruction to follow the environment file.

## What you're building

The API behind a 311-style service request tracker, the kind of app a city uses to log and track resident complaints. It has four jobs, which are its **access patterns**:

1. Residents file requests. Writes spike during storms and cold snaps.
2. Residents check status by request number. This is the most frequent read.
3. Staff list open requests by borough for the last 7 days.
4. Staff close requests, which changes the status from Open to Closed.

Keep these in mind. You'll give them to the agent in step 4, but not before.

## One concept to know: the partition key

When you create an Azure Cosmos DB container, you choose a **partition key**. Every item has a value for it, and Azure Cosmos DB groups items with the same value and spreads those groups across machines. Three rules follow from that:

1. **Many distinct values spread the load.** A key with only a few values sends most writes to one partition.
2. **An item's key value can't change in place.** To change it, you delete the item and write it again.
3. **id + partition key = point read.** It's the fastest, cheapest way to read one item.

Watch which partition key your agent picks.

---

## Step 1: Start the emulator (about 5 minutes)

Start the Azure Cosmos DB emulator:

```bash
docker run -d -p 8081:8081 -p 1234:1234 mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-latest
```

- The database endpoint is `http://localhost:8081`.
- Data Explorer is at [http://localhost:1234](http://localhost:1234). It can take a few seconds to come up, and it's empty for now.

Create your project folder and add the Azure Cosmos DB SDK for JavaScript:

```bash
mkdir city-311
cd city-311
npm init -y
npm install @azure/cosmos
```

## Step 2: Build it with one prompt (about 7 minutes)

In the `city-311` folder, start Copilot CLI:

```bash
copilot
```

If it asks whether to trust the folder, say yes. Then paste **Prompt A**. On purpose, it says nothing about how the app is used or how Azure Cosmos DB works.

**Prompt A**

```text
Build a Node.js API for 311 service requests on Azure Cosmos DB.
Use the @azure/cosmos SDK and the local emulator at http://localhost:8081 with the well-known emulator key.
Create requestService.js that exports createRequest, getRequest, listOpenByBorough and closeRequest.
Create demo.js that files three requests (two in Brooklyn, one of them a heat complaint), closes the heat complaint, then prints the open Brooklyn requests.
Run demo.js.
```

Approve the file writes and the command when Copilot asks. When it's done, check two things:

- **The `demo.js` output.** Did the closed heat complaint disappear from the open Brooklyn list?
- **Data Explorer.** Open the database and container the agent created. How many items are there for the heat complaint?

## Check what you built (about 3 minutes)

Open `requestService.js` and look for these four things. Your version may differ from your neighbor's, and that's part of the point.

| Look for | What it tells you |
|---|---|
| **The partition key** | If it's `/status`, closing a request can't move the item, because a key value can't change in place. An upsert writes a second copy and the original stays Open. A key with few values, like status, also sends most writes to one partition. |
| **How `getRequest` reads an item** | A query such as `SELECT * FROM c WHERE c.id = ...` searches for the item. A point read (id + partition key) goes straight to it. |
| **Where the client is created** | A new `CosmosClient` on every call wastes connections. One shared client is the norm. |
| **How queries are built** | Pasting values into SQL strings is an injection risk. Parameterized queries avoid it. |

It runs. The question is whether it does the job.

## Step 3: Add the context (about 5 minutes)

Context comes in three parts:

- **Rules:** how Azure Cosmos DB works. These come from the open-source [Azure Cosmos DB Agent Kit](https://github.com/AzureCosmosDB/cosmosdb-agent-kit).
- **Requirements:** your access patterns. Only you know these.
- **Reality:** what's actually running, written in a file Copilot reads automatically.

Exit Copilot CLI (`/exit`), then install the Agent Kit in your project folder:

```bash
npx skills add AzureCosmosDB/cosmosdb-agent-kit
```

> **Alternative:** inside Copilot CLI, run `/plugin marketplace add AzureCosmosDB/cosmosdb-agent-kit`, then `/plugin install cosmosdb@cosmosdb-agent-kit`.

Start `copilot` again and paste **Prompt B**. It writes the "reality" file for this project.

**Prompt B**

```text
Create .github/copilot-instructions.md with exactly this content:

# Target environment
This app runs against the Azure Cosmos DB vNext emulator in Docker at http://localhost:8081 (API for NoSQL, gateway mode). There is no Azure subscription.
Use only: create, read, replace, upsert and delete items; point reads; parameterized queries with projection and paging; queries scoped to one partition key; patch; single-path partition keys.
Do not use: stored procedures, triggers or UDFs; hierarchical partition keys; throughput or autoscale changes; full-text or hybrid search; Entra ID authentication; parallel cross-partition queries.
If the best production design needs one of these, say so in a code comment and use the emulator-safe alternative.
```

Exit and restart `copilot` so it loads the kit and the new file. To check, ask:

```text
What environment does this project target?
```

It should describe the local emulator.

## Step 4: Review and rebuild (about 8 minutes)

Paste **Prompt C**. It gives the agent your requirements and asks for a review before it changes anything.

**Prompt C**

```text
Access patterns for this app:
1. Residents create requests; volume spikes during storms
2. Residents check status by request number (the most frequent read)
3. Staff list open requests by borough for the last 7 days
4. Staff close requests
Review requestService.js against these patterns: the partition key, the data model and the SDK usage.
Tell me what will break in production before changing anything.
```

Read what it finds, then paste **Prompt D**.

**Prompt D**

```text
Fix it. Write to a new container named ServiceRequestsV2 so I can compare.
Keep the exported functions so demo.js runs unchanged.
Stay within .github/copilot-instructions.md.
Then run demo.js.
```

Approve the edits, then check the same two things as in step 2: the `demo.js` output, and the new `ServiceRequestsV2` container in Data Explorer.

A good result usually includes the following, though the details vary from run to run:

- A partition key that never changes during a request's life and spreads writes, often borough plus month, carried in the request number
- Status checks as point reads (id + partition key) instead of queries
- Closing a request as an in-place patch, so the item never moves
- One shared client with retry settings, and parameterized, paged queries

If the agent proposes something the emulator doesn't support, such as a hierarchical partition key, that's often a good production idea. Ask it for the emulator-safe version.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `docker run` fails or hangs | Make sure Docker Desktop is running. If the image is still downloading, pair up with a neighbor. |
| Port 8081 or 1234 is already in use | Another container is using it. Find it with `docker ps` and stop it with `docker stop <container-id>`. |
| Data Explorer won't load | Wait a few seconds after starting the emulator, then refresh. |
| The SDK can't connect | Use `http://localhost:8081` (http, not https) and check the emulator container is running with `docker ps`. |
| `copilot` asks you to sign in | Type `/login` and follow the prompts. |
| Copilot CLI is blocked for your work account | Your organization may have disabled it. Ask your admin, or use a personal account. |
| `demo.js` throws an error | Paste the error into Copilot CLI and ask it to fix it. |
| Copilot ignores the Azure Cosmos DB rules | Check the kit installed, and restart `copilot` from the project folder. |
| Copilot uses a feature the emulator doesn't support | Point it at `.github/copilot-instructions.md` and ask for the emulator-safe alternative. |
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

## Take it with you

1. **Write your access patterns into the prompt.**
2. **Pick a partition key that never changes.**
3. **Tell the agent what's actually running.**

Rules from the kit. Requirements from you. Reality from your environment.

## Learn more

- [Azure Cosmos DB overview](https://learn.microsoft.com/azure/cosmos-db/overview)
- **Repo:** [Explore the Azure Cosmos DB Agent Kit](https://github.com/AzureCosmosDB/cosmosdb-agent-kit)
- **Emulator:** [Get started with the Azure Cosmos DB emulator (Linux, vNext)](https://learn.microsoft.com/azure/cosmos-db/emulator-linux)
- [Install GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- **Devblog:** [Read about GitHub Copilot CLI + Azure Cosmos DB Agent Kit](https://devblogs.microsoft.com/cosmosdb/github-copilot-cli-cosmos-db-agent-kit)
