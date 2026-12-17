<img src="assets/logo.png" alt="FoxReach" width="96" height="96">

# FoxReach plugin for Rakazo

Run your FoxReach cold email outreach from a [Rakazo](https://rakazo.com) bot. Ask how your campaigns are performing, read and answer replies, add leads, set up sequences and templates, check the health of your sending accounts, and pause or resume campaigns, all in plain language.

FoxReach is a cold email outreach platform for sales teams, founders and agencies. You need a FoxReach account to use this plugin: [www.foxreach.io](https://www.foxreach.io).

## What's in the plugin

- **FoxReach MCP server** (`mcp.json`): the hosted server at `https://api.foxreach.io/mcp` (Streamable HTTP), with 100+ tools for leads, campaigns, sequences, templates, sending accounts, inbox, warmup, lead finder, email verification and webhooks.
- **FoxReach outreach skill** (`skills/foxreach-outreach/SKILL.md`): how the bot should handle common jobs, confirm before any change, and state the credit cost before spending credits.

## Install

1. In Rakazo, open **Integrations**, choose **+**, then **From GitHub**.
2. Paste `https://github.com/foxreach/foxreach-rakazo-plugin` and choose **Preview**.
3. Choose **Connect** for the server and **Add skills** for the skill.
4. Choose **Sign in** on the FoxReach server and log in with your FoxReach account.
5. With a bot selected, choose **Use in this bot**, then ask: "How is my FoxReach outreach doing?"

## Sign in

The server uses OAuth with dynamic client registration, so there is no client ID to set up. The connection only works with the leads, campaigns, accounts and inbox in your own FoxReach workspace.

To use an API key instead, create one in FoxReach under Settings > Integrations > API Keys. In Rakazo, open **Integrations** > **+** > **Manage MCP servers**, edit the FoxReach server, expand **Advanced**, and set the header name to `X-API-Key` and the header value to your key.

## What it sends and where

The plugin contains no code. Rakazo talks only to `https://api.foxreach.io/mcp`, operated by FoxReach. Requests carry the tool arguments the bot chooses (for example a campaign id or the text of a reply you approved) and your FoxReach sign-in. Results come back from your FoxReach workspace. Every tool carries a title and read-only and destructive hints.

How FoxReach handles your data: [Privacy Policy](https://www.foxreach.io/privacy). Terms: [Terms of Service](https://www.foxreach.io/terms).

## Documentation and support

MCP server documentation: [www.foxreach.io/docs/mcp-server](https://www.foxreach.io/docs/mcp-server). Support: support@foxreach.io or [www.foxreach.io/contact](https://www.foxreach.io/contact).

## License

MIT. See [LICENSE](LICENSE).
