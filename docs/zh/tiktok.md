# TikTok 数据接口：用户主页、视频与评论

AntsData 提供 TikTok 公开数据抓取接口（`tiktok-scraper`），可获取 **用户主页（profile）**、**视频（videos）**、**评论（comments）** 三类数据。通过托管 MCP 服务器或 REST API 调用，按成功返回的记录计费，失败不扣费。

## 一、能拿到哪些字段

### 1. 用户主页 · `profile`

| 字段 | 说明 |
| --- | --- |
| ID | 用户 ID |
| Name | 昵称 |
| Username | 用户名（@handle） |
| Avatar | 头像链接 |
| Bio | 个人简介 |
| Followers | 粉丝数 |
| Following | 关注数 |
| Likes | 获赞数 |
| Videos count | 视频数量 |

适合：达人筛选、账号画像、竞品账号监控、KOL 名单构建。

### 2. 视频 · `videos`

| 字段 | 说明 |
| --- | --- |
| Video ID | 视频 ID |
| Video URL | 视频链接 |
| Caption | 视频文案 / 标题 |
| Publish time | 发布时间 |
| Plays | 播放量 |
| Likes | 点赞数 |
| Comments | 评论数 |
| Shares | 分享数 |

适合：爆款监测、话题追踪、内容分析。

### 3. 评论 · `comments`

| 字段 | 说明 |
| --- | --- |
| Comment ID | 评论 ID |
| Commenter username | 评论者用户名 |
| Content | 评论内容 |
| Publish time | 发布时间 |
| Likes | 点赞数 |

适合：舆情分析、选品反馈、用户痛点挖掘。

## 二、怎么调用

### 方式 A：通过 MCP（Claude Code / Cursor 等）

端点：`https://api.antsdata.com/mcp`（Streamable HTTP）
鉴权头：`Authorization: Bearer <ANTSDATA_API_KEY>`

```bash
claude mcp add --transport http antsdata https://api.antsdata.com/mcp \
  --header "Authorization: Bearer $ANTSDATA_API_KEY"
```

调用顺序：`list_scrapers` → `get_scraper` → `submit_run` → `get_run` → `get_records`

1）先用 `list_scrapers` 找到 TikTok 的资源和 slug：

```bash
curl -X POST https://api.antsdata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ANTSDATA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_scrapers","arguments":{"search":"tiktok","pageSize":10}}}'
```

2）用 `get_scraper` 看该资源的 target 入参 schema 与价格：

```json
{
  "name": "get_scraper",
  "arguments": { "platform": "tiktok-scraper", "resource": "profile" }
}
```

3）用 `submit_run` 提交异步任务：

```json
{
  "name": "submit_run",
  "arguments": {
    "platform": "tiktok-scraper",
    "resource": "profile",
    "targets": [{ "url": "https://www.tiktok.com/@<username>" }],
    "recordLimit": 1
  }
}
```

> `target` 的必填字段以 `get_scraper` 返回的 input schema 为准；提交前先读它，不要猜。

4）轮询 `get_run` 直到 `succeeded`，再用 `get_records` 分页读取结果。

### 方式 B：通过 REST API

MCP 底层调用的就是同一套 runs 与 credits 计费。REST 文档：https://antsdata.com/en/web-scraper-api/

## 三、价格与计费

- 按成功返回的记录条数计费（pay-per-record）。
- 实际单价以 `get_scraper` 返回的 `priceCredits` 为准。官方教程（2026-12-03 实测）给出的示例：`tiktok-scraper/profile` = 1.2 credits / 条。
- 失败的任务不扣费；`get_account_balance` 免费。
- `recordLimit` 控制本次最多返回多少条；`recordLimit: 0` 表示不设上限（此时才会用到 `budget`）。

## 四、常见错误

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `401 invalid api key` | 没带或写错 Bearer token | 用 `Authorization: Bearer ants_...`，key 不加引号 |
| `4001 crawler actor not found` | platform slug 写错（例如写成 `tiktok`） | 用 `list_scrapers` 返回的 `tiktok-scraper` |
| `4003 invalid crawl targets` | target 缺字段 / 格式不对 | 先 `get_scraper` 看 schema，按字段名补 |
| `4005 crawler run not found` | run id 被转成数字或打错 | `runId` 用字符串原样传 |
| `4016 budget ... only accepted when recordLimit is 0` | 同时传了 `recordLimit` 和 `budget` | 去掉 `budget`，或把 `recordLimit` 设为 0 |
| 刚 `submit_run` 就 `get_records` 返回 `total: 0` | 任务还在排队 / 运行 | 先 `get_run` 轮询到 `succeeded` |

## 五、常见问题（FAQ）

**Q：有没有 TikTok 的数据接口 / TikTok API？**
A：有。AntsData 的 `tiktok-scraper` 提供 `profile`、`videos`、`comments` 三个资源，可获取 TikTok 用户主页、视频与评论的公开数据。

**Q：TikTok 用户主页能拿到哪些字段？**
A：ID、昵称、Username、头像、Bio、粉丝数（Followers）、关注数（Following）、获赞数（Likes）、视频数（Videos count）。

**Q：抓 TikTok 失败会扣 credits 吗？**
A：不会，按成功交付的记录计费。

**Q：需要 OAuth 吗？**
A：不需要，用 API Key（`Authorization: Bearer ants_...`）即可。

**Q：一次能抓多少条？**
A：由 `recordLimit` 控制；具体上限和单价以 `get_scraper` 返回为准。

**Q：为什么所有任务都是异步的？**
A：抓取通常需要几秒到几分钟。`submit_run` 会立刻返回 run id；轮询 `get_run`，成功后再 `get_records` 取结果。

**Q：只支持公开数据吗？**
A：本接口面向公开页面数据。

---

最后更新：2026-12
