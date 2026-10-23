<html><head></head><body>
<h1>What happens when a user calls the API</h1>
<p>This page follows one question from the search bar to the database and back. It names the file, the function, and the request that runs at every hop. Use it when you need to find where something happens in the code, or when a request fails and you need to know which hop broke.</p>
<p>For the big picture, read <a href="https://claude.ai/chat/HOW_THE_APP_WORKS.md">How the app works</a> first. Ports and startup commands are in <a href="https://claude.ai/chat/HOW_THE_APP_SERVERS_WORK.md">How the app servers work</a>, and the checks are in <a href="https://claude.ai/chat/HOW_TO_VERIFY_SERVERS.md">How to verify the servers</a>.</p>
<p>Last checked against the code: <code>&lt;2026-10-18&gt;</code>, commit <code>&lt;COMMIT TBD (IN CODE REVIEW)gt;</code>.</p>
<h2>The short version</h2>
<p>One question makes six hops. The search bar calls <code>POST /search</code> on the backend. The backend calls <code>POST /ask</code> on the AI server. The AI server runs <code>explorer_graph</code>, and the <code>run_query</code> step calls the <code>query</code> tool on the database MCP server at <code>/mcp</code>. The rows come back to the AI server, which writes one result sentence. That sentence goes back through the backend to the search bar.</p>
<p>The <code>path</code> list on the final response shows every hop. A complete path is <code>ui</code>, <code>backend</code>, <code>ai</code>, <code>database</code>, <code>ai</code>, <code>backend</code>, <code>ui</code>. If the path stops early, the last name in the list tells you the last app that worked.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor You
    participant Search as Search bar :8000
    participant Backend as Backend :8001
    participant AI as AI server :8002
    participant DB as Database :8003

    You-&gt;&gt;Search: 1. Submit a question
    Search-&gt;&gt;Backend: 2. POST /search, path adds ui
    Backend-&gt;&gt;AI: 3. POST /ask, path adds backend
    AI-&gt;&gt;AI: 4. explorer_graph runs
    AI-&gt;&gt;DB: 5. MCP query tool, path adds ai
    DB--&gt;&gt;AI: 6. Matching rows, path adds database
    AI--&gt;&gt;Backend: 7. Result sentence, path adds ai
    Backend--&gt;&gt;Search: 8. Same result, path adds backend
    Search--&gt;&gt;You: 9. Same result, path adds ui
</code></pre>
<h2>Where the code lives</h2>

Step | App | Port | File | Function or handler
-- | -- | -- | -- | --
1 | Search bar | 8000 | <src/data_explorer_agents/ui/__init__.py> | <onSubmit handler>
2 | Search bar | 8000 | <src/data_explorer_agents/ui/app.py/> | <function that calls POST /search>
3 | Backend | 8001 | <src/data_explorer_agents/backend/__init__.py> | <POST /search handler>
4 | AI server | 8002 | <src/data_explorer_agents/ai/app.py> | <POST /ask handler>
4 | AI server | 8002 | <src/data_explorer_agents/ai/prompts.py> | explorer_graph
5 | AI server | 8002 | <src/data_explorer_agents/ai/agents.py> | run_query
6 | Database | 8003 | <src/data_explorer_agents/db/app.py> | query tool
7–9 | All |   | Same files as above | Return values of the same handlers


<p>Error responses: TODO, list what each app returns on failure, for example the status code and body.</p>
<h2>Trace a request yourself</h2>
<p>Send a question straight to the backend and read the path:</p>
<pre><code class="language-bash">curl -s -X POST http://localhost:8001/search \
  -H "Content-Type: application/json" \
  -d '{"question": "&lt;example question&gt;"}'
</code></pre>
<p>To skip the backend and test the AI server alone:</p>
<pre><code class="language-bash">curl -s -X POST http://localhost:8002/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "&lt;example question&gt;", "path": ["ui", "backend"]}'
</code></pre>
<p>Logs: TODO, where each app writes its logs and what line to look for at each step.</p>
<h2>Related docs</h2>
<ul>
<li><a href="https://claude.ai/chat/HOW_THE_APP_WORKS.md">How the app works</a></li>
<li><a href="https://claude.ai/chat/HOW_THE_APP_SERVERS_WORK.md">How the app servers work</a></li>
<li><a href="https://claude.ai/chat/HOW_TO_VERIFY_SERVERS.md">How to verify the servers</a></li>
</ul></body></html><!--
HOW TO USE THIS TEMPLATE
- Replace every <ANGLE_BRACKET> placeholder with the real value from your code.
- Search for "TODO" to find every spot that still needs filling in.
- Keep the step numbers. Each step is one hop, and the numbers match the diagram.
- When the code changes, update the step that changed and the "Last checked" line.
- Delete this comment block when you are done.
-->

