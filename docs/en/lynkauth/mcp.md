---
order: 11
---

# MCP Service

LynkAuth includes an **MCP (Model Context Protocol)** service that lets authorized agents manage the platform. It uses **Streamable HTTP** (stateless) transport and can be accessed only with a valid Bearer token.

## Enable and Authenticate

1. Go to Admin → **MCP** → enable "Enable MCP endpoint".
2. Click "Generate Token", save the token, and copy it.
3. Select an access tier and enable "Prefix tool names" if needed.
4. The endpoint is `https://<issuer>/mcp`.

Requests must include the following headers:

```http
Authorization: Bearer <token>
Content-Type: application/json
```

When the switch is off or the token does not match, the endpoint returns `401` with `WWW-Authenticate: Bearer`. `GET /mcp` returns `405`, and `DELETE /mcp` returns `204`.

Response format is negotiated through `Accept`: by default, the endpoint returns `application/json`. If the client accepts only `text/event-stream`, it returns a single SSE event named `event: message` whose contents match the JSON response.

## Access Tiers

| Tier | Capabilities | Description |
| --- | --- | --- |
| `readonly` | 6 read-only tools: `system_status`, `list_audit_logs`, `get_settings`, `list_upstreams`, `list_clients`, `list_users` | `tools/list` hides write tools; explicitly calling a write tool returns `mcp_read_only` |
| `limited` (default) | Can modify most configuration and upstream/downstream channels | Cannot modify the `database`, `server`, or `mcp` sections, preventing accidental database switches, issuer changes, or privilege escalation |
| `full` | All tools and all editable sections | Allows switching databases (first probes connectivity, rebuilds the schema, and returns `relogin_required`) |

The tier is stored in `mcp.access` in `config.json` and can be changed directly from the MCP page in the admin console; the token itself stays the same.

**Tool prefix**: When `mcp.tool_prefix` is enabled, every tool name returned by `tools/list` is prefixed with `lynkauth_` (for example, `lynkauth_system_status`), and `tools/call` must also use the prefixed names. When disabled, only the original names are accepted.

## Quick Verification

```bash
curl -s https://example.com/mcp \
  -H "Authorization: Bearer $LYNKAUTH_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

The response includes `serverInfo.name=lynkauth`, `protocolVersion`, and `capabilities.tools`. You can then call `tools/list` and `tools/call`.

## Tool Reference

| Tool | Purpose | Key parameters |
| --- | --- | --- |
| `system_status` | Version, uptime, database and Redis status, user/client/session counts, and an overview of email and upstream providers | None |
| `list_audit_logs` | Read audit logs (newest first) | `limit`, `action` prefix, `actor`, `target`, `since` |
| `get_settings` | Read configuration sections; omitting `section` returns all readable sections, with secrets masked automatically | `section` |
| `update_settings` | Modify configuration sections (validation rules match the admin console) | `section`, `values` |
| `list_upstreams` | List upstream providers, with `client_secret` masked | None |
| `create_upstream` | Create an upstream provider | `key`, `name`, `client_id`, three endpoints, `scopes`, etc. |
| `update_upstream` | Partially update a provider by `id` | `id`, `values` |
| `set_upstream_enabled` | Enable or disable a provider; checks configuration completeness before enabling | `id`, `enabled` |
| `delete_upstream` | Delete a provider and clean up its uploaded icon | `id` |
| `list_clients` | List downstream OAuth clients | None |
| `create_client` | Create a downstream client; the secret is returned only once | `name`, `redirect_uris`, `scopes`, etc. |
| `update_client` | Update a client by its numeric `id` | `id`, `values` |
| `delete_client` | Delete a client and revoke its tokens | `id` |
| `list_users` | Read-only user list | `query`, `page`, `per_page` |

Conventions:

- `tools/call` always returns JSON text inside `content[0].text`; tool-level failures include `isError: true`.
- The sections allowed in `update_settings` depend on the access tier: the limited tier blocks `database`/`server`/`mcp`, while the full tier allows database switching.
- Every `initialize` and `tools/call` request is written to the audit log (`mcp.initialize`, `mcp.tool_call`).
- The protocol version is always `2025-06-18`; there is no session ID, so retries are safe.

## Security Recommendations

- A token is equivalent to administrator privileges. Give it only to trusted agents and rotate it regularly in the admin console.
- Do not expose `/mcp` on a public address without TLS; if possible, restrict source IPs with a reverse proxy.
- If you suspect a leak, first disable MCP or regenerate the token in the admin console, then check `mcp.tool_call` entries in the audit log.