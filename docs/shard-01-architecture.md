# Shard 1: System Architecture & Data Flow

## Overview
The system follows a "Hub-and-Spoke" architecture where a local server acts as the central hub between the **Claude Code CLI** and the **Web UI**.

## Components
1. **The CLI Spoke**: Claude Code running in a background process.
2. **The Hook Layer**: Python scripts in `.claude/hooks/` that intercept events.
3. **The Hub (Backend)**: A Bun/Hono server managing process lifecycle and state.
4. **The UI Spoke (Frontend)**: A React application for visualization and control.

## Data Flow Diagram
```mermaid
graph TD
    User([User]) -- Typing --> UI[Web UI]
    UI -- "/command" via WS --> Hub[Backend Hub]
    Hub -- stdin --> CLI[Claude CLI]
    CLI -- Execution --> Hooks[Hooks Layer]
    Hooks -- JSON Event --> Hub
    Hub -- "State Update" via WS --> UI
    UI -- Rendering --> User
```

## Communication Protocols
- **WebSockets (WS)**: Used for real-time bidirectional communication (Terminal output, thinking states).
- **REST API**: Used for stateless operations (Listing projects, fetching old session logs).
- **JSONL**: The storage format for session history used to sync state on reload.
