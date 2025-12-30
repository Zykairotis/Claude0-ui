# Shard 2: Backend - Process Management

## The Persistent Process
Unlike a standard one-off command, the backend must keep a persistent `spawn` of the `claude` CLI to maintain conversation context.

## Implementation (Bun/Node.js)
The server uses `child_process.spawn` to start Claude Code.

### Process Lifecycle
1. **Spawn**: `const proc = spawn('claude', { stdio: ['pipe', 'pipe', 'pipe'] })`
2. **Input Hub**: When the UI sends a message, it is written to `proc.stdin`.
3. **Output Capture**: `proc.stdout` is parsed for ANSI codes and streamed to the UI.
4. **Auto-Resume**: If the process crashes, the hub must detect the `exit` code and automatically restart with `claude resume`.

## Handling Terminal UI (TUI)
Claude Code uses `Ink` for complex UI. 
- **Strip ANSI**: For the chat view, we strip formatting.
- **Raw Buffer**: For an optional "Terminal View" in the UI, we keep the raw ANSI stream to feed into `xterm.js`.

## Concurrency
The hub supports one active CLI process per user session to prevent context mixing. Multiple projects are handled by switching the `cwd` (current working directory) of the spawned process.
