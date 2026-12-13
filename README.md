<img src=".claude-plugin/icon.png" alt="OttoCalls" width="96" height="96">

# OttoCalls for Claude

Have Otto phone businesses for you: restaurant bookings, appointments, cancellations, refunds,
billing disputes and long holds with airlines or the IRS. Fixed price per call, and you're only
charged if Otto gets it done.

This plugin connects Claude to the OttoCalls MCP server (`https://ottocalls.co/mcp`) and adds a
skill that tells Claude how to place a call well: get the details, confirm you're authorized,
show you the price and payment link, then follow the call and pass on any question the business asks.

## Install (Claude Code)

```
/plugin marketplace add OttoCalls/ottocalls-plugin
/plugin install ottocalls@ottocalls
```

Then ask, for example: *"Cancel my Planet Fitness membership"* or *"Book a table for 4 at an Italian place in Austin, Friday 7pm."*

## Claude.ai and Claude Desktop

Add OttoCalls as a custom connector with the URL `https://ottocalls.co/mcp`.
Setup steps: https://ottocalls.co/claude

## How it works

1. You tell Claude what you need. Claude collects what Otto needs and asks you to confirm you're the account holder (or authorized by them).
2. Claude shows the price and a secure Stripe payment link. Your card is authorized, not charged.
3. Otto calls the business, waits on hold, and talks to the person who answers.
4. You get the result in Claude and by email. You're charged only if Otto gets it done.

Prices: quick calls $5, customer-service calls $14, long-hold companies (airlines, IRS, insurers) $29.
Customers need a US or Canadian mobile. Otto only calls businesses.

[Terms](https://ottocalls.co/terms) · [Privacy](https://ottocalls.co/privacy) · [Security and data](https://ottocalls.co/security) (for IT admins) · help@ottocalls.co
