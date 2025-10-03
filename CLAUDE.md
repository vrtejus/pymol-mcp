# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PyMOL-MCP is a Model Context Protocol (MCP) server that bridges PyMOL and Claude AI through socket-based communication. The system consists of:

1. **MCP Server** (`pymol_mcp_server.py`) - FastMCP server that translates natural language/commands to PyMOL Python code
2. **PyMOL Plugin** (`pymol-mcp-socket-plugin/__init__.py`) - Socket server running inside PyMOL that executes received commands

## Architecture

### Communication Flow
```
Claude Desktop <--> MCP Server (port varies) <--> Socket (port 9876) <--> PyMOL Plugin
```

- MCP server listens via stdio (configured in Claude Desktop config)
- MCP server connects to PyMOL plugin via TCP socket on port 9876
- Commands flow: Claude -> MCP -> Socket -> PyMOL execution -> Response back

### Key Components

**pymol_mcp_server.py:**
- `PYMOL_COMMANDS` dict (lines 16-792): Comprehensive command definitions with regex patterns, parameters, and validation
- `ERROR_PATTERNS` dict (lines 795-835): Error pattern matching for intelligent error reporting
- `PyMOLConnection` class (lines 847-914): Socket client that communicates with PyMOL plugin
- `parse_pymol_input()` (lines 941-975): Parses user input against command patterns
- `build_pymol_code()` (lines 977-1033): Translates parsed commands to PyMOL Python code
- `parse_and_execute()` tool (lines 1075-1107): Main MCP tool that handles end-to-end command execution

**pymol-mcp-socket-plugin/__init__.py:**
- `SocketServer` class (lines 34-156): TCP server that accepts connections and executes PyMOL commands
- `execute_pymol_command()` (lines 191-228): Executes Python code in PyMOL with output capture
- GUI dialog for controlling socket server (start/stop listening)

## Development Commands

### Setup and Installation
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On macOS/Linux
venv\Scripts\activate     # On Windows

# Install dependencies
pip install mcp
```

### Running the MCP Server
```bash
# Start the server (typically run via Claude Desktop config)
python pymol_mcp_server.py
```

### Testing Socket Connection
```bash
# Test if PyMOL plugin is listening
nc -zv localhost 9876
```

## Claude Desktop Configuration

Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "pymol": {
      "command": "/path/to/venv/bin/python",
      "args": ["/path/to/pymol_mcp_server.py"]
    }
  }
}
```

## Adding New PyMOL Commands

1. Add command definition to `PYMOL_COMMANDS` dict in `pymol_mcp_server.py`
2. Define regex pattern for parameter extraction
3. Update `build_pymol_code()` function to handle the new command translation
4. Commands with special syntax (like `util.*`) require custom handling

## Important Implementation Details

- Socket connection is maintained globally via `_global_connection` variable
- Connection auto-reconnects if it fails (see `get_pymol_connection()`)
- PyMOL plugin uses daemon threads to avoid blocking PyMOL UI
- Command execution in PyMOL captures stdout using `redirect_stdout`
- JSON is used for all socket communication
- Socket timeout is 10 seconds for commands, 1 second for connection checks
- FastMCP initialization uses `instructions` parameter (not `description`) for MCP 1.16.0+

## Common Issues

- **Connection refused**: PyMOL plugin not running or not listening on port 9876
- **Timeout errors**: Command takes too long to execute, or connection dropped
- **Command parsing fails**: Input doesn't match any regex pattern in `PYMOL_COMMANDS`
- **Port conflicts**: Port 9876 already in use by another application
