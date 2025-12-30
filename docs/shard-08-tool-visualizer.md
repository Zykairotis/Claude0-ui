# Shard 8: Frontend - Tool Call Visualizer

## Specialized Components
Every tool call from Claude Code is rendered as a distinct UI card:

- **File Edit (Patch)**: Shows a `diff` view (Green/Red) of the proposed changes.
- **LS (List Files)**: Renders a clickable directory tree.
- **Bash Command**: Shows the command input and a scrollable output console.
- **Web Search**: Renders a list of search result cards with source links.

## Interaction Patterns
- **Collapsible Long Output**: Outputs longer than 10 lines are collapsed by default.
- **Copy Parameters**: A button to copy the raw JSON input of any tool call.
- **Status Indicators**:
  - `Running`: Animated pulse.
  - `Success`: Green checkmark.
  - `Failed`: Red alert icon with error trace.
