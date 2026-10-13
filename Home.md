Welcome to the data_explorer_agents wiki!

## Highest-level flow

```mermaid
flowchart LR
    SB[Search bar] <--> BE[Backend]
    BE <--> AG

    subgraph AIS[AI server]
        AG["<b>AI agent</b><br/>Input: question<br/>Output: result"]
    end

    AG <--> DB[(Database)]
```

**Example questions:**
1. What is the average intrinsic variability of sources in the catalog?
2. What is the average brightness?
3. Can you tell me how many flaring events happen in each source?

## How does the AI agent work?

```mermaid
flowchart LR
    Q([Question]) --> L1["<b>Call an LLM</b><br/>Question → DB query<br/>Implementation: Agent node"]

    subgraph RUN["AI agent runs the query to get data"]
        direction LR
        L2["<b>Call an LLM</b><br/>AI agent runs the query<br/>Input: query<br/>Output: data"]
        MCP["AI agent calls<br/>the MCP server"]
        TOOL["<b>Run the query in the DB</b><br/>Implementation: Tool call"]
        L2 <--> MCP <--> TOOL
    end

    L1 --> L2
    RUN --> L3["<b>Call an LLM</b><br/>AI agent analyzes the data<br/>Input: data<br/>Output: human-readable result"]
    L3 --> R([Result])
```