# Shard 12: Deployment, Installation & CLI Wrapper

## Unified Start Command
To simplify usage, the project includes a `claude-ui` binary.

```bash
# Example startup
npm install -g @zyk/claude-code-ui
claude-ui start
```

## The Startup Script
1. **Dependency Check**: Verifies `claude` CLI and `bun` are installed.
2. **Backend Spin-up**: Starts the Hono Hub on a random free port (default `3000`).
3. **Frontend Launch**: Opens the system's default browser targeting `http://localhost:3000`.
4. **Daemonization**: Uses `pm2` or a similar light process manager to keep the Hub running in the background.

## Build Artifacts
- **Frontend**: A `dist/` folder of static HTML/JS/CSS served by the Hub.
- **Backend**: A bundled `.mjs` file containing the server logic.
- **Hooks**: Auto-injection of Python scripts into `~/.claude/hooks` on first run.
