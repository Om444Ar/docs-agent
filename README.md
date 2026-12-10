# Discord Docs LangGraph Agent

Omar Mohamed Sayed Ahmed Elshafei (ID: 221005236)

Local LangGraph RAG agent running on Ollama over [`discord-api-docs`](https://github.com/discord/discord-api-docs) (`developers/activities/**/*.mdx`, 14 files, and `developers/tutorials/*.mdx`, 4 files). Full code and outputs are in [Quiz2_Assignment.ipynb](Quiz2_Assignment.ipynb).

## 1. Chunking

I split each `.mdx` file on `## ` headings, and split sections over 1,500 chars again on `### ` (or `#### ` if `### ` isn't used, like `networking.mdx`), prepending `[Title]` or `[Title - Section]`. Fixed-size chunking cuts through code blocks and setup steps, so heading-based splitting keeps examples intact while keeping long pages focused. Result: 191 chunks (min 144, avg 908, max 3,618 chars).

## 2. Chunk Cleaning

Cleaning skips fenced code blocks and inline backticks so code and placeholders (`<application_id>`) stay intact:
- Strip YAML frontmatter (after saving `title`) so sidebar fields don't add noise.
- Drop MDX `import` lines and JSX comments since Mintlify snippet imports aren't doc text.
- Pull `title` from `Card`/`Step`/`Accordion`/`Tab`, then strip JSX/HTML tags and leftover indentation/blank lines.
- Strip relative `/developers/...` and `/images/...` URLs while keeping the link or alt text.

## 3. Models & 4. Vector DB

`nomic-embed-text` (`OllamaEmbeddings`, 768-dim normalized vectors) for embeddings, `qwen3:14b` (`ChatOllama`, `temperature=0`, `reasoning=False`, `num_ctx=8192`) for chat, and `Chroma` (`langchain_chroma`, `PersistentClient`) with cosine distance (`hnsw:space: cosine`) instead of default `l2` since text vectors are compared by angle rather than length.

## 5. Sample Questions & Vector DB Context

Top Chroma hits (cosine distance) for the 4 doc queries:

1. **CSP / external backend API:** `activities/development-guides/user-actions.mdx` (`0.285`, `Open External Link`), `activities/development-guides/networking.mdx` (`0.287`, `Security Considerations`), `activities/development-guides/networking.mdx` (`0.292`, `Using External Resources` - proxy sandbox, `blocked:csp`, URL Mappings, `patchUrlMappings`).
2. **Invalid Shard close code:** `tutorials/hosting-on-cloudflare-workers.mdx` (`0.421`), `activities/development-guides/networking.mdx` (`0.421`), `activities/development-guides/multiplayer-experience.mdx` (`0.422`) - high distance and off-topic (Gateway codes aren't in Activities or Tutorials).
3. **Linked Roles:** `tutorials/configuring-app-metadata-for-linked-roles.mdx` (`0.186` Overview, `0.247` `Trying it out`).
4. **Linked Roles `.env`:** `tutorials/configuring-app-metadata-for-linked-roles.mdx` (`0.300` `Configure your app` with the 5 `.env` vars, `0.307` Overview).

## 6. LangGraph Agent

`StateGraph(MessagesState)` in an `agent -> tools -> agent` loop with `ToolNode`, `tools_condition`, and `InMemorySaver` for per-thread memory. Tools: `search_discord_docs(query)` (top 5 Chroma chunks) and `get_time(timezone="local")`.

![Agent Graph](assets/agent_graph.png)

## 7. Agent Traces

- **Q1 (`thread="q1"`, docs only):** CSP blocking external backend API fetch.
  - `search_discord_docs(query="Content Security Policy blocked fetch from external backend API in embedded web app")`
  - Explained Discord's proxy sandbox CSP and the fix: add a URL Mapping (`PREFIX` `/api` -> `TARGET` `your-backend-api.com`) in the Developer Portal, fetch `/api`, and optionally use `patchUrlMappings` from `@discord/embedded-app-sdk`.
- **Q2 (`thread="q2"`, docs only):** Gateway Close Event code for Invalid Shard.
  - `search_discord_docs(query="What is the Gateway Close Event code for Invalid Shard, and can you reconnect?")`
  - Stated Invalid Shard / reconnection isn't covered in the indexed Activities or Tutorials docs.
- **Q3 (`thread="q3"`, time only):** *"What's today's date?"*
  - `get_time(timezone="local")` -> `Thursday 10 December 2026, 15:16:15 (local)` -> *"Today's date is Thursday, 10 December 2026."*
- **Q4 (`thread="q4"`, both tools, multi-turn):**
  - Turn 1: `search_discord_docs(query="What are Linked Roles in Discord?")` -> explained Linked Roles (3rd-party criteria, metadata, `role_connections.write`), cited `tutorials/configuring-app-metadata-for-linked-roles.mdx`.
  - Turn 2 (*".env variables needed for that tutorial, with today's date comment header"*): `get_time(timezone="local")` + `search_discord_docs(query=".env variables for Configuring App Metadata for Linked Roles tutorial")` ->
    ```env
    # 10 December 2026
    DISCORD_CLIENT_ID: <your OAuth2 client Id>
    DISCORD_CLIENT_SECRET: <your OAuth2 client secret>
    DISCORD_TOKEN: <your bot token>
    DISCORD_REDIRECT_URI: https://<your-project-name>.glitch.me/discord-oauth-callback
    COOKIE_SECRET: <random generated UUID>
    ```
- **Q5 (`thread="q5"`, no tool):** *"Hi, what can you help me with?"* -> no tools called; replied directly about Discord Activities and developer tutorials.

## Bonus: Discord Status Tool

Added `get_discord_status()` calling `https://discordstatus.com/api/v2/summary.json` for live status, degraded components, and active incidents.

![Bonus Agent Graph](assets/bonus_graph.png)

- **Trace (`thread="bonus-1"`):** asked about live Discord outages + today's date.
  - Called `get_discord_status()` and `get_time(timezone="local")` -> `All Systems Operational` (0 active incidents) and `Thursday, 10 December 2026, at 15:16:44 (local time)`.

## Setup

```bash
pip install -r requirements.txt
ollama serve
ollama pull qwen3:14b
ollama pull nomic-embed-text
```

Run [Quiz2_Assignment.ipynb](Quiz2_Assignment.ipynb) top to bottom.
