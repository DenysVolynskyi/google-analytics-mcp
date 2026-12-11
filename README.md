# Google Analytics MCP server (hosted): connect GA4 to Claude and ChatGPT

A remote, read-only Google Analytics 4 MCP server by [Variafy](https://www.variafy.com). Connect it to Claude, ChatGPT, Claude
Code, Cursor or any MCP client, connect your Google account once in Variafy, and ask about your GA4 traffic and conversions next to your ad results.
Nothing to install or run.

```
https://www.variafy.com/mcp
```

## What you can ask

- "Sessions and conversions by source and medium for the last 30 days."
- "Which landing pages from paid social convert worst?"
- "Why does Meta report more link clicks than GA4 sessions for this campaign?"
- "Put GA4 conversions next to Google Ads and Meta Ads results for last week."

## What it does

- **Reads** GA4 properties you can access: traffic, events and conversions by any dimension and date range. Read-only.
- **Next to your ads**: Meta Ads, Google Ads, Amazon Ads, Pinterest Ads and Search Console in the same conversation.
- **Matches CRM revenue to ads** from Pipedrive, HubSpot, Salesforce, Attio and other CRMs, a Google Sheet or a file.

## Google's official server or this one?

Google publishes an open-source Google Analytics MCP server
([googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp)) that you run yourself. Use it if
you want to host the server and only need GA4.

Variafy is hosted: one address, Google connected once, and GA4 together with your ad accounts and CRM.

Step-by-step setup for ChatGPT and Claude:
[variafy.com/guides/connect-google-analytics-to-chatgpt-claude](https://www.variafy.com/guides/connect-google-analytics-to-chatgpt-claude).
## Connect in one minute

The server address is `https://www.variafy.com/mcp`. There is nothing to install or run. You sign in with your Variafy account
(OAuth) the first time the assistant uses it.

| Client | How to add it |
|---|---|
| ChatGPT | Find **Variafy** in the ChatGPT app directory and connect it. |
| Claude | Find **Variafy** in the Claude connector directory, or add a custom connector with the address above. |
| Claude Code | `claude mcp add --transport http variafy https://www.variafy.com/mcp`, then `/mcp` to sign in. |
| Cursor | Add `{ "mcpServers": { "variafy": { "url": "https://www.variafy.com/mcp" } } }` to `~/.cursor/mcp.json`. |
| Codex, Gemini CLI | Install the plugin from [variafy-plugins](https://github.com/DenysVolynskyi/variafy-plugins). |
| Other MCP clients | Use the address above. Clients without OAuth can send a token from the Variafy console as `Authorization: Bearer …`. |

Check that it works: ask *"Call start_here and show my ad accounts."*

## Plans

The free plan needs no card: one ad account per platform and 50 changes a month. Reading data and pausing ads never count
toward the limit. Paid plans start at $39 a month. Details: [variafy.com/#pricing](https://www.variafy.com/#pricing).

## About this repository

Variafy is a hosted service, so this repository holds no server code: it documents how to connect it. The connector is listed in
the official MCP Registry as `com.variafy/variafy`. Variafy is independent and not affiliated with Meta or Google.

- Help and setup for every assistant: [variafy.com/help](https://www.variafy.com/help)
- Privacy: [variafy.com/privacy](https://www.variafy.com/privacy) · Terms: [variafy.com/terms](https://www.variafy.com/terms)
- Support: support@variafy.com · Issues and questions: open an issue in this repository.
