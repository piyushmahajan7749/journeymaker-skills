# Connect JourneyMaker when you choose

You can use a Markdown overview and the local handoff guide without signing in. For saved projects, use a workspace and endpoint you are authorized to access. Ask your workspace administrator for the full remote MCP URL for your environment. Staging and the production pilot use separate accounts and permissions. [Request early access](https://journeymaker.io/contact) if needed.

## Connect one client

Replace `https://example.invalid/api/mcp` with the HTTPS endpoint supplied to you before saving. The example address is deliberately inactive. Keep unrelated servers and settings. Enter no keys or tokens in these files. If you use more than one environment, give each server a distinct name. A catalog file alone does not grant access.

### Claude Code

Merge this entry into the project's `.mcp.json` only if that is where you want the connection. Review project files before committing them.

```json
{
  "mcpServers": {
    "journeymaker": {
      "type": "http",
      "url": "https://example.invalid/api/mcp"
    }
  }
}
```

Open `/mcp`, select the server and authenticate in your browser. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

### Codex

Add this server to your Codex configuration, using the project’s `.codex/config.toml` for a trusted project or your own `~/.codex/config.toml` for an account-wide connection.

```toml
[mcp_servers.journeymaker]
url = "https://example.invalid/api/mcp"
```

Start a new session. Authenticate in your client or run `codex mcp login journeymaker` if using the CLI. [Codex MCP documentation](https://developers.openai.com/codex/mcp/)

## Approve only the access you intend

1. Ask the agent to run `get_connection`. If the connection is pending, follow its approval link to JourneyMaker Settings for the same environment. Use the same account you signed in with.
2. Under **Agent connections**, select the intended workspace. Choose **Read projects** to inspect projects. Select a shared workspace explicitly if you have access to it. Add **Create and edit** only for requested changes, saved proposals or uploads.
3. Leave **Generate images and run analysis** off unless you want a quoted job. For authorized jobs, cap the connection budget and review the maximum debit. A budget limit alone does not authorize a particular job.
4. Verify the grant using `get_connection` and `list_workspaces`. Use `list_projects` only in the selected workspace. Stop there for a setup-only request. If the tools differ from the [catalog](CATALOG.md), refresh discovery and use only the live capabilities.
5. To stop access, revoke the connection in Settings. To disconnect the client, remove only the server entry you added. Local skill removal is separate.

Do not send passwords, cookies or temporary upload URLs to an agent in chat. The agent uses OAuth. You don't need cloud storage or model keys. [Try a first request](QUICKSTART.md).
