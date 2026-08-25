# Agent Instructions

## Cloudflare Development

This repository is configured for Cloudflare development in Cursor (desktop and Cloud Agents).

### Tools available

- **Wrangler CLI** — installed in the Cloud Agent environment via `.cursor/environment.json`. Authenticates with `CLOUDFLARE_API_TOKEN`.
- **Cloudflare Skills** — committed in `.agents/skills/` (13 skills: Workers, Durable Objects, R2, D1, Agents SDK, etc.)
- **MCP servers** — configured in `.cursor/mcp.json`

### Authentication (Cloud Agents)

Interactive Cloudflare OAuth is **not available** in Cloud Agents. Use an API token:

1. Create a token at [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens). The **Edit Cloudflare Workers** template is a good start; include **Account Settings: Read** (or **Account Resources: Read**) so account ID can be auto-detected.
2. Add it as the Cloud Agent secret `CLOUDFLARE_API_TOKEN`.
3. Optionally add `CLOUDFLARE_ACCOUNT_ID` if the token can see more than one account.

Do not commit the token. `.cursor/mcp.json` reads it from the environment:

```json
"Authorization": "Bearer ${env:CLOUDFLARE_API_TOKEN}"
```

Wrangler uses the same variable automatically (`wrangler whoami`, `wrangler deploy`).

The `cloudflare-docs` server is public and requires no authentication.

### MCP servers

| Server | URL | Auth |
|--------|-----|------|
| `cloudflare` | `https://mcp.cloudflare.com/mcp` | API token (Code Mode: `search` / `execute`) |
| `cloudflare-docs` | `https://docs.mcp.cloudflare.com/mcp` | None |
| `cloudflare-bindings` | `https://bindings.mcp.cloudflare.com/mcp` | OAuth in Cursor desktop |
| `cloudflare-builds` | `https://builds.mcp.cloudflare.com/mcp` | OAuth in Cursor desktop |
| `cloudflare-observability` | `https://observability.mcp.cloudflare.com/mcp` | OAuth in Cursor desktop |

On the desktop IDE, OAuth still works for the domain-specific servers. Install the **Cloudflare plugin** (`/add-plugin cloudflare`) for bundled skills.

### Environment

Cloud Agents resolve environment config in this order:

1. `.cursor/environment.json` (this repo)
2. Personal saved environment
3. Team saved environment

After merging changes to `environment.json`, enable **Builds** on your environment in the [Cloud Agents dashboard](https://cursor.com/dashboard/cloud-agents#environments) for faster startup.
