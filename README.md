# cloudflare-radar-outages — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://blog.cloudflare.com/rss/` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/cloudflare-radar-outages
- **Apify Actor ID:** `furkan_orbeyi/cloudflare-radar-outages`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-cloudflare-radar-outages": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/cloudflare-radar-outages"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Post-quantum cryptography is still safe",
  "link": "https://blog.cloudflare.com/pq-is-still-safe/",
  "updated": "Tue, 01 Dec 2026 01:04:14 GMT",
  "summary": "Anthropic published new math on the lattice problems behind post-quantum cryptography. The attacks need quantum computers that don't exist, and runtimes longer than the life of the galaxy. Your encrypted data and Internet connections are still safe. Here's what the research shows.",
  "_sourceUrl": "https://blog.cloudflare.com/rss/",
  "_extractedAt": "2026-12-01T12:47:28.852Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~cloudflare-radar-outages/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
