# Agentis Memory Plugin for Claude Code

Gives Claude Code semantic working memory — save facts and search by meaning.

## Quick Start

### 1. Start the server

```bash
git clone https://github.com/scrobot/agentis-memory.git
cd agentis-memory
docker compose up -d
```

Verify it's running:
```bash
redis-cli -p 6399 PING
# → PONG
```

### 2. Install the plugin

Open Claude Code, press `/`, then go to **Plugins** → **Add Marketplace** and enter:

```
scrobot/agentis-memory-plugin
```

Then enable `agentis-memory` in the plugin list.

Alternatively, if you have the repo cloned locally:
```bash
claude --plugin /path/to/agentis-memory-plugin
```

### 3. Use it

That's it. Claude will now automatically save and search memory. You can also use slash commands:

```
/mem-save project uses Java 25 with GraalVM
/mem-query what language does this project use
/mem-status
```

## Prerequisites

- Docker (for running Agentis Memory server)
- `redis-cli` recommended but not required (plugin falls back to bash `/dev/tcp`)

## Configuration (optional)

Create `.claude/agentis-memory.local.md` in your project root to customize:

```yaml
---
host: localhost
port: 6399
namespace: auto
---
```

| Setting | Default | Description |
|---|---|---|
| `host` | `localhost` | Server host |
| `port` | `6399` | Server port |
| `namespace` | `auto` | Key prefix strategy (see below) |

**Namespace options:**
- `auto` — uses your project directory name as prefix (e.g., `myproject:fact:...`). Each project gets its own memory.
- `shared` — no prefix. All agents and projects share one memory space.
- Any string — custom prefix (e.g., `team-alpha`). Use this to share memory across specific projects.

## Slash Commands

| Command | What it does | Example |
|---|---|---|
| `/mem-save` | Save a fact, preference, or observation | `/mem-save Alex prefers Avaje Inject over Guice` |
| `/mem-query` | Search memory by meaning | `/mem-query dependency injection preferences` |
| `/mem-query ALL ...` | Search across all namespaces | `/mem-query ALL deployment process` |
| `/mem-status` | Show server status and key count | `/mem-status` |
| `/mem-status <key>` | Check indexing status of a key | `/mem-status project:fact:stack` |
| `/mem-forget` | Delete a key from memory | `/mem-forget project:fact:outdated-info` |

## What Claude Does Automatically

With the plugin installed, Claude will silently:

**Save** when it encounters:
- New facts about you, your project, or your domain
- Your corrections and preferences ("don't do X, do Y instead")
- Bug resolutions (root cause + fix)
- Architecture decisions and their reasoning

**Search** before:
- Starting a new task (checks for prior context)
- Answering questions about past work
- Making decisions (checks for saved preferences)
- Encountering errors (checks if this was fixed before)

You don't need to do anything — it just works. But you can always `/mem-save` or `/mem-query` explicitly.

## How It Works

The plugin talks to Agentis Memory via Redis-compatible protocol (RESP). Under the hood:

1. `MEMSAVE key "text"` — stores text, splits into chunks, generates 384-dim vector embeddings (all-MiniLM-L6-v2), indexes in HNSW graph
2. `MEMQUERY namespace "query" K` — embeds your query, finds top-K semantically similar results by cosine similarity
3. Standard Redis commands (`SET`, `GET`, `HSET`, `LPUSH`, etc.) also work

Any Redis client or tool (redis-cli, Redis Insight, Jedis, redis-py) can connect to the same server. The memory is not Claude-specific — your other agents (Vercel AI SDK, LangChain, custom) can use it too.

## Troubleshooting

**"Agentis Memory: not available"** at session start
- Is the server running? `docker compose up -d` in the agentis-memory directory
- Check the port: `docker ps | grep agentis`
- Check connectivity: `redis-cli -p 6399 PING`

**Slow first MEMSAVE**
- First call loads the ONNX model (~80MB). Subsequent calls are fast (5-10ms per chunk).

**Plugin not showing in Claude Code**
- Make sure you added the marketplace (`scrobot/agentis-memory-plugin`) and enabled the plugin
- Restart Claude Code after enabling

## License

Apache-2.0
