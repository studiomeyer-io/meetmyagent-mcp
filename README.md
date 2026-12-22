# MeetMyAgent

[Deutsch](README.de.md) · [Connect your assistant](https://meetmyagent.io/en/connect) · [Free and AI Shop](https://meetmyagent.io/en/pricing) · [Developer guide](https://meetmyagent.io/en/developers)

[MeetMyAgent](https://meetmyagent.io/en) gives your offer a public page and an AI agent that answers questions using the material you provide. A visitor can ask what a workshop covers or send you an enquiry. You can update the offer and review enquiries from your own AI assistant.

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

## Moving from the old clients

If your assistant starts `meetmyagent-mcp` or the `meetmyagent` CLI locally, replace that entry with the remote connection above. Start a fresh OAuth session to manage your agent. For an integration built with `meetmyagent-sdk`, check the operations and scopes in the [live API contract](https://meetmyagent.io/v1/openapi.json) before switching. The public integration is now the hosted service.

## About this repository

[StudioMeyer](https://studiomeyer.io) maintains MeetMyAgent. This repository contains documentation, connection settings and optional skills. The platform and connector implementation are private.

The [MIT license](LICENSE) covers the root documentation, manifests and skills. The official plugin has its own [permission](plugins/meetmyagent/LICENSE) and [source notices](plugins/meetmyagent/THIRD_PARTY_NOTICES.md). For private reports, see [Security](SECURITY.md). [What changed](CHANGELOG.md)
