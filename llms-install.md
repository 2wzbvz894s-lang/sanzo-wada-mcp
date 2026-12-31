# Installing the Sanzo Wada MCP server

This is a remote server. Do not clone or build anything, and do not ask the user for an API key.

Add this entry to the MCP settings of the client.

Cline (`cline_mcp_settings.json`):

```json
{ "mcpServers": { "sanzo-wada": { "type": "streamableHttp", "url": "https://sanzowada.art/mcp" } } }
```

Cursor (`mcp.json`):

```json
{ "mcpServers": { "sanzo-wada": { "url": "https://sanzowada.art/mcp" } } }
```

To check the connection, call `get_combination` with `{"number": 303}`. The answer should contain four colors, starting with Naples Yellow `#FBE6A0`.
