# AGENTS.md

## Project summary
- AppleScript MCP server with dual Node.js (`server.js`) and Python (`src/applescript_mcp/server.py`) implementations.
- Tool name: `applescript_execute` with parameters `code_snippet` and optional `timeout`.
- Local execution requires macOS; remote execution uses SSH.

## Key files
- `server.js`: Node.js MCP server entry point and CLI.
- `src/applescript_mcp/server.py`: Python MCP server entry point.
- `package.json`, `pyproject.toml`: versioned packages.

## Development guidelines
- Keep Node.js and Python behavior in sync for any feature changes.
- Keep versions aligned between `package.json` and `pyproject.toml` when publishing.
- Prefer returning error strings over throwing exceptions to avoid protocol breaks.
- Clean up temporary files and log to stderr (see `LOG_LEVEL`).

## Run locally
- Node: `npm start`
- Python: `uv run src/applescript_mcp/server.py`

## Testing
- No automated tests in this repo.
- Manual testing requires macOS or a reachable macOS host via SSH.
