<img src=".claude-plugin/icon.png" alt="OttoCalls" width="96" height="96">

# OttoCalls for AI assistants

Have Otto phone businesses for you: restaurant bookings, appointments, cancellations, refunds,
billing disputes and long holds with airlines or the IRS. Fixed price per call, and you only pay
for the result shown before you pay.

Otto is an AI voice agent, and he says so: every call opens with him saying he's an AI assistant
calling for you.

OttoCalls is a remote MCP server. Any AI app that supports remote MCP servers can use it:

```
https://ottocalls.co/mcp
```

Streamable HTTP, no sign-in or API key. You pay for each call yourself on a Stripe page, so your
assistant can't place a call or spend money on its own.

This repo is also the **Claude Code plugin**, which adds a skill that helps Claude place calls well.

## Set it up

### Claude (web, desktop and mobile)

OttoCalls is in Claude's connector directory: [add OttoCalls in Claude](https://claude.ai/plugins/id/plugin_01XfMjEyexcXNEHf9tsLyK9T).

Or add it yourself: Settings → Connectors → **Add custom connector**. Name it OttoCalls and paste `https://ottocalls.co/mcp`.
Available on Claude plans that support custom connectors. Step by step: https://ottocalls.co/claude

### Claude Code

Install the plugin (the connector plus the call-a-business skill):

```
/plugin marketplace add OttoCalls/ottocalls-plugin
/plugin install ottocalls@ottocalls
```

Or just the connector, from your terminal:

```
claude mcp add --transport http ottocalls https://ottocalls.co/mcp
```

### ChatGPT

An OttoCalls app for ChatGPT is coming. Until then, on ChatGPT Business, Enterprise and Edu
workspaces, an admin can add it as a custom MCP server (web only): **Plugins → + → Add custom MCP server**,
connection URL `https://ottocalls.co/mcp`, no authentication.

### Cursor

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "ottocalls": { "url": "https://ottocalls.co/mcp" }
  }
}
```

### VS Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, and enter `https://ottocalls.co/mcp`.
Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "ottocalls": { "type": "http", "url": "https://ottocalls.co/mcp" }
  }
}
```

### Gemini CLI

```
gemini mcp add --transport http -s user ottocalls https://ottocalls.co/mcp
```

Or add to `~/.gemini/settings.json` (note `httpUrl`, not `url`):

```json
{
  "mcpServers": {
    "ottocalls": { "httpUrl": "https://ottocalls.co/mcp" }
  }
}
```

### OpenAI Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.ottocalls]
url = "https://ottocalls.co/mcp"
```

### Any other app

Add a remote MCP server with the URL `https://ottocalls.co/mcp` (transport: Streamable HTTP, sometimes
labelled just "HTTP"; authentication: none). If your app only supports local servers, it can't connect yet.

Setup steps change often. If one of these doesn't match your app, tell us: help@ottocalls.co.

## Try it

Ask your assistant, for example:

- *"Book a table for 4 at an Italian place in Austin, Friday around 7pm."*
- *"Cancel my Planet Fitness membership."*
- *"Call Delta and get a refund for my cancelled flight."*

## How it works

1. You tell your assistant what you need. It collects what Otto needs, plus your email and US or Canadian mobile, and asks you to confirm you're the account holder (or authorized by them).
2. It shows you the exact price and a secure Stripe payment link. Your card is authorized, not charged.
3. Otto calls the business, waits on hold and talks to the person who answers. He opens every call by saying he's an AI assistant calling for you, and that the call is recorded. If the business asks something only you know, your assistant passes on your answer, and Otto may also call your mobile to ask.
4. You get the result in your assistant and by email. You're charged only if Otto gets the result shown before you paid (for some calls, a clear answer or a filed request counts). If he can't reach anyone who can help, you pay nothing.

Prices: quick calls $5, customer-service calls $14, long-hold companies (airlines, IRS, insurers) $29.
Customers need a US or Canadian mobile. Otto only calls businesses, never private people or emergency services.

## Tools

| Tool | What it does |
|---|---|
| `make_call` | Orders a call to a business. Returns the price and a Stripe payment link; nothing happens until you pay. |
| `get_call` | Status and result of a call. Read-only. |
| `answer_question` | Sends your answer when the business asks something mid-call. |

[Terms](https://ottocalls.co/terms) · [Privacy](https://ottocalls.co/privacy) · [Security and data](https://ottocalls.co/security) (for IT admins) · help@ottocalls.co
