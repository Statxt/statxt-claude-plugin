# Statxt for Claude

Statxt is a business SMS and MMS platform. This plugin connects Claude to your Statxt workspace so you can look up contacts and message history, check a message against do-not-contact lists, quiet hours and banned words, draft and launch campaigns, follow delivery, and review usage and credits, all from a conversation. Claude asks you to confirm before anything is sent, launched, deleted, purchased or moved.

The plugin works in claude.ai (web, desktop and mobile), Cowork and Claude Code.

## What's in the plugin

| Component | What it does |
|---|---|
| `.mcp.json` | Points Claude at the Statxt remote MCP server, `https://mcp.statxt.com/mcp` |
| `skills/statxt-workflows` | Teaches Claude the safe order of operations for Statxt: resolve real records first, preview and compliance-check every send, and get explicit confirmation before any write |

The plugin contains only Markdown and JSON. It runs no local code, installs no packages, and has no hooks.

## Requirements

- A Statxt account at [statxt.com](https://www.statxt.com). Sending messages also needs a sender phone number and, for US traffic, an approved 10DLC registration in Statxt.
- What you can do follows your Statxt role. Viewers can read; members and managers can send and draft; owners and admins can also launch campaigns, change compliance settings and allocate credits.

## Connect

1. Add the plugin, then open its **Connectors** tab and connect **Statxt**. In Claude Code the server connects when the plugin loads; run `/mcp` to sign in.
2. Sign in to Statxt and approve access on the consent screen. Sign-in uses OAuth 2.1 with PKCE. You never paste an API key or token into Claude.
3. Try: "Show my Statxt usage for this billing period."

To disconnect, remove the connector in Claude, or revoke the connection in Statxt under **Settings → Developers → MCP**. A revoked connection stops working on its next request.

## What Claude can do

- **Contacts and groups:** search, look up by phone, create, update, bulk import, manage group membership, delete
- **Messages:** preview a send (merge fields, compliance, segments, credit cost), send SMS/MMS, upload media for MMS, follow delivery status, read history
- **Campaigns:** preflight, create drafts, launch, pause, cancel, read results
- **Templates and compliance:** manage templates, read and update quiet hours, list banned words, check a draft message
- **Workspace:** sender numbers, premium numbers, 10DLC status, webhooks, AI employees and missions, notifications, usage, credit allocation

Every tool declares whether it only reads or changes data, so Claude can ask before each change. Sending a message, launching a campaign, buying or releasing a number, and allocating credits also require an explicit `confirmed: true` from Claude after you approve.

## Data and network use

- The plugin connects to one server, `https://mcp.statxt.com/mcp`, operated by Statxt. It sends no data anywhere else.
- Each tool call carries only the fields that tool needs, such as a phone number, a message body or a campaign ID. Results come from your Statxt workspace.
- The MCP server doesn't store tool payloads. It redacts message bodies, phone numbers, email addresses and credentials from its logs.
- The plugin doesn't read your files, your Claude chat history or Claude memory.

## Privacy policy

Statxt's privacy policy is at [https://www.statxt.com/privacy](https://www.statxt.com/privacy). It covers what Statxt collects, how it is used and stored, which subprocessors receive it ([list](https://www.statxt.com/subprocessors)), how long it is kept, and how to contact Statxt about your data. Messages and contacts you reach through this plugin are the same data you already hold in Statxt and follow your account's retention settings.

## Support

- Documentation: [https://www.statxt.com/mcp](https://www.statxt.com/mcp)
- Help: [https://www.statxt.com/help](https://www.statxt.com/help) or support@statxt.com
- Security reports: security@statxt.com (see `SECURITY.md`)
- Terms: [https://www.statxt.com/terms](https://www.statxt.com/terms)

## License

MIT. See `LICENSE`.
