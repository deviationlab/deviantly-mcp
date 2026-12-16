# Deviantly MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-deviationlab-deviantly-mcp-febb0936/badge.svg)](https://www.tensorblock.co/mcp/servers/github-deviationlab-deviantly-mcp-febb0936)

<img src="assets/logo.png" width="96" alt="Deviantly logo">

**Find products people want before the market gets crowded.**

Deviantly gives your AI assistant data on TikTok Shop, dropshipping and print-on-demand products, niches, videos and creators.

This is a hosted server: nothing to run, no API key to copy. This repository holds setup guides and skills. The server source code is not included.

## Connect

Server URL:

```text
https://mcp.deviantly.ai/connect
```

You need a [Deviantly account](https://app.deviantly.ai). Sign in through your browser when your client asks.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "deviantly": { "type": "http", "url": "https://mcp.deviantly.ai/connect" }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http deviantly https://mcp.deviantly.ai/connect
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "deviantly": { "url": "https://mcp.deviantly.ai/connect" }
  }
}
```

## Try it

- Find 5 rising TikTok Shop pet products and compare competing shops.
- Is the LED lamp niche too crowded?
- Find Christmas t-shirt ideas with strong buyer interest.

## Main tools

| Tool | What it does |
| --- | --- |
| `deviantly_get_trending_ideas` | Finds trending products and print-on-demand ideas |
| `deviantly_get_category_map` | Maps categories and niches |
| `deviantly_get_saturation_radar` | Compares competition by niche |
| `deviantly_search_clusters` | Searches niches by keyword |
| `deviantly_get_trend_trajectory` | Shows a 30-day trend |
| `deviantly_get_trend_spikes` | Finds sudden spikes |
| `deviantly_search_videos` | Searches short videos |
| `deviantly_get_video_insights` | Shows public figures for one video |
| `deviantly_get_author_insights` | Reviews one creator |
| `whoami` | Shows the connected profile |
| `submit_feedback` | Sends feedback to Deviantly |

All of these only read data, except `submit_feedback`. The server may offer more tools; your client shows the full list.

## Skills

The [`skills`](skills) folder has ready-made research steps for agents that support skills.

## Good to know

- Sales and revenue are estimates. No score guarantees sales.
- Product data focuses on TikTok Shop in the US.
- Requests may use Deviantly credits. Limits depend on your plan.
- Queries go to `https://mcp.deviantly.ai`. Your AI model also sees the results.

[Privacy](https://deviantly.ai/privacy) | [Terms](https://deviantly.ai/terms) | [Contact](https://deviantly.ai/contact)

## License

The files in this repository use the [MIT License](LICENSE). It does not cover the hosted service or its data.
