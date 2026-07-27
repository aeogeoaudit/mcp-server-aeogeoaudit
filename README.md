## 🚀 Quickstart & Connection

AEOGEOAUDIT provides a hosted, high-availability remote MCP server. No local package installation is required.

* **Remote Server URL:** `https://aeogeoaudit.com/mcp`
* **Web Connection Portal:** [aeogeoaudit.com/connect](https://aeogeoaudit.com/connect)

---

### Claude Desktop & Custom Connectors Setup

Add the hosted server URL directly to your MCP client configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "aeogeoaudit": {
      "url": "[https://aeogeoaudit.com/mcp](https://aeogeoaudit.com/mcp)"
    }
  }
}
