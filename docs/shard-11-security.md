# Shard 11: Security, Permissions & Confirmations

## Human-in-the-Loop (HITL)
Claude Code requires confirmation for risky tools. The Web UI must replicate this securely.

## Implementation
1. **The Intercept**: When the Hub detects an `awaiting_confirmation` event from the CLI, it halts the WS stream.
2. **The Modal**: The UI pops up a global overlay showing:
   - "Claude wants to run: `rm -rf node_modules`"
   - `[Approve]` | `[Reject]` buttons.
3. **The Result**: The choice is sent back to `proc.stdin` as `y\n` or `n\n`.

## File System Safety
- The UI never exposes the full host filesystem path unless it is within the project root.
- All paths are relative to the "Target Directory" to prevent accidental data leaks in screenshots/shares.
