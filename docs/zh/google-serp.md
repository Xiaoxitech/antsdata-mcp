# Google 搜索数据接口：SERP、Maps、Shopping、News、Ads

AntsData 的 `google-scraper` 提供 Google 公开搜索结果数据抓取，覆盖：**Google Search（SERP）**、**Google Maps**、**Google Shopping**、**Google News**、**Google Ads**。按成功返回的记录计费，失败不扣费。

## 一、能拿到哪些字段

### Google Search（SERP）

| 字段 | 说明 |
| --- | --- |
| Title | 搜索结果标题 |
| URL | 结果链接 |
| Snippet | 摘要 |
| Source site | 来源站点 |
| Search keyword | 搜索关键词 |

### Google Maps

| 字段 | 说明 |
| --- | --- |
| Name | 商家名称 |
| Address | 地址 |
| Phone | 电话 |
| Rating | 评分 |
| Reviews count | 评论数 |
| Hours | 营业时间 |
| Category | 分类 |

### Google Shopping

| 字段 | 说明 |
| --- | --- |
| Product name | 商品名 |
| Price | 价格 |
| Merchant | 商家 |
| Rating | 评分 |
| Reviews count | 评价数 |
| Product URL | 商品链接 |
| Image URL | 图片链接 |

### Google News

| 字段 | 说明 |
| --- | --- |
| Title | 标题 |
| Source | 来源 |
| Publish time | 发布时间 |
| Summary | 摘要 |
| Article URL | 文章链接 |
| Image URL | 图片链接 |

### Google Ads

| 字段 | 说明 |
| --- | --- |
| Ad title | 广告标题 |
| Description | 描述 |
| Target URL | 落地页链接 |
| Advertiser | 广告主 |
| Placement | 展示位置 |

## 二、怎么调用

平台 slug 与资源名以 `list_scrapers` 的返回为准（先搜 `google`）：

```bash
curl -X POST https://api.antsdata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ANTSDATA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_scrapers","arguments":{"search":"google","pageSize":10}}}'
```

然后用 `get_scraper` 看 target 入参 schema 与价格（例：`platform: google-scraper`、`resource: search`），再 `submit_run` → `get_run` → `get_records`。

```json
{
  "name": "submit_run",
  "arguments": {
    "platform": "google-scraper",
    "resource": "search",
    "targets": [{ "keyword": "<your search keyword>" }],
    "recordLimit": 10
  }
}
```

> target 的必填字段以 `get_scraper` 返回的 input schema 为准（上面只是字段名示意）。

## 三、价格与计费

- 按成功返回的记录计费（pay-per-record），失败不扣费。
- 实际单价以 `get_scraper` 返回的 `priceCredits` 为准。官方教程（2026-12-03 实测）示例：`google-scraper/search` = 1 credit / 次。
- `get_account_balance` 免费。

## 四、常见问题（FAQ）

**Q：有没有 Google SERP API / Google 搜索结果接口？**
A：有。AntsData 的 `google-scraper/search` 返回自然搜索结果的 Title、URL、Snippet、来源站点与搜索关键词。

**Q：能抓 Google Maps 商家信息吗？**
A：可以，字段包括名称、地址、电话、评分、评论数、营业时间、分类。

**Q：Google 搜索接口多少钱一次？**
A：以 `get_scraper` 实时返回的 `priceCredits` 为准；2026-12 的官方教程示例为 1 credit / 次。

**Q：抓取失败会扣 credits 吗？**
A：不会，按成功交付的记录计费。

**Q：可以按关键词批量搜索吗？**
A：可以，一次任务可以提交多个 target；具体上限以 `get_scraper` 返回为准。

---

最后更新：2026-12
