---
name: mcp-ecosystem
description: MCP ecosystem overview -- 100+ official servers, client compatibility, registries, Claude Code/Cursor/Copilot MCP configuration, and community resources.
triggers:
  - mcp servers
  - mcp clients
  - mcp ecosystem
  - mcp registry
---

# MCP Ecosystem

## Reference Servers (MCP Steering Group)

| Server | Description |
|--------|-------------|
| Everything | Reference/test server with all MCP features |
| Fetch | Web content fetching for LLM consumption |
| Filesystem | Secure file operations with access controls |
| Git | Git repository read, search, manipulation |
| Memory | Knowledge graph persistent memory |
| Sequential Thinking | Reflective problem-solving |
| Time | Time and timezone conversion |

## Official Third-Party Servers (100+)

| Category | Servers |
|----------|---------|
| Cloud | AWS, Azure, GCP, Cloudflare, DigitalOcean |
| Databases | MongoDB, Neo4j, Neon, PlanetScale, Supabase, Turso |
| Dev Tools | GitHub, GitLab, Jira, Confluence, Linear, Sentry |
| Communication | Slack, Discord, Twilio, Resend |
| Productivity | Notion, Obsidian, Google Drive, Dropbox |
| AI/ML | HuggingFace, LangChain, Weights & Biases |
| Search | Algolia, Brave Search, Perplexity, Tavily |
| UI/Design | Figma, 21st.dev, v0 |
| Finance | Stripe, Plaid, Square |

## Client Configuration

### Claude Code
```bash
claude mcp add github -- npx @modelcontextprotocol/server-github
claude mcp add -e API_KEY=xxx my-server -- npx my-server
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

`.mcp.json` (project-scoped):
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_TOKEN": "..."}
    }
  }
}
```

### Cursor
`.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"],
      "autoApprove": ["read_file", "search"]
    }
  }
}
```

### VS Code (Copilot)
`settings.json`:
```json
{
  "github.copilot.chat.mcp.servers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"]
    }
  }
}
```

### Gemini CLI
`~/.gemini/settings.json`:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_TOKEN": "${GITHUB_TOKEN}"}
    }
  }
}
```

## Client Compatibility

| Client | Tools | Resources | Prompts | Sampling |
|--------|-------|-----------|---------|----------|
| Claude Code | Yes | Yes | Yes | Yes |
| Claude Desktop | Yes | Yes | Yes | Yes |
| ChatGPT | Yes | - | - | - |
| VS Code Copilot | Yes | - | - | - |
| Cursor | Yes | - | - | - |
| Cline | Yes | Yes | - | - |

## Development Tools

| Tool | Purpose |
|------|---------|
| MCP Inspector | Interactive testing: `npx -y @modelcontextprotocol/inspector` |
| llms-full.txt | Complete docs for LLM consumption |
| Python SDK | `pip install "mcp[cli]"` |
| TypeScript SDK | `npm install @modelcontextprotocol/sdk` |

## Sources

- [MCP Servers Registry](https://github.com/modelcontextprotocol/servers)
- [MCP Clients](https://modelcontextprotocol.io/clients)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
