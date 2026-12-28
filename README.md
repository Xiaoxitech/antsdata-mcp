[English](README.md) | [简体中文](README.zh-CN.md)
# AntsData MCP Server

Hosted MCP server for [AntsData](https://antsdata.com) — a web scraping API for AI agents. Discover available scrapers, submit asynchronous scraping runs, and pull structured records from Amazon, TikTok, LinkedIn, YouTube, X, Google SERP and more.

- **Endpoint:** `https://api.antsdata.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** API key — `Authorization: Bearer <ANTSDATA_API_KEY>`
- **Website:** https://antsdata.com
- **API keys / console:** https://console.antsdata.com
- **Docs:** https://antsdata.com/en/blogs/antsdata-mcp-tutorial-connect-once-pull-your-first-record/

## Tools (11)

| Tool | Description |
| --- | --- |
| `list_scrapers` | List available platforms and resources (searchable, paginated). |
| `get_scraper` | Get the input schema and credit price for one platform/resource. |
| `submit_run` | Start an asynchronous scraping run; returns a run id immediately. |
| `get_run` | Poll run status and per-target progress. |
| `get_records` | Page through records from a finished run. |
| `get_account_balance` | Read account credits (free — does not consume credits). |
| `submit_unlock` | Fetch one public web page through the AntsData Web Unlocker. |
| `get_unlock` | Get the status/result of a Web Unlocker job. |
| `web_search` | Start an asynchronous web search task. |
| `get_search_run` | Get the status of a web search task. |
| `get_search_results` | Read saved results from a web search task. |

## Quick start

### Claude Code

```bash
claude mcp add --transport http antsdata https://api.antsdata.com/mcp \
  --header "Authorization: Bearer $ANTSDATA_API_KEY"
```

### Cursor

```json
{
  "mcpServers": {
    "antsdata": {
      "url": "https://api.antsdata.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ANTSDATA_API_KEY}"
      }
    }
  }
}
```

### JSON-RPC (Streamable HTTP)

```bash
curl -X POST https://api.antsdata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ANTSDATA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A typical scrape run:

1. `list_scrapers` → find a platform/resource (e.g. `amazon-scraper` / `product`)
2. `get_scraper` → read the target input schema and price
3. `submit_run` → returns `{ "id": "...", "status": "queued" }`
4. `get_run` → poll until `succeeded`
5. `get_records` → page through the results

Runs consume credits at the resource price returned by `get_scraper`. `get_account_balance` is free.

## Resources

- Website: https://antsdata.com
- MCP tutorial: https://antsdata.com/en/blogs/antsdata-mcp-tutorial-connect-once-pull-your-first-record/
- Support / contact: https://antsdata.com/en/contact-us/
- Console: https://console.antsdata.com

## License

The documentation and configuration in this repository are licensed under the MIT License — see [LICENSE](LICENSE). The AntsData hosted service and brand are governed by the terms at https://antsdata.com.
