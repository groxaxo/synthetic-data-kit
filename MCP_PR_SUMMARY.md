## Pull Request Summary

This PR adds an MCP (Model Context Protocol) server implementation for the Synthetic Data Kit, allowing MCP-compatible clients to interact with the tool through a standardized protocol.

### Changes Made

1. **Added MCP Server Implementation** (`synthetic_data_kit/mcp_server.py`):
   - Implements the MCP server using the `mcp` Python package
   - Exposes all 5 main Synthetic Data Kit commands as MCP tools:
     - `sdk_ingest` - Document parsing
     - `sdk_create` - Content generation
     - `sdk_curate` - Content filtering
     - `sdk_save_as` - Format conversion
     - `sdk_system_check` - System verification
   - Provides prompt templates for common workflows

2. **Updated Package Configuration** (`pyproject.toml`):
   - Added `synthetic-data-kit-mcp` entry point for easy access to the MCP server

3. **Added Documentation** (`MCP_README.md`):
   - Comprehensive documentation for the MCP server
   - Usage instructions for MCP clients
   - Examples and troubleshooting guidance

4. **Added Test Scripts**:
   - `test_mcp_server.py` - Basic functionality testing
   - `example_mcp_usage.py` - Complete workflow example

### Benefits

This implementation allows users to:
- Use the Synthetic Data Kit with MCP-compatible AI assistants like Claude Desktop
- Access all Synthetic Data Kit functionality through standardized protocol
- Integrate the tool into AI-assisted workflows more easily
- Maintain full compatibility with existing CLI functionality

### Usage

After installation, users can start the MCP server with:
```bash
synthetic-data-kit-mcp
```

Then connect to it from any MCP-compatible client.

### Testing

The implementation has been tested to ensure:
- Server starts correctly and responds to MCP requests
- All tools are properly registered and accessible
- Commands are executed as subprocess calls to the CLI
- Error handling works correctly

This enhancement makes the Synthetic Data Kit more accessible to users who prefer working with AI assistants that support the MCP protocol.