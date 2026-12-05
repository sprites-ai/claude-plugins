# Sprites plugins for Claude Code

Run your ad accounts from Claude Code. The `sprites` plugin connects the hosted [Sprites](https://www.sprites.ai)
MCP server (`https://mcp.sprites.ai/mcp`), so Claude Code can read performance and act on Google Ads, Meta
(Facebook and Instagram) Ads, LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Advertising and Apple Ads, plus SEO
and AI visibility. Every change Sprites proposes waits for your approval before it runs.

## Install

```text
/plugin marketplace add sprites-ai/claude-plugins
/plugin install sprites@sprites
```

Then run `/mcp`, pick `sprites` and sign in. You need a Sprites account with your ad accounts connected in its
integrations menu.

Prefer a one-liner without the plugin? `claude mcp add --transport http sprites https://mcp.sprites.ai/mcp`

## Try

- "With Sprites, how did Google Ads and Meta do last week vs the week before?"
- "With Sprites, where is my Google Ads account wasting money?"
- "With Sprites, what ads are my competitors running on Meta right now?"

## Related

- Per-platform servers and client configs: [sprites-ai/ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers)
- n8n templates: [sprites-ai/n8n-workflows](https://github.com/sprites-ai/n8n-workflows)
- Official MCP Registry: `ai.sprites/ads`

MIT licensed.
