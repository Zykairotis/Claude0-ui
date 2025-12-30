# Shard 6: Frontend - Slash Command Interceptor

## The "/" Listener
The `CommandInput` component uses a regular expression to monitor the first character of the input field.

```javascript
const COMMAND_REGEX = /^\/([a-z]*)$/i;
```

## Features
1. **Intelligent Suggestions**:
   - As the user types `/`, a list of commands (e.g., `/clear`, `/ls`, `/settings`, `/model`, `/search`) appears.
   - Using `fuzzy-search` to rank commands by usage frequency.
2. **Local Interception**:
   - Commands like `/clear` are intercepted by the UI. Instead of sending to the CLI, the UI clears its own state and triggers a local "Are you sure?" modal.
3. **Parameter Helpers**:
   - Typing `/model ` will trigger a sub-list of available models (Sonnet, Opus, Haiku).

## Keyboard Navigation
- **Arrow Keys**: Navigate the suggestion list.
- **Tab/Enter**: Auto-complete the command.
- **Escape**: Close the suggestion list.
