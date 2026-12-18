# Cookie Free Analytics MCP

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [Cookie Free Analytics](https://www.cookiefreeanalytics.com), cookieless web analytics hosted in the EU.

This repository is the public listing (Official MCP Registry, Glama, and install copy). The server itself runs at the product origin. There is nothing to install.

Public contact: hello@cookiefreeanalytics.com.

| | |
|---|---|
| Product | [cookiefreeanalytics.com](https://www.cookiefreeanalytics.com) |
| MCP URL | `https://www.cookiefreeanalytics.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 (RFC 9728 + PKCE). Optional hashed bearer from Account. |
| Registry name | `com.cookiefreeanalytics/mcp` |
| Docs | [docs/api](https://www.cookiefreeanalytics.com/docs/api) |

See your website visitors without a cookie banner, from your AI app.

The server has 21 tools. They return the same totals as the dashboard and never return visitor hashes, raw IPs, or a user graph. Some tools depend on what is included in the signed-in account.

## Install

Paste this URL as a custom connector:

```
https://www.cookiefreeanalytics.com/mcp
```

The client starts OAuth 2.1 on cookiefreeanalytics.com (protected-resource metadata, PKCE S256, dynamic client registration). You sign in to Cookie Free Analytics. A Google login on the website is not an MCP token.

### Claude

Claude.ai / Claude Desktop: **Settings → Connectors → Add custom connector**. URL above. No Client ID or secret.

Claude Code:

```bash
claude mcp add --transport http cookie-free-analytics https://www.cookiefreeanalytics.com/mcp
```

### Cursor

`~/.cursor/mcp.json` (or project `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "cookie-free-analytics": {
      "url": "https://www.cookiefreeanalytics.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json` or user MCP config. Command Palette: **MCP: Add Server**.

```json
{
  "servers": {
    "cookie-free-analytics": {
      "type": "http",
      "url": "https://www.cookiefreeanalytics.com/mcp"
    }
  }
}
```

VS Code opens a browser for OAuth on first connect.

### Grok

[grok.com/connectors](https://grok.com/connectors) → custom connector → the same URL.

## OAuth flow

1. The client `GET`s RFC 9728 metadata for `https://www.cookiefreeanalytics.com/mcp`.
2. PKCE S256 + dynamic client registration. You do not paste a Client ID or Client Secret.
3. Browser sign-in on cookiefreeanalytics.com, then **Allow** on the consent screen. Scopes: `analytics:read`, `sites:write`.
4. The client calls `POST /mcp` with the access token.

curl and scripts may still send `Authorization: Bearer` with a hashed token from **Plan → Account → Read API** (`cfa_live_…`, shown once). Do not commit that token.

## Tools

| Tool | What it does |
|---|---|
| `list_sites` | Lists the websites on the account with their site id, domain, timezone and plan |
| `get_overview` | Headline visitors, visits, pageviews, bounce rate and change versus the previous period |
| `get_breakdown` | Top pages, hostnames, custom properties, sources or referrers for a site |
| `get_live` | Active visitors and paths seen in the last 5 minutes |
| `get_events` | Custom event counts and property breakdowns |
| `get_revenue` | E-commerce and Stripe-matched revenue totals per currency, event and day |
| `get_funnels` | Conversion funnels with step visitors, period comparison and revenue attribution |
| `get_search_console` | Live Google Search Console data: top queries, SEO opportunities, branded share, clicks vs visits |
| `get_watch` | Watch uptime state, response time, TLS status and recent incidents for a site |
| `list_goals` | Conversion goals with conversion counts |
| `save_goal` | Creates or updates a conversion goal |
| `delete_goal` | Deletes a conversion goal |
| `list_segments` | Saved filter segments for a site |
| `save_segment` | Creates or updates a saved filter segment |
| `delete_segment` | Deletes a saved filter segment |
| `list_annotations` | Chart annotations for a site over a date range |
| `save_annotation` | Creates, updates or restores a chart annotation |
| `delete_annotation` | Deletes a chart annotation (it can be restored with `save_annotation`) |
| `add_website` | Adds a website by domain and returns its site id and install steps |
| `get_tracking_script` | The cookie-free script tag and plain install steps for a site |
| `get_site_access` | Site team members and ownership transfer status |

The server accepts protocol `2026-07-28` and the older handshake (`2025-11-25` back to `2024-11-05`). There is no package to run.

## Docs

- Product: https://www.cookiefreeanalytics.com
- Read API + MCP: https://www.cookiefreeanalytics.com/docs/api
- How-to: https://www.cookiefreeanalytics.com/blog/cookieless-analytics-mcp
- Privacy: https://www.cookiefreeanalytics.com/privacy
- Support: hello@cookiefreeanalytics.com

## License

MIT.
