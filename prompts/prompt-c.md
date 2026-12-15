# Prompt C: Review against access patterns

Use this in [step 4](../README.md#step-4-review-and-rebuild-about-8-minutes), after checking that your agent has loaded the kit and environment instructions. Paste the following into your coding agent.

```text
Access patterns for this app:
1. Residents create requests; volume spikes during storms
2. Residents check status by request number (the most frequent read)
3. Staff list open requests by borough for the last 7 days
4. Staff close requests
Review requestService.js against these patterns: the partition key, the data model and the SDK usage.
Tell me what will break in production before changing anything.
```

Read the review before continuing to [Prompt D](prompt-d.md) in the same agent session.

[Previous prompt: B](prompt-b.md) | [Table of contents](../README.md#table-of-contents) | [Next prompt: D](prompt-d.md)
