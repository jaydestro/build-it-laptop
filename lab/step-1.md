# Step 1: Start the emulator and create your project

**Time:** about 5 minutes. Complete the [prerequisites](prerequisites.md) first.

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

## Start the emulator

```bash
docker run -d -p 8081:8081 -p 1234:1234 mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext-latest
```

- The database endpoint is `http://localhost:8081`.
- Data Explorer is at [http://localhost:1234](http://localhost:1234). It can take a few seconds to come up, and it's empty for now.

## Create your project

Create your project folder and add the Azure Cosmos DB SDK for JavaScript:

```bash
mkdir city-311
cd city-311
npm init -y
npm install @azure/cosmos
```

[Previous: Prerequisites](prerequisites.md) | [Table of contents](../README.md#table-of-contents) | [Next: Step 2](step-2.md)
