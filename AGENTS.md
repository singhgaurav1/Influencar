# Agent Instructions

## Cloudflare Development

This repository is configured for Cloudflare development in Cursor (desktop and Cloud Agents).

### Tools available

- **Wrangler CLI** — installed in the Cloud Agent environment via `.cursor/environment.json`
- **Cloudflare Skills** — committed in `.agents/skills/` (13 skills: Workers, Durable Objects, R2, D1, Agents SDK, etc.)
- **MCP servers** — configured in `.cursor/mcp.json` (local IDE) and via Cursor dashboard (Cloud Agents)

### Cloud Agent MCP setup (one-time, account-level)

Cloud Agents load MCP servers from the **Cursor dashboard**, not from repo `mcp.json` alone. Register these HTTP servers once at [cursor.com/agents](https://cursor.com/agents) (MCP dropdown) or **Dashboard → Integrations & MCP**:

| Server | URL |
|--------|-----|
| `cloudflare` | `https://mcp.cloudflare.com/mcp` |
| `cloudflare-docs` | `https://docs.mcp.cloudflare.com/mcp` |
| `cloudflare-bindings` | `https://bindings.mcp.cloudflare.com/mcp` |
| `cloudflare-builds` | `https://builds.mcp.cloudflare.com/mcp` |
| `cloudflare-observability` | `https://observability.mcp.cloudflare.com/mcp` |

Also install the **Cloudflare plugin** from the Cursor Marketplace (`/add-plugin cloudflare`) for bundled skills and MCP.

### OAuth / login persistence

Cloudflare MCP OAuth is **per-user and persists across chats** once you authenticate. After the first OAuth flow in Cursor (desktop or web), your token is stored in your Cursor account and reused for future Cloud Agent runs. You do not need to log in again each chat unless tokens expire or you revoke access.

The `cloudflare-docs` server is public and requires no authentication.

### Environment

Cloud Agents resolve environment config in this order:

1. `.cursor/environment.json` (this repo)
2. Personal saved environment
3. Team saved environment

After merging changes to `environment.json`, enable **Builds** on your environment in the [Cloud Agents dashboard](https://cursor.com/dashboard/cloud-agents#environments) for faster startup.
