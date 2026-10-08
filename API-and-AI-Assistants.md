# API and AI Assistants

## REST API: closed by default

Your website pages do not need the API, so BizzCMS keeps it **closed**: every request to `/api` needs a signed-in user or an API key. Health checks (`/api/health`) always answer, for uptime monitoring.

Change it under **Settings › API**:

- **Closed (recommended)**: only signed-in users and API keys.
- **Open**: anyone can read published content. Drafts, media and admin routes still need a login.

![API access settings](https://raw.githubusercontent.com/BizzCMS/bizzcms/main/docs/images/admin-api-settings.png)

### API keys

Create keys under **Plugins › API Keys** and send them as the `x-api-key` header. Give each app its own key, and delete keys you no longer use.

## MCP: let AI assistants read your content

Every BizzCMS site has an **MCP server** (Model Context Protocol) at `/mcp`. AI assistants can list and read your pages and posts. It is **read-only**: they cannot change anything.

1. In the admin, open **MCP** and click **Mint API Key**.
2. Add the server to your assistant with the address `https://your-site.com/mcp` and the key.
   - **Claude Code** and **Cursor**: the MCP page has ready-to-copy settings.
   - **[Lucy](https://justlucy.ai)**: Connectors › Add custom, enter the address and the key (just `sk_…`).

![The MCP page](https://raw.githubusercontent.com/BizzCMS/bizzcms/main/docs/images/admin-mcp.png)
