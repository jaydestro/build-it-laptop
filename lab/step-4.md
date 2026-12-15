# Step 4: Review and rebuild

**Time:** about 8 minutes. Use the `city-311` project with the kit and environment instructions loaded in [step 3](step-3.md).

Paste **Prompt C** into your agent. It gives the agent your requirements and asks for a review before it changes anything.

## Prompt C: Review against access patterns

```text
Access patterns for this app:
1. Residents create requests; volume spikes during storms
2. Residents check status by request number (the most frequent read)
3. Staff list open requests by borough for the last 7 days
4. Staff close requests
Review requestService.js against these patterns: the partition key, the data model and the SDK usage.
Tell me what will break in production before changing anything.
```

Read what it finds, then paste **Prompt D** into the same session.

## Prompt D: Rebuild with context

```text
Fix it. Write to a new container named ServiceRequestsV2 so I can compare.
Keep the exported functions so demo.js runs unchanged.
Stay within .github/copilot-instructions.md.
Then run demo.js.
```

## Compare the results

Approve the edits, then check the same two things as in step 2: the `demo.js` output, and the new `ServiceRequestsV2` container in [Data Explorer](http://localhost:1234).

A good result usually includes the following, though the details vary from run to run:

- A partition key that never changes during a request's life and spreads writes, often borough plus month, carried in the request number
- Status checks as point reads (id + partition key) instead of queries
- Closing a request as an in-place patch, so the item never moves
- One shared client with retry settings, and parameterized, paged queries

If the agent proposes something the emulator doesn't support, such as a hierarchical partition key, that's often a good production idea. Ask it for the emulator-safe version.

## Take it with you

1. **Write your access patterns into the prompt.**
2. **Pick a partition key that never changes.**
3. **Tell the agent what's actually running.**

Rules from the kit. Requirements from you. Reality from your environment.

[Previous: Step 3](step-3.md) | [Table of contents](../README.md#table-of-contents) | [Next: Clean up](reference.md#clean-up)
