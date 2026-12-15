# Prompt A: Build the first version

Use this in [step 2](../README.md#step-2-build-it-with-one-prompt-about-7-minutes), after starting the emulator and creating the `city-311` project folder. Paste the following into your coding agent.

```text
Build a Node.js API for 311 service requests on Azure Cosmos DB.
Use the @azure/cosmos SDK and the local emulator at http://localhost:8081 with the well-known emulator key.
Create requestService.js that exports createRequest, getRequest, listOpenByBorough and closeRequest.
Create demo.js that files three requests (two in Brooklyn, one of them a heat complaint), closes the heat complaint, then prints the open Brooklyn requests.
Run demo.js.
```

Return to [step 2 to check the results](../README.md#step-2-build-it-with-one-prompt-about-7-minutes) before continuing.

[Table of contents](../README.md#table-of-contents) | [Next prompt: B](prompt-b.md)
