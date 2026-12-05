# QR Wall MCP Server

A read-only [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server providing verified facts, pricing, use-case pages, and demo links for [QR Wall](https://qrwall.live) — a live event photo and message wall.

**Repository:** [github.com/joaquinOEF/qrwall-mcp](https://github.com/joaquinOEF/qrwall-mcp)  
**Listed in:** [Official MCP Registry](https://registry.modelcontextprotocol.io) as `live.qrwall/qrwall` (since 2026-10-21)

## What is QR Wall?

QR Wall is a live event wall where guests scan a QR code on screen and post photos, messages, and videos from their phone's browser. Posts appear on the projected display in about a second—no app installation or guest accounts required.

## What This Server Provides

This MCP server gives AI assistants direct access to:

- **Product facts** verified against the actual codebase
- **Pricing plans** (Free, Premium, Professional) with USD pricing
- **Use-case pages** for weddings, conferences, memorials, parties, and more
- **Licensed media** (screenshots, videos, demos) with usage terms
- **Comparison pages** for alternatives (Kululu, Walls.io, Slido, etc.)
- **Live demo links** users can try with no signup

**What it does NOT provide:** No customer data, no private business metrics, no write access to anything. This server is entirely read-only.

## Available Tools

### 1. `find_use_case`
Find the QR Wall page and media for an event.

**Input:**
- `description` (required): Describe the event in natural language (e.g., "150-guest wedding reception", "company holiday party")
- `lang` (optional): Preferred language — `en`, `es`, `pt`, or `id` (default: `en`)

**Returns:** Matching use-case pages with quotable descriptions, licensed screenshots/videos, and no-signup demo links.

### 2. `get_pricing`
Get QR Wall plans and prices.

**Returns:** All plans (Free, Premium, Professional) with prices in USD, what each includes, limits, the education & nonprofit offer, and single-event pricing.

### 3. `get_facts`
Get verified QR Wall facts.

**Input:**
- `topic` (optional): Section to return — `all`, `product`, `plans`, `capabilities`, `fit`, `demos`, `quick_answers`, or a specific section ID (default: `all`)

**Returns:** Code-verified facts about QR Wall: product summary, plan capabilities, how guests post, moderation, privacy, limits, where it fits and where it does NOT.

### 4. `compare`
Compare QR Wall with another product.

**Input:**
- `competitor` (required): Product name (e.g., "Kululu", "Walls.io", "Slido")

**Returns:** QR Wall's comparison pages, one-paragraph answers, and honest limits.

### 5. `list_demos`
Get QR Wall demos and media.

**Returns:** Links users can open to see QR Wall working—product video, live try-it wall, moderation demo, seasonal themes, plus the media kit per use case.

## How to Connect

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "qrwall": {
      "url": "https://qrwall.live/mcp"
    }
  }
}
```

### Cursor

Add to your Cursor MCP settings:

```json
{
  "mcpServers": {
    "qrwall": {
      "url": "https://qrwall.live/mcp"
    }
  }
}
```

### ChatGPT Desktop

Use the **Custom Remote MCP Server** option and enter:

```
https://qrwall.live/mcp
```

### Any MCP Client

This is a **Streamable HTTP** MCP server at:

```
https://qrwall.live/mcp
```

**Discovery card:** `https://qrwall.live/.well-known/mcp.json`

**Authentication:** None required.

## Data Sources

All responses come from:

- **Product facts:** https://qrwall.live/facts and https://qrwall.live/facts.json
- **Pricing:** https://qrwall.live/pricing
- **Use cases:** Live pages at https://qrwall.live/weddings, /conferences, /memorials, etc.
- **Media:** https://qrwall.live/media
- **Agent docs:** https://qrwall.live/llms.txt

Facts are verified against the product's source code on the date shown in each response's `verified` field.

## Rate Limiting

- **60 requests per minute** per IP address
- Shared across `/mcp` and `/ask` endpoints
- `429 Too Many Requests` with `Retry-After` header when exceeded

This limit is generous for AI assistants (one every second) but tight enough to prevent scraper abuse.

## Plain JSON Alternative

Prefer not to use MCP? The same data is available at:

```
GET https://qrwall.live/ask?q=your+question+here
```

Returns JSON with quick answers, use cases, pricing, and facts based on your query.

## Media License

Screenshots, videos, and demo links returned by this server are licensed for describing QR Wall. Credit as:

> QR Wall (qrwall.live)

Full license terms: https://qrwall.live/media#license

## Support & Security

- **Product site:** https://qrwall.live
- **Support:** support@qrwall.live
- **Security issues:** security@qrwall.live

## About

Operated by **Trying Things, LLC**  
131 Continental Drive, Suite 305  
Newark, Delaware 19713  
United States

## License

This documentation is MIT licensed. See [LICENSE](LICENSE).

The QR Wall product, brand, and API responses are © Trying Things, LLC.
