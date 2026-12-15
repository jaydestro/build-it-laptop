# Prerequisites and agent setup

Install and check everything below **before** the session. Venue Wi-Fi is rarely fast enough to download container images and runtimes for a whole room.

If you're using another agent, use its account and setup instead of the Copilot-specific prerequisites in items 1 and 4. Docker, Node.js and the emulator are still required.

## 1. A GitHub Copilot plan (Copilot users)

GitHub Copilot CLI works with all Copilot plans. If you get Copilot through your organization, an admin must have the Copilot CLI policy enabled in the organization's settings. If you can't start Copilot CLI with your work account, check with your admin or use a personal account.

## 2. Docker

Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (Windows, macOS or Linux). Podman also works if you already use it.

Check that it's running:

```bash
docker version
```

## 3. Node.js 22 or later

Install [Node.js](https://nodejs.org/) 22 or later (the LTS release is fine). Version 22 is needed if you install Copilot CLI with npm, and it covers everything else in this lab.

Check the version:

```bash
node --version
npm --version
```

## 4. GitHub Copilot CLI (default walkthrough)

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

## 5. The Azure Cosmos DB emulator image

Pull it ahead of time. This is the biggest download in the lab:

```bash
docker pull mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-latest
```

## 6. A terminal and a browser

Any terminal works. You'll use the browser for Data Explorer, the emulator's built-in data viewer.

## Using VS Code, Claude Code or Codex

Open the `city-311` folder you create in step 1 in your chosen tool. In VS Code, use GitHub Copilot Chat in **agent mode**. For Claude Code or Codex, start a session in that folder. Paste Prompts A through D in the same order, and approve file edits and terminal commands as needed. Instructions to start, exit or restart `copilot` apply only to the CLI walkthrough; use your tool's session controls instead.

In step 3, run `npx skills add AzureCosmosDB/cosmosdb-agent-kit` from the project folder and select your agent when prompted. The `/plugin` alternative shown there is specific to Copilot CLI. Prompt B writes `.github/copilot-instructions.md`, which Copilot reads automatically. For other agents, explicitly ask them to read and follow that file, or copy its contents into their supported project instructions. Before continuing, check that your agent can describe both the kit's rules and the local emulator constraints. Keep Prompt D's instruction to follow the environment file.

## Pre-flight checklist

- [ ] `docker version` shows a running server
- [ ] `node --version` shows v22 or later
- [ ] Your chosen coding agent starts and you're signed in (`copilot` for the default walkthrough)
- [ ] The emulator image is pulled

[Table of contents](../README.md#table-of-contents) | [Next: Step 1](step-1.md)