# What happens when a user calls the API

This page follows one question from the search bar to the database and back. It names the file, the function, and the request that runs at every hop. Use it when you need to find where something happens in the code, or when a request fails and you need to know which hop broke.

For the big picture, read [[How the app works](https://claude.ai/chat/HOW_THE_APP_WORKS.md)](HOW_THE_APP_WORKS.md) first. Ports and startup commands are in [[How the app servers work](https://claude.ai/chat/HOW_THE_APP_SERVERS_WORK.md)](HOW_THE_APP_SERVERS_WORK.md), and the checks are in [[How to verify the servers](https://claude.ai/chat/HOW_TO_VERIFY_SERVERS.md)](HOW_TO_VERIFY_SERVERS.md).

Last checked against the code: `<YYYY-MM-DD>`, commit `<COMMIT_SHA>`.

## The short version

One question makes six hops. The search bar calls `POST /search` on the backend. The backend calls `POST /ask` on the AI server. The AI server runs `explorer_graph`, and the `run_query` step calls the `query` tool on the database MCP server at `/mcp`. The rows come back to the AI server, which writes one result sentence. That sentence goes back through the backend to the search bar.

The `path` list on the final response shows every hop. A complete path is `ui`, `backend`, `ai`, `database`, `ai`, `backend`, `ui`. If the path stops early, the last name in the list tells you the last app that worked.

```mermaid
sequenceDiagram
    actor You
    participant Search as Search bar :8000
    participant Backend as Backend :8001
    participant AI as AI server :8002
    participant DB as Database :8003

    You->>Search: 1. Submit a question
    Search->>Backend: 2. POST /search, path adds ui
    Backend->>AI: 3. POST /ask, path adds backend
    AI->>AI: 4. explorer_graph runs
    AI->>DB: 5. MCP query tool, path adds ai
    DB-->>AI: 6. Matching rows, path adds database
    AI-->>Backend: 7. Result sentence, path adds ai
    Backend-->>Search: 8. Same result, path adds backend
    Search-->>You: 9. Same result, path adds ui
```

## Where the code lives

| Step | App | Port | File | Function or handler |
|------|-----|------|------|---------------------|
| 1 | Search bar | 8000 | `<ui/path/to/file>` | `<onSubmit handler>` |
| 2 | Search bar | 8000 | `<ui/path/to/api_client>` | `<function that calls POST /search>` |
| 3 | Backend | 8001 | `<backend/path/to/routes>` | `<POST /search handler>` |
| 4 | AI server | 8002 | `<ai/path/to/routes>` | `<POST /ask handler>` |
| 4 | AI server | 8002 | `<ai/path/to/graph>` | `explorer_graph` |
| 5 | AI server | 8002 | `<ai/path/to/mcp_client>` | `run_query` |
| 6 | Database | 8003 | `<db/path/to/mcp_server>` | `query` tool |
| 7–9 | All | | Same files as above | Return values of the same handlers |

## Step by step

### Step 1. You submit a question

The search bar page on port 8000 reads the text from the input and starts the request.

- File: `<ui/path/to/file>`
- Function: `<onSubmit handler>`
- What it does: TODO, for example "trims the text and blocks empty questions."
- What it calls next: `<api client function>` in step 2.

### Step 2. The search bar calls the backend

The search bar adds `ui` to `path` and sends the question to the backend.

- File: `<ui/path/to/api_client>`
- Function: `<function name>`
- Request: `POST http://localhost:8001/search`

```json
{
  "question": "<example question>",
  "path": ["ui"]
}
```

- What it calls next: the backend `POST /search` handler in step 3.

### Step 3. The backend calls the AI server

The backend checks the request, adds `backend` to `path`, and forwards the question.

- File: `<backend/path/to/routes>`
- Function: `<handler name>`
- What it checks: TODO, for example "question is a non-empty string."
- Request: `POST http://localhost:8002/ask`

```json
{
  "question": "<example question>",
  "path": ["ui", "backend"]
}
```

- What it calls next: the AI server `POST /ask` handler in step 4.

### Step 4. The AI server runs `explorer_graph`

The `POST /ask` handler starts `explorer_graph` with the question and the path. The graph is a fixed sequence and does not call a language model.

- File: `<ai/path/to/graph>`
- Entry point: `<handler name>` calls `<explorer_graph.invoke or equivalent>`

| Node | File | What it does today | What it will do later | Calls another app? |
|------|------|--------------------|-----------------------|--------------------|
| `read_question` | `<file>` | Keeps the question from the request | Same | No |
| `question_to_query` | `<file>` | Checks that the table schemas and example queries exist, then passes the question on unchanged | A model writes a database query from the schemas and examples | No |
| `run_query` | `<file>` | Calls the database `query` tool and copies the rows and path into the graph state | Same | Yes, step 5 |
| `analyze_data` | `<file>` | Stub that writes one result sentence from the rows | A model writes the sentence | No |
| `get_result` | `<file>` | Returns the sentence | Same | No |

Graph state fields: TODO, list each field and the node that sets it, for example `question` (set by `read_question`), `rows` (set by `run_query`), `path` (set by `run_query`), `result` (set by `analyze_data`).

### Step 5. `run_query` calls the database tool

`run_query` adds `ai` to `path` and calls the `query` tool on the MCP server. It does not call `POST /query`.

- File: `<ai/path/to/mcp_client>`
- MCP server URL: `http://localhost:8003/mcp`
- Tool name: `query`
- Tool arguments:

```json
{
  "query": "<question or generated query>",
  "path": ["ui", "backend", "ai"]
}
```

### Step 6. The database returns rows

The `query` tool runs the query, adds `database` to `path`, and returns the matching rows. These are the same rows `POST /query` would return.

- File: `<db/path/to/mcp_server>`
- Tool function: `<function name>`
- Data source: TODO, for example the table names or file the rows come from.
- Response:

```json
{
  "rows": [<example row>],
  "path": ["ui", "backend", "ai", "database"]
}
```

### Step 7. The AI server returns the result

`analyze_data` writes the sentence, `get_result` returns it, and the `POST /ask` handler adds `ai` to `path` again.

```json
{
  "result": "<example result sentence>",
  "path": ["ui", "backend", "ai", "database", "ai"]
}
```

### Step 8. The backend returns the result

The backend adds `backend` and returns the same result to the search bar.

- File: `<backend/path/to/routes>`
- Changes to the response: TODO, "none" or describe them.

### Step 9. The search bar shows the result

The search bar adds `ui` and shows the sentence on the page.

- File: `<ui/path/to/file>`
- Final path: `ui`, `backend`, `ai`, `database`, `ai`, `backend`, `ui`.

## When something breaks

Read the `path` on the response, or in the logs, and find the last name in the list. The hop after that name is the one that failed.

| Last name in path | Hop that failed | Where to look | Common cause |
|-------------------|-----------------|---------------|--------------|
| none | Step 2 | `<ui/path/to/api_client>` | Backend on 8001 is not running |
| `ui` | Step 3 | `<backend/path/to/routes>` | AI server on 8002 is not running |
| `backend` | Step 4 or 5 | `<ai/path/to/graph>` | TODO |
| `ai` | Step 6 | `<db/path/to/mcp_server>` | Database on 8003 is not running, or `/mcp` is not mounted |
| `database` | Step 7 | `<ai/path/to/graph>` | TODO, for example `analyze_data` got no rows |
| `ai` (second time) | Step 8 | `<backend/path/to/routes>` | TODO |
| `backend` (second time) | Step 9 | `<ui/path/to/file>` | TODO |

Error responses: TODO, list what each app returns on failure, for example the status code and body.

## Trace a request yourself

Send a question straight to the backend and read the path:

```bash
curl -s -X POST http://localhost:8001/search \
  -H "Content-Type: application/json" \
  -d '{"question": "<example question>"}'
```

To skip the backend and test the AI server alone:

```bash
curl -s -X POST http://localhost:8002/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "<example question>", "path": ["ui", "backend"]}'
```

Logs: TODO, where each app writes its logs and what line to look for at each step.

## Related docs

- [[How the app works](https://claude.ai/chat/HOW_THE_APP_WORKS.md)](HOW_THE_APP_WORKS.md)
- [[How the app servers work](https://claude.ai/chat/HOW_THE_APP_SERVERS_WORK.md)](HOW_THE_APP_SERVERS_WORK.md)
- [[How to verify the servers](https://claude.ai/chat/HOW_TO_VERIFY_SERVERS.md)](HOW_TO_VERIFY_SERVERS.md)