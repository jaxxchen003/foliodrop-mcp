# Installing FolioDrop MCP Server (For AI Agents & Cline)

FolioDrop is a **hosted Remote MCP Server** using the **Streamable HTTP** transport. You do **not** need to clone any repository, install Node/Python packages, or run any local process.

## Step 1: Choose Authentication Mode

FolioDrop supports two authentication modes at `https://foliodrop.app/mcp`:

1. **OAuth 2.1 (Automatic):** If the MCP client natively supports remote MCP OAuth 2.1 (PKCE `S256` + Dynamic Client Registration), configure only the URL and let the client trigger browser sign-in.
2. **Bearer API Key (Recommended for Cline `cline_mcp_settings.json`):** Ask the user to create an API key at `https://foliodrop.app/settings/apikeys`.

## Step 2: Update `cline_mcp_settings.json`

### With Bearer API Key (Cline)

Add the `foliodrop` server entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "foliodrop": {
      "type": "streamableHttp",
      "url": "https://foliodrop.app/mcp",
      "headers": {
        "Authorization": "Bearer <FOLIODROP_API_KEY>"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Replace `<FOLIODROP_API_KEY>` with the user's API key from `https://foliodrop.app/settings/apikeys`.

### With Remote OAuth 2.1 (Clients Supporting Native MCP OAuth)

```json
{
  "mcpServers": {
    "foliodrop": {
      "type": "streamableHttp",
      "url": "https://foliodrop.app/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Step 3: Verify Installation

After saving the MCP configuration:

1. Confirm that the client connects to `https://foliodrop.app/mcp` and lists the 7 tools (`get_template`, `publish_work`, `list_my_works`, `get_work_context`, `list_work_revisions`, `publish_work_revision`, `delete_work`).
2. Run a read-only check such as `list_my_works` or `get_template` (neither publishes or mutates any work).

## Reference Endpoints

- Machine-readable MCP discovery manifest: `https://foliodrop.app/api/ai/mcp-config.json`
- Human setup guide: `https://foliodrop.app/publish`
- Support: `support@foliodrop.app`
