# InsightLeap MCP server

Read-only access to your Amazon Vendor Central data in InsightLeap (Buy Box history, third-party offers, MAP breaches, listing content changes and sales), for Claude, ChatGPT, Claude Code and any MCP client. Seller Central accounts work too.

- **Server URL:** `https://mcp.insightleap.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your InsightLeap login, or a personal token from Account Settings > API Access
- **Docs:** [insightleap.com/docs/api](https://insightleap.com/docs/api)
- **About:** [insightleap.com/mcp](https://insightleap.com/mcp)

InsightLeap hosts the server. This repository holds its listing metadata, not source code: `server.json` for the MCP registry, `lhm.plugin.json` for LobeHub, and `.mcp.json` for clients that read one.

## Tools

Every tool is read-only, and each person sees only the accounts and data their role in InsightLeap allows.

| Tool | Returns |
|---|---|
| `list_accounts` | The Amazon accounts you can read, with the tools your role allows on each |
| `list_products` | An account's products, with tags, price floors and ceilings |
| `get_content_changes` | Listing content changes Amazon.com showed, with old and new values |
| `get_buy_box_history` | Who held the buy box on each crawl, at what price, and the status for your account |
| `get_offer_history` | Third-party offers by seller, price, condition and fulfillment |
| `get_price_breaches` | Sellers pricing below your MAP floor, above your ceiling or past your discount threshold |
| `get_product_sales` | Per-product sales, traffic, inventory and ads by week or month |
| `get_account_sales` | Account totals by week or month |
| `get_insights` | Insight Engine findings with dollar estimates and remedies |
| `get_asin_overview` | One ASIN: product, latest buy box, offers, content changes, findings and sales |

## Connect

**Claude (claude.ai and Claude Desktop):** Settings > Connectors > Add custom connector, paste `https://mcp.insightleap.com/mcp`, then Connect, sign in to InsightLeap and Allow.

**ChatGPT:** Settings > Apps & Connectors, create a custom connector (some plans need developer mode first), paste `https://mcp.insightleap.com/mcp` and choose OAuth.

**Any client that reads an `mcpServers` config:**

```json
{
  "mcpServers": {
    "insightleap": {
      "type": "http",
      "url": "https://mcp.insightleap.com/mcp"
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http insightleap https://mcp.insightleap.com/mcp
```

Then run `/mcp` in Claude Code to sign in.

**Scripts and other agents:** create a personal token under Account Settings > API Access and send it as `Authorization: Bearer <token>`. The same tools are served as a REST API under `https://api.insightleap.com/v1`; see the [API docs](https://insightleap.com/docs/api).

## Support

support@insightleap.com
