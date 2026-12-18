# Amazon Agent Iris install notes for AI agents

This repository lists the Amazon Agent Iris tools for inspection. The local stub refuses calls. Use a live connection to execute operations.

## Connect

### Managed MCP

Add `https://iris.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Read `skill://amazon-product-image/SKILL.md` or `skill://amazon-video/SKILL.md` through MCP resources or `read_resource`. Check `server_status` for provider access before generating media. Keep provider keys in secure client settings.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/iris/) · [Choose a workflow](https://www.kuudo.com/agents.md)


### Private Cloud

Use the deployment hostname and credentials from the operator's secure client settings.

```json
{
  "mcpServers": {
    "amazon-agent-iris-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": { "Authorization": "Bearer <your Kuudo API key>" }
    }
  }
}
```

Canonical product page: https://www.kuudo.com/features/amazon-agent-iris/
Docs: https://www.kuudo.com/docs/amazon-agent-iris/
Client quick starts: https://www.kuudo.com/docs/

## Local: inspect the catalog only

```bash
npm ci
node src/index.mjs
```

`tools/list` returns 13 catalog entries. Every `tools/call` returns `isError: true` with setup guidance.
