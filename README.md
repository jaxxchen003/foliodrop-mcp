<p align="center">
  <img src="./logo-400x400.png" alt="FolioDrop Logo" width="120" height="120" />
</p>

# FolioDrop MCP Server

Official documentation and MCP metadata repository for the **[FolioDrop](https://foliodrop.app)** remote MCP server (`https://foliodrop.app/mcp`).

FolioDrop turns complete AI-generated HTML pages, portfolios, pitch decks, and interactive artifacts from Claude, ChatGPT, Cursor, Cline, or DeepSeek into instant, shareable live URLs — with curated templates and immutable revision history.

- **Remote Endpoint (Streamable HTTP):** `https://foliodrop.app/mcp`
- **Protocol Versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Authentication:** OAuth 2.1 (`authorization_code` + PKCE `S256` + Dynamic Client Registration) or Bearer API Key fallback
- **Discovery Manifest:** [`https://foliodrop.app/api/ai/mcp-config.json`](https://foliodrop.app/api/ai/mcp-config.json)
- **OpenAPI Alternative:** [`https://foliodrop.app/api/ai/openapi.json`](https://foliodrop.app/api/ai/openapi.json)
- **Documentation & Pricing:** [`https://foliodrop.app/ai`](https://foliodrop.app/ai) · [`https://foliodrop.app/publish`](https://foliodrop.app/publish)

---

## Available MCP Tools (7)

| Tool | Description |
| :--- | :--- |
| `get_template` | Read a curated template, its source HTML URL, preview, and adaptation brief without publishing anything. |
| `publish_work` | Publish one user-approved complete HTML work and return the live FolioDrop share URL. |
| `list_my_works` | List works owned by the connected FolioDrop account. |
| `get_work_context` | Read an owned work, current immutable revision, stable share URL, and current HTML before editing. |
| `list_work_revisions` | List immutable revision history for an owned work without returning historical HTML. |
| `publish_work_revision` | Publish a new revision to the same work ID and stable URL with `baseRevisionId` conflict protection. |
| `delete_work` | Delete a work owned by the connected account. |

---

## Quick Setup

FolioDrop is a **zero-install remote MCP server** — no local cloning, build step, or runtime dependencies required.

### Option 1: OAuth 2.1 (Recommended for Clients Supporting Remote OAuth)

Add the remote Streamable HTTP server directly to your MCP client configuration:

```json
{
  "mcpServers": {
    "foliodrop": {
      "url": "https://foliodrop.app/mcp"
    }
  }
}
```

When prompted, complete the one-click OAuth 2.1 authorization flow in your browser.

### Option 2: Cline (`cline_mcp_settings.json`) / Bearer API Key Fallback

If your MCP client (such as Cline or a custom harness) prefers static header authentication:

1. Sign in at [`https://foliodrop.app/settings/apikeys`](https://foliodrop.app/settings/apikeys) and generate an API key (`FOLIODROP_API_KEY`).
2. Add the following entry to your MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "foliodrop": {
      "type": "streamableHttp",
      "url": "https://foliodrop.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FOLIODROP_API_KEY"
      }
    }
  }
}
```

For automated agent setup instructions, see [`llms-install.md`](./llms-install.md).

---

## Security & Trust Model

- **Scoped ownership:** Every read/edit/delete operation is restricted to works owned by the authenticated FolioDrop account.
- **Explicit user approval:** `publish_work` and `publish_work_revision` publish user-approved HTML documents and protect against accidental overwrites via `baseRevisionId` conflict checking.
- **OAuth 2.1 metadata:**
  - Protected Resource Metadata: `https://foliodrop.app/.well-known/oauth-protected-resource/mcp`
  - Authorization Server Metadata: `https://foliodrop.app/.well-known/oauth-authorization-server`
  - Dynamic Client Registration: `https://foliodrop.app/oauth/register`

---

## Support

- Website: [https://foliodrop.app](https://foliodrop.app)
- AI & MCP Docs: [https://foliodrop.app/ai](https://foliodrop.app/ai)
- Contact: `support@foliodrop.app`
