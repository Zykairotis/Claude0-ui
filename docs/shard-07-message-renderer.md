# Shard 7: Frontend - Structured Message Renderer

## Unified Rendering Pipeline
Claude output is a stream of tokens. The renderer must handle:
1. **Markdown**: Tables, Bold, Lists using `react-markdown`.
2. **Code Blocks**: Using `Prism` or `Highlight.js` with "Copy" and "Open in Editor" buttons.
3. **Tool Invocations**: JSON blocks rendered as specialized UI cards (see Shard 8).

## Progressive Rendering
- **Streaming State**: While Claude is generating, the UI renders partial Markdown blocks to reduce latency.
- **Auto-scroll**: The view follows the latest message unless the user has manually scrolled up.

## Error Boundary
Messages containing invalid JSON or broken Markdown are wrapped in an `ErrorFallback` component to prevent the entire chat from crashing.
