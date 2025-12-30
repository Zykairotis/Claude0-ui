# Shard 3: Backend - Event Bus & WebSocket Protocol

## Unified Event Schema
All messages between the Hub and UI must follow this JSON structure:

```json
{
  "event": "message_update | status_change | tool_start | tool_end | error",
  "payload": {
    "content": "...",
    "metadata": {
      "timestamp": "ISO-8601",
      "model": "claude-3-5-sonnet",
      "status": "thinking | executing | idle"
    }
  }
}
```

## Hook Integration
Python hooks in `.claude/hooks/` act as event publishers.
- `pre_tool_use.py`: Publishes `tool_start`.
- `post_tool_use.py`: Publishes `tool_end` with results.
- `status_line_main.py`: Periodically updates the UI progress bar.

## WebSocket Heartbeat
The Hub sends a ping every 30s. If the UI disconnects, the Hub buffers the last 50 lines of terminal output to "catch up" the UI upon reconnection.
