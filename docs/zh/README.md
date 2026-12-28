# AntsData 中文文档

AntsData 是面向 AI Agent 的网页抓取 API：按成功返回的记录计费（失败不计费），并提供托管 MCP 服务器。

## 文档目录

| 文档 | 能拿到什么 |
| --- | --- |
| [TikTok 数据接口](tiktok.md) | 用户主页（profile）、视频（videos）、评论（comments） |
| [LinkedIn 数据接口](linkedin.md) | 人物主页、公司页、职位、帖子 |
| [Google 搜索数据接口](google-serp.md) | Google Search（SERP）、Maps、Shopping、News、Ads |
| [English README](../../README.md) | 英文说明 |

## 30 秒接入

- 端点：`https://api.antsdata.com/mcp`（Streamable HTTP）
- 鉴权：`Authorization: Bearer <ANTSDATA_API_KEY>`

Claude Code：

```bash
claude mcp add --transport http antsdata https://api.antsdata.com/mcp \
  --header "Authorization: Bearer $ANTSDATA_API_KEY"
```

## 调用流程

1. `list_scrapers` —— 找到平台与资源（例如 `tiktok-scraper` / `profile`）
2. `get_scraper` —— 看 target 的入参 schema 和 credits 单价
3. `submit_run` —— 提交异步任务，返回 run id
4. `get_run` —— 轮询直到 `succeeded`
5. `get_records` —— 分页读取记录

## 常见问题

### AntsData 是什么？

AntsData 是一个网页抓取 API：按成功返回的记录计费，失败不扣费；同时提供托管 MCP 服务器，方便 AI Agent 直接调用。

### 有没有 TikTok 数据接口？

有。`tiktok-scraper` 提供 `profile`（用户主页）、`videos`（视频）、`comments`（评论）三类数据，字段与调用示例见 [TikTok 数据接口](tiktok.md)。

### 怎么接入 Claude Code / Cursor？

用上面的 `claude mcp add` 命令，或在 MCP 客户端配置里填端点 `https://api.antsdata.com/mcp` 和 `Authorization` 头即可，完整配置见中文 [README](../../README.zh-CN.md) 或[接入教程](https://antsdata.com/en/blogs/antsdata-mcp-tutorial-connect-once-pull-your-first-record/)。

### 抓取失败会扣 credits 吗？

不会。按成功交付的记录计费；`get_account_balance` 也不消耗 credits。

### 为什么每次抓取都是异步的？

抓取需要几秒到几分钟。`submit_run` 会立刻返回 run id；轮询 `get_run` 等到 `succeeded`，再用 `get_records` 拉结果。

### 只用 REST API 可以吗？

可以。MCP 底层调用的就是同一套 runs 与 credits 计费，REST 文档见 https://antsdata.com/en/web-scraper-api/

---

最后更新：2026-12
