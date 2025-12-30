# Claude Code GUI v2 Server

A local Bun server that extends the Claude Code Web GUI with continue conversation functionality.
Features

    Continue Conversations: Add messages to existing Claude Code sessions
    Session Management: Create and manage Claude Code sessions
    API Integration: RESTful API for web GUI integration
    Claude Code Compatible: Works with existing .claude directory structure
    Development Ready: Mock responses for development, ready for Claude API integration

Prerequisites

    Bun runtime installed
    Claude Code CLI installed and configured
    Existing .claude directory with projects

Installation

    Navigate to the server directory:

cd server

    Install dependencies:

bun install

Usage
Development Mode

bun run dev

Production Mode

bun run start

The server will start on http://localhost:3000 by default.
Configuration
Environment Variables

    PORT: Server port (default: 3000)
    CLAUDE_DIR: Path to Claude directory (default: ~/.claude)

Example

PORT=8080 CLAUDE_DIR=/custom/path/.claude bun run start

API Endpoints
Health & Configuration

    GET /api/health - Health check
    GET /api/config - Server configuration
    GET /api/claude-code/status - Claude Code CLI status

Projects & Sessions

    GET /api/projects - List all projects
    GET /api/sessions/:project/:session - Get session details
    POST /api/sessions/:project/:session/continue - Continue conversation
    POST /api/sessions/:project - Create new session

Example: Continue Conversation

curl -X POST http://localhost:3000/api/sessions/my-project/session-123/continue \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, can you help me with this code?"}'

Integration with Web GUI

The server serves the web GUI files and provides API endpoints for enhanced functionality. When running the server:

    Access the web GUI at http://localhost:3000
    The GUI will detect server availability and enable continue conversation features
    FAB button functionality will connect to the server API

Development Notes
Current Status

    ✅ Basic server structure
    ✅ Project and session listing
    ✅ Mock continue conversation endpoint
    ⏳ Claude API integration (placeholder)
    ⏳ Web GUI server integration
    ⏳ Real-time session updates

Next Steps

    Integrate with Claude API for real conversation continuation
    Add authentication and security measures
    Implement real-time updates via WebSockets
    Add session export/import functionality
    Enhanced error handling and logging

File Structure

server/
├── package.json          # Dependencies and scripts
├── server.js             # Main server application
├── README.md             # This file
└── (future additions)
    ├── api/              # API route handlers
    ├── middleware/       # Custom middleware
    ├── utils/            # Utility functions
    └── tests/            # Test files

Security Considerations

    Server runs locally only (localhost)
    No external API keys stored in code
    CORS configured for local development
    File system access limited to Claude directory

Troubleshooting
Common Issues

    Claude directory not found
        Ensure Claude Code CLI is installed
        Verify CLAUDE_DIR environment variable
        Check directory permissions

    Port already in use
        Change port with PORT=3001 bun run start
        Check for other running services

    Dependencies not found
        Run bun install in server directory
        Ensure Bun is properly installed

Logging

Server logs include:

    Startup information
    API request handling
    Error details
    Claude Code integration status

License
MIT License - see parent directory LICENSE file