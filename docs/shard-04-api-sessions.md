# Shard 4: Backend - REST API & Session Management

## Endpoint Catalog

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/projects` | Lists folders in `~/.claude/projects/` |
| GET | `/api/sessions/:project` | Lists `.jsonl` files for a specific project |
| GET | `/api/session/:project/:uuid` | Returns the full JSON history of a session |
| DELETE | `/api/session/:project/:uuid` | Deletes a session history file |
| POST | `/api/config/set-key` | Sets Anthropic/GitHub API keys securely in `.env` |

## History Syncing
The UI performs a "Deep Sync" on startup:
1. Fetch project list.
2. Index session metadata (Title, last modified).
3. Cache titles locally in `localStorage` for instant sidebar loading.

## Directory Mapping
The API maps the CLI's internal naming convention (e.g., `-home-user-project`) back to readable paths (`/home/user/project`) for the UI.
