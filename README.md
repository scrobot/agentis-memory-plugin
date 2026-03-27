# Agentis Memory Plugin for Claude Code

Gives Claude Code semantic working memory — save facts and search by meaning.

## Prerequisites

- [Agentis Memory](https://github.com/scrobot/agentis-memory) server running (default: `localhost:6399`)
- `redis-cli` recommended (falls back to bash `/dev/tcp` if not available)

## Installation

```bash
claude plugins add scrobot/agentis-memory-plugin
```

## Start the Server

```bash
# Option 1: Clone and run with Docker Compose
git clone https://github.com/scrobot/agentis-memory.git
cd agentis-memory
docker compose up -d

# Option 2: Pull from Docker Hub (when published)
docker run -d -p 6399:6399 agentismemory/agentis-memory:latest
```

## Configuration

Create `.claude/agentis-memory.local.md` in your project root:

```yaml
---
host: localhost
port: 6399
namespace: auto
---
```

**Namespace options:**
- `auto` (default) — uses project directory name as prefix (e.g., `myproject:fact:...`)
- `shared` — no prefix, global namespace for all agents
- Any string — custom prefix (e.g., `team-alpha:fact:...`)

## Slash Commands

| Command | Description | Example |
|---|---|---|
| `/mem-save` | Save a fact to memory | `/mem-save project uses Java 25 with GraalVM` |
| `/mem-query` | Search memory by meaning | `/mem-query what language does this project use` |
| `/mem-status` | Server status or key status | `/mem-status` or `/mem-status project:fact:stack` |
| `/mem-forget` | Delete from memory | `/mem-forget project:fact:old-info` |

## Automatic Behavior

With the plugin installed, Claude will automatically:
- **Save** new facts, user preferences, bug fixes, and architecture decisions
- **Search** memory before starting tasks, answering questions about past work, or encountering errors
- All silently — no announcements unless you ask

## How It Works

The plugin communicates with Agentis Memory via Redis-compatible RESP protocol:

- `MEMSAVE key "text"` — stores text, chunks it, generates 384-dim embeddings, indexes in HNSW
- `MEMQUERY namespace "query" K` — embeds query, finds top-K semantically similar results
- Standard Redis commands (`SET`, `GET`, `HSET`, etc.) also work

Any Redis client can connect to the same server — it's not Claude-specific.

## License

Apache-2.0
