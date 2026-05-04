# Third‑Party MCP Integrations (Use Caution)

> [!WARNING]
> **Advisory Only**: This file is for future reference. WABAR does **not** currently use any external MCPs for WhatsApp API calls. All Meta integrations are handled natively via Cloud Functions.


Sources: LobeHub MCP catalog and AIBASE MCP catalog, plus community guidance.

## WhatsApp MCP server (community)
Reported capabilities include:
- Send and retrieve messages.
- Manage media assets.
- Manage business profiles and phone numbers.
- Configure webhooks and handle incoming messages.
- Manage templates and analytics.

## Reported configuration hints
- Environment variables commonly mentioned: `NANGO_SECRET_KEY`, `NANGO_CONNECTION_ID`, `GRAPH_API_TOKEN`.

## Safety notes
- These are third‑party/community integrations, not official Meta sources.
- Validate security, data handling, and compliance before adopting.
- Prefer official Meta APIs for production integrations; use MCP tooling only if it passes security review.
