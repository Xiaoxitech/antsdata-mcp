[English](README.md) | 简体中文

# AntsData MCP 服务器

面向 AI Agent 的托管 MCP 服务器，来自 [AntsData](https://antsdata.com) —— 一个按记录计费的网页抓取 API。可用于列出可用的抓取器（scrapers）、提交异步抓取任务，并拉取来自 Amazon、TikTok、LinkedIn、YouTube、X、Google SERP 等平台的结构化记录。

- **端点：** `https://api.antsdata.com/mcp`
- **传输方式：** Streamable HTTP
- **鉴权：** API Key —— `Authorization: Bearer <ANTSDATA_API_KEY>`
- **官网：** https://antsdata.com
- **API Key / 控制台：** https://console.antsdata.com
- **接入教程：** https://antsdata.com/en/blogs/antsdata-mcp-tutorial-connect-once-pull-your-first-record/

## 工具（11 个）

| 工具 | 说明 |
| --- | --- |
| `list_scrapers` | 列出可用的平台与资源（支持搜索、分页）。 |
| `get_scraper` | 读取单个平台/资源的入参 schema 与 credits 单价。 |
| `submit_run` | 提交一个异步抓取任务，立即返回 run id。 |
| `get_run` | 轮询任务状态与每个 target 的进度。 |
| `get_records` | 分页读取已完成任务的记录。 |
| `get_account_balance` | 查询账户 credits（免费，不消耗 credits）。 |
| `submit_unlock` | 通过 AntsData Web Unlocker 抓取单个公开网页。 |
| `get_unlock` | 查询 Web Unlocker 任务的状态/结果。 |
| `web_search` | 发起一个异步网页搜索任务。 |
| `get_search_run` | 查询网页搜索任务的状态。 |
| `get_search_results` | 读取网页搜索任务的结果。 |

## 快速开始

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

### JSON-RPC（Streamable HTTP）

```bash
curl -X POST https://api.antsdata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ANTSDATA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

一次典型的抓取流程：

1. `list_scrapers` → 找到平台/资源（例如 `tiktok-scraper` / `profile`）
2. `get_scraper` → 读取 target 入参 schema 与价格
3. `submit_run` → 返回 `{ "id": "...", "status": "queued" }`
4. `get_run` → 轮询直到 `succeeded`
5. `get_records` → 分页读取结果

任务会按 `get_scraper` 返回的资源单价消耗 credits；失败的任务不扣费。`get_account_balance` 免费。

## 中文文档

- [中文文档索引](docs/zh/README.md)
- [TikTok 数据接口：用户主页、视频、评论](docs/zh/tiktok.md)
- [LinkedIn 数据接口：人物主页、公司页、职位、帖子](docs/zh/linkedin.md)
- [Google 搜索数据接口：SERP、Maps、Shopping、News、Ads](docs/zh/google-serp.md)

## 资源

- 官网：https://antsdata.com
- MCP 教程：https://antsdata.com/en/blogs/antsdata-mcp-tutorial-connect-once-pull-your-first-record/
- 支持 / 联系：https://antsdata.com/en/contact-us/
- 控制台：https://console.antsdata.com

## 许可证

本仓库中的文档与配置以 MIT License 发布，见 [LICENSE](LICENSE)。AntsData 托管服务与品牌受 https://antsdata.com 的条款约束。
