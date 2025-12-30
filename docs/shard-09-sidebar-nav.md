# Shard 9: UI - Sidebar & Project Management

## The Project Navigator
The Sidebar organizes Claude's history by its root directory.

## Features
1. **Grouping**:
   - `Pinned`: Frequent projects.
   - `Recent`: Active in the last 24h.
   - `Archived`: Sessions older than 30 days.
2. **Global Search**:
   - A search bar at the top of the sidebar that searches session summaries across *all* projects.
3. **Project Stats**:
   - Shows "Tokens Used" and "Cost" summary per project if available from CLI logs.

## Session Actions
- **Right-click Menu**: Delete, Rename (alias), or Export to Markdown/JSON.
- **Badge Indicators**: Show which model was used for that session.
