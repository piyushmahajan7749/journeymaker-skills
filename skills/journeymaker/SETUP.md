# Connect JourneyMaker when you choose

You can use a Markdown overview and the local handoff guide without signing in. For saved projects, use a workspace and endpoint you are authorized to access. Ask your workspace administrator for the full remote MCP URL for your environment. Staging and the production pilot use separate accounts and permissions. [Request early access](https://journeymaker.io/contact) if needed.

## ChatGPT and Claude on the web

You can connect from either website without cloning this repository. The GitHub link opens instructions. The **Server URL** field needs the full JourneyMaker MCP address from your workspace administrator, ending in `/api/mcp`. Use the matching staging or production account. An early-access inquiry does not create a connection.

### ChatGPT

This configuration was tested in ChatGPT on the web with a fresh JourneyMaker staging user on 16 December 2026.

1. Open [Plugins](https://chatgpt.com/plugins), select **+** and choose **Add custom MCP server**. On managed accounts, ask an administrator if this option is missing.
2. Give it a distinct name such as **JourneyMaker Staging**. Paste your administrator's **Server URL** and choose **OAuth**.
3. Open **Advanced OAuth settings**. Wait for discovery to finish. Choose **Dynamic Client Registration (DCR)** under **Registration method**, even if ChatGPT preselects CIMD. Keep `openid` checked. Enter `offline_access` in **Base scopes** to allow session refresh. For this setup, turn off the optional **OIDC enabled** switch. Keep OAuth and `openid` enabled.
4. Leave the discovered endpoints and resource in place. Confirm the resource matches your server URL. You do not need to enter a client ID or secret. Review the server and permissions before selecting **Create as a plugin**.
5. Continue to JourneyMaker. Check the account and the return destination before approving identity access. After ChatGPT confirms the connection, select **Try in chat** and run the check below.

If an older plugin keeps failing to confirm the connection, keep it in place while testing a fresh configuration with a distinct name. A new plugin has its own workspace approval. [OpenAI setup guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)

### Claude on the web

1. Open [Connectors](https://claude.ai/settings/connectors). Choose **+ Add** and **Add custom connector**. On a managed plan, an owner may need to add it first.
2. Enter the full server URL, continue and check the connector name. Choose **OAuth** and **Automatic registration (DCR)** if prompted for the client type.
3. Add the connector, choose **Connect**, review the JourneyMaker sign-in and consent, then enable the connector in a new chat. [Claude setup guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Check the connection

Ask in the chat where the new plugin or connector is enabled.

> Use JourneyMaker to call get_connection. Tell me which scopes are granted. If access is pending, show the approval link and stop. Do not modify anything.

**Pending means sign-in succeeded.** Open the returned Settings link in the same environment. Check that Studio shows the same account you used for OAuth. An existing Studio session may belong to a different person. Under **Agent connections**, refresh the list and match the new connection. Select the intended workspace, check **Read projects** only and choose **Approve connection**. Leave edits and generation off for this check.

> Check get_connection again and list_workspaces. If there is exactly one workspace, call list_projects there and tell me the count. Otherwise ask which workspace to use. Do not make changes.

A count of zero is valid in a new workspace. If the connection fails before consent, check the server URL, account and registration method. If discovery returns 404, ask the administrator whether the server is enabled for that environment. For support, send the time, client, server hostname and the visible error. Omit callback links, codes, tokens and screenshots containing credentials.

## Claude Code and Codex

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
