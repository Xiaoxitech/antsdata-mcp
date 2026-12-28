# LinkedIn 数据接口：人物主页、公司页、职位、帖子

AntsData 提供 LinkedIn 公开数据抓取接口（LinkedIn Scraper），支持 **人物主页（People Profiles）**、**公司页（Company Pages）**、**职位（Jobs）**、**帖子（Posts）** 四类数据。通过托管 MCP 服务器或 REST API 调用，按成功返回的记录计费，失败不扣费。

## 一、能拿到哪些字段

### 人物主页 · People Profiles

| 字段 | 说明 |
| --- | --- |
| ID | 人物 ID |
| Name | 姓名 |
| City | 城市 |
| Country code | 国家/地区代码 |
| Position | 当前职位 |
| About | 简介 |
| Posts | 帖子 |
| Current company | 当前公司 |
| … | 以及更多字段 |

适合：B2B 线索、招聘、销售 prospecting。

### 公司页 · Company Pages

| 字段 | 说明 |
| --- | --- |
| Company ID | 公司 ID |
| Name | 公司名 |
| Industry | 行业 |
| Size | 规模 |
| About | 简介 |
| Specialties | 专长领域 |
| Posts | 帖子 |
| Employee count | 员工数 |
| … | 以及更多字段 |

### 职位 · Jobs

| 字段 | 说明 |
| --- | --- |
| Job ID | 职位 ID |
| Title | 职位名称 |
| Company | 公司 |
| Location | 地点 |
| Post date | 发布日期 |
| Description | 职位描述 |
| Seniority level | 资历级别 |
| … | 以及更多字段 |

### 帖子 · Posts

| 字段 | 说明 |
| --- | --- |
| Post ID | 帖子 ID |
| Author | 作者 |
| Content | 内容 |
| Publish time | 发布时间 |
| Likes | 点赞数 |
| Comments | 评论数 |
| Reposts | 转发数 |
| … | 以及更多字段 |

## 二、怎么调用

平台 slug 与资源名以 `list_scrapers` 的返回为准（先搜 `linkedin`）：

```bash
curl -X POST https://api.antsdata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer $ANTSDATA_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_scrapers","arguments":{"search":"linkedin","pageSize":10}}}'
```

然后按同一流程：`get_scraper` 看 target schema 和价格 → `submit_run` 提交 → `get_run` 轮询 → `get_records` 取数。

```json
{
  "name": "submit_run",
  "arguments": {
    "platform": "<list_scrapers 返回的 linkedin 平台 slug>",
    "resource": "profile",
    "targets": [{ "url": "https://www.linkedin.com/in/<profile>" }],
    "recordLimit": 1
  }
}
```

> `target` 的必填字段、资源名和单价，全部以 `get_scraper` / `list_scrapers` 的返回为准。

## 三、价格与计费

- 按成功返回的记录条数计费（pay-per-record），失败不扣费。
- 单价以 `get_scraper` 返回的 `priceCredits` 为准，可在任务提交前查询。
- `get_account_balance` 免费。

## 四、常见问题（FAQ）

**Q：有没有 LinkedIn 数据接口？**
A：有。AntsData 支持 LinkedIn 人物主页、公司页、职位和帖子四类公开数据。

**Q：能拿到 LinkedIn 人物的哪些字段？**
A：ID、姓名、城市、国家代码、职位、简介（About）、帖子、当前公司等。

**Q：LinkedIn 职位数据能用来做什么？**
A：招聘市场需求分析、竞品招聘监测、销售线索等。

**Q：需要登录 LinkedIn 账号吗？**
A：不需要。AntsData 以 API 形式提供公开页面数据。

**Q：抓取失败会扣费吗？**
A：不会，按成功交付的记录计费。

---

最后更新：2026-12
