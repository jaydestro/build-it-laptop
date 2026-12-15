# Prompt B: Set the target environment

Use this in [step 3](../README.md#step-3-add-the-context-about-5-minutes), after installing the Azure Cosmos DB Agent Kit. Paste the following into your coding agent.

```text
Create .github/copilot-instructions.md with exactly this content:

# Target environment
This app runs against the Azure Cosmos DB vNext emulator in Docker at http://localhost:8081 (API for NoSQL, gateway mode). There is no Azure subscription.
Use only: create, read, replace, upsert and delete items; point reads; parameterized queries with projection and paging; queries scoped to one partition key; patch; single-path partition keys.
Do not use: stored procedures, triggers or UDFs; hierarchical partition keys; throughput or autoscale changes; full-text or hybrid search; Entra ID authentication; parallel cross-partition queries.
If the best production design needs one of these, say so in a code comment and use the emulator-safe alternative.
```

Return to [step 3 to reload and check the environment instructions](../README.md#step-3-add-the-context-about-5-minutes). If you're using Claude Code or Codex, follow the [alternative-agent guidance](../README.md#using-vs-code-claude-code-or-codex) so your agent reads this file.

[Previous prompt: A](prompt-a.md) | [Table of contents](../README.md#table-of-contents) | [Next prompt: C](prompt-c.md)
