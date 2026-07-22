# ProtoNote MCP Server

**Hosted remote MCP server** for [ProtoNote](https://protonote.io) — share prototypes and Claude artifacts for team review. Say *"make this a ProtoNote"* and Claude publishes your HTML to a hosted, sandboxed share link. Reviewers open it with no account and pin positioned, threaded feedback notes on the rendered page; pull open notes back into Claude (with their positions) to apply the changes.

- **Endpoint:** `https://protonote.io/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration)
- **One-click add:** [protonote.io/connector](https://protonote.io/connector)
- **Official MCP Registry:** [`io.protonote/protonote`](https://registry.modelcontextprotocol.io/v0.1/servers?search=protonote)

## Tools

| Tool | Type | Description |
|---|---|---|
| `create_protonote` | write | Publish HTML (single page or one page per view) to a hosted share link |
| `get_notes` | read-only | Pull the positioned feedback notes reviewers left, with replies and resolved state |
| `add_version` | write | Push a revision to the same share link; earlier notes stay on their versions |

## Setup (30 seconds)

1. In Claude: **Settings → Customize → Connectors → Add custom connector**
2. Paste `https://protonote.io/api/mcp`
3. Sign in to ProtoNote when prompted (free)

Full setup guide: https://protonote.io/connector

## Notes

- This is a **closed-source hosted service**; this repository is its public documentation home. The server requires per-user OAuth, so it cannot run from a Dockerfile — every session is a real signed-in ProtoNote account.
- Reviewing is always free for the people you share with; the connector itself is fully free.
- Privacy policy: https://protonote.io/privacy · Terms: https://protonote.io/terms · Support: support@protonote.io
