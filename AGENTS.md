# AGENTS.md

This repo is the public MWS Deploy MCP client.

- Remote MCP: `https://app.mws.co.il/mcp`
- Docs: https://app.mws.co.il/docs/mcp
- Public API docs: https://mws.co.il/developers/
- Auth walkthrough: https://mws.co.il/auth.md

## Rules for coding agents

1. Do not charge a card. Pay tools return a link only.
2. Writes need `confirm=true` after the customer said yes.
3. Do not invent prices. Read https://mws.co.il/pricing.md or the live product page.
4. Public catalog questions can use https://mws.co.il/v1/ask/ with no token.
5. Account tools need OAuth scope `mcp`.
6. Prefer the remote URL. Use `npx -y github:mws-cloud/mws-mcp` only when a stdio server is required.

## Local stdio

```bash
npx -y github:mws-cloud/mws-mcp
```
