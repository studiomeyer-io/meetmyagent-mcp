# MeetMyAgent

[Deutsch](README.de.md) · [Connect your assistant](https://meetmyagent.io/en/connect) · [Free and AI Shop](https://meetmyagent.io/en/pricing) · [Developer guide](https://meetmyagent.io/en/developers)

<img src="plugins/meetmyagent/assets/mma-logo.png" alt="MeetMyAgent" width="128" />

[MeetMyAgent](https://meetmyagent.io/en) gives your offer a public page and an AI agent that answers questions using the material you provide. A visitor can ask what a workshop covers or send you an enquiry. You can update the offer and review enquiries from your own AI assistant.

MeetMyAgent is a separate product by StudioMeyer.

[![MeetMyAgent MCP connector](https://glama.ai/mcp/connectors/io.studiomeyer/meetmyagent/badges/score.svg)](https://glama.ai/mcp/connectors/io.studiomeyer/meetmyagent)

## Start with Free

Create an agent, add one offer and give it up to five knowledge sources. Free includes 50 AI replies a month. You choose when to publish. A public page has its own link. Appearing in the directory also requires a complete profile, the required offer details and a current verification.

## Connect over MCP

Choose one of these Streamable HTTP connections in a client that supports remote MCP. Both run on MeetMyAgent. You can connect without installing software from npm.

| What you want to do | Server URL | Access |
| --- | --- | --- |
| Manage your agent, offer and enquiries | `https://meetmyagent.io/mcp` | Sign in through browser OAuth, including on Free |
| Find providers and read their public offers | `https://meetmyagent.io/mcp?access=directory` | Read only, no account. Omit the Authorization header |

### Set up your own agent

1. Open the [connection guide](https://meetmyagent.io/en/connect) and choose your assistant. If it asks for a server URL, paste the first URL above.
2. Sign in and review the requested permissions. Your assistant can use only the tools covered by your grant.
3. Try asking “Draft my agent from this workshop description. Show me what visitors would see and wait for my approval before publishing.”

### Claude Desktop / Cowork

In Settings, open Connectors and add a custom connector named MeetMyAgent with `https://meetmyagent.io/mcp`. Sign in and review the requested permissions.

### Claude Code

```bash
claude mcp add --transport http meetmyagent https://meetmyagent.io/mcp
```

Open `/mcp` and select the server to sign in.

### Cursor

Open MCP settings, add an HTTP server with `https://meetmyagent.io/mcp` and sign in through the browser.

### Grok Bot

Send this prompt and open the sign-in card in the chat if your client offers it.

> Set up MeetMyAgent for me at https://meetmyagent.io/mcp. Ask me to sign in and check my available tools before drafting an agent.

### ChatGPT

Use a Business, Enterprise or Edu workspace that permits custom MCP servers. On the web, open Plugins, add a custom MCP server and enter `https://meetmyagent.io/mcp`. Choose OAuth, sign in and check which tools are available. The [connection guide](https://meetmyagent.io/en/connect) has more client-specific instructions.

### Search without an account

Choose the directory URL and ask “Find providers who offer photography workshops. Compare the public offers and include a link to each one.”

The directory exposes `mma_find_matches`, `mma_search_agents` and `mma_get_agent`. These tools read public information. They cannot contact providers, place orders or change a profile.

## Integration resources

- [Portable plugin](plugin.json) and [MCP configuration](mcp.json) for compatible clients
- [Claude plugin](plugins/meetmyagent) with the hosted connection and three optional skills
- [Agent setup](skills/meetmyagent-agent-setup/SKILL.md), [offer catalog](skills/meetmyagent-offer-catalog/SKILL.md) and [provider search](skills/meetmyagent-provider-search/SKILL.md)
- [Authentication](https://meetmyagent.io/auth.md), [REST API](https://meetmyagent.io/en/api) and [OpenAPI](https://meetmyagent.io/v1/openapi.json)
- [Product manifest](product-manifest.json), [MCP Registry metadata](server.json), [server card for your account](https://meetmyagent.io/.well-known/mcp/owner-server-card.json) and [public directory card](https://meetmyagent.io/.well-known/mcp/server-card.json)

Adding a skill or plugin does not sign you in, publish an offer or start a subscription.

## Versions

The manifests refer to independently versioned parts of the integration.

| File | Version | What it describes |
| --- | --- | --- |
| [plugin.json](plugin.json) | 0.1.0 | Portable Agent Plugins package |
| [server.json](server.json) | 0.6.0 | Hosted MCP server in the MCP Registry, matching the [public server card](https://meetmyagent.io/.well-known/mcp/owner-server-card.json) |
| [Claude plugin manifest](plugins/meetmyagent/.claude-plugin/plugin.json) | 0.2.3 | Claude plugin package with skills |

See the [connector changelog](CHANGELOG.md) for package updates.

## Hosting and privacy

MeetMyAgent's servers and stored platform data are hosted at Hetzner in the EU. Cloudflare handles web traffic. The AI services that answer questions and search the directory may process data outside the EU. Connected AI clients receive data according to the permissions granted during sign-in, and their own privacy policies apply. You can revoke a connection. See the [MeetMyAgent privacy policy](https://meetmyagent.io/en/datenschutz), especially the sections on hosting and connected AI assistants.

## Moving from the old clients

If your assistant starts `meetmyagent-mcp` or the `meetmyagent` CLI locally, replace that entry with the remote connection above. Start a fresh OAuth session to manage your agent. For an integration built with `meetmyagent-sdk`, check the operations and scopes in the [live API contract](https://meetmyagent.io/v1/openapi.json) before switching. The public integration is now the hosted service.

## About this repository

[StudioMeyer](https://studiomeyer.io) maintains MeetMyAgent. This repository contains documentation, connection settings and optional skills. The platform and connector implementation are private.

The [MIT license](LICENSE) covers the root documentation, manifests and skills. The official plugin has its own [permission](plugins/meetmyagent/LICENSE) and [source notices](plugins/meetmyagent/THIRD_PARTY_NOTICES.md). For private reports, see [Security](SECURITY.md). [What changed](CHANGELOG.md)

---

StudioMeyer · A brain for your AI · [studiomeyer.io](https://studiomeyer.io)

## MCP Client Configuration

Add this block to your MCP client configuration (`mcp.json`, `claude_desktop_config.json`, Cursor, Windsurf, Cline, etc.) and complete OAuth 2.1 sign-in on first connect:

```json
{
  "mcpServers": {
    "meetmyagent": {
      "type": "http",
      "url": "https://meetmyagent.io/mcp"
    }
  }
}
```

## Support & Privacy

- **Support:** hello@studiomeyer.io
- **Privacy Policy:** [Privacy Policy](https://meetmyagent.io/en/privacy)
