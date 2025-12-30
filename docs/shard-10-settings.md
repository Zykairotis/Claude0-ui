# Shard 10: UI - Settings & Configuration

## Preference Engine
Persistent settings are stored in the Hub's `config.json` and mirrored in the UI's `localStorage`.

## Configuration Options
1. **Model Overrides**: Default model for new sessions.
2. **Thinking Budget**: Set the "Think" level (Haiku, Sonnet, etc.).
3. **Appearance**:
   - `Theme`: Light, Dark, Solarized, Terminal.
   - `Font Size`: Slider for terminal-style readability.
4. **Localization (i18n)**:
   - Full support for English and Chinese (replicating old code parity).

## API Key Management
- A dedicated security panel to input and verify Anthropic and GitHub Gist tokens.
- Masked inputs with "Test Connection" functionality.
