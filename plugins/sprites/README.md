# Sprites plugin for Claude Code

This plugin connects Claude Code to the hosted Sprites MCP server (`https://mcp.sprites.ai/mcp`). Sprites is an AI
marketing agent: Claude Code can read performance and act on Google Ads, Meta (Facebook and Instagram) Ads, LinkedIn
Ads, TikTok Ads, Reddit Ads, Microsoft Advertising and Apple Ads, plus SEO and AI visibility. Every change Sprites
proposes waits for your approval before it runs.

## Install

```text
/plugin marketplace add sprites-ai/claude-plugins
/plugin install sprites@sprites
```

## Sign in

Run `/mcp`, pick `sprites` and sign in with your Sprites account. You need a Sprites account
([sprites.ai](https://www.sprites.ai)) with at least one ad account connected in its integrations menu.

## Try

- "With Sprites, how did Google Ads and Meta do last week vs the week before?"
- "With Sprites, where is my Google Ads account wasting money?"
- "With Sprites, what ads are my competitors running on Meta right now?"

## What it adds

One MCP server, `sprites` (HTTP, OAuth sign-in). No local code runs and nothing is stored on your machine.

MIT licensed. Questions: contact@sprites.ai
