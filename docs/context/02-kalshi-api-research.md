# Kalshi 接口调研（2026 年 12 月 5 日，根据官方文档）

注意：调研时所在环境连不上 Kalshi，以下内容来自官方文档，没有实际调用过。标“待实测”的条目，规划阶段第一步要先实测。

## 结论

本项目不需要注册 Kalshi 账户，也就不需要 SSN。概率、历史曲线、交易量都在公开接口里，直接 GET 即可。

## 基础信息

- 正式环境：`https://external-api.kalshi.com/trade-api/v2`
- 也支持：`https://api.elections.kalshi.com/trade-api/v2`（名字里有 elections，但包含所有市场）
- 层级：系列（series）→ 事件（event）→ 市场（market）。一个事件可以有很多个市场，比如“2028 年民主党提名人”有 47 个市场，每个候选人一个。
- 分类挂在系列上，一个系列可以有多个分类。

## 能拿到什么

| 数据 | 接口 | 要不要登录 |
| --- | --- | --- |
| 系列列表 | `GET /series` | 不需要 |
| 单个系列 | `GET /series/{series_ticker}` | 不需要 |
| 事件 | `GET /events`、`GET /events/{event_ticker}` | 不需要 |
| 市场（当前价格、买卖价、交易量） | `GET /markets`，可按 series_ticker、status 筛选 | 不需要 |
| 订单簿 | `GET /markets/{ticker}/orderbook` | 不需要 |
| 单个市场 K 线 | `GET /series/{series_ticker}/markets/{ticker}/candlesticks` | 官方示例不带认证（待实测） |
| 批量 K 线 | `GET /markets/candlesticks` | 待实测 |
| 事件 K 线 | `GET /series/{series_ticker}/events/{ticker}/candlesticks` | 待实测 |
| 历史截止时间 | `GET /historical/cutoff` | 不需要 |
| 已归档市场的 K 线 | `GET /historical/markets/{ticker}/candlesticks` | 官方示例不带认证（待实测） |
| 成交记录 | `GET /markets/trades` | 待实测 |
| 分类与标签对照 | `GET /search/tags_by_categories` | 待实测 |
| 实时推送 | WebSocket | 需要登录 |

### `GET /series` 参数和字段

- 参数：`category`（精确匹配，区分大小写）、`tags`、`include_volume`（返回系列总交易量）、`min_updated_ts`（适合增量轮询）。
- 字段：`ticker`、`title`、`frequency`、`category`（主分类）、`categories`、`tags`、`volume_fp`、`settlement_sources` 等。
- `frequency` 没有固定枚举，是给人看的字符串，例子有 weekly、daily、one-off。可以用它剔除滚动系列。

### K 线

- `period_interval`：1（1 分钟）、60（1 小时）、1440（1 天）。
- `start_ts`、`end_ts` 用秒级 Unix 时间戳，用毫秒会报 400。
- 单次请求最多 5000 个周期，超过就报 400，需要拆开请求。
- 批量接口一次最多 100 个市场，总周期数（周期数 × 市场数）不超过 10000。
- 字段：`end_period_ts`；`yes_bid`、`yes_ask` 的开高低收；`price` 的 open、low、high、close、mean、previous；`volume_fp`；`open_interest_fp`。
- 可选参数：在起点前补一根“合成 K 线”，它的开高低收为空，previous 等于之前最后一根真实 K 线的收盘价。

### 历史归档

- 结算时间早于 `/historical/cutoff` 返回的 `market_settled_ts` 的市场，以及它们的 K 线，只能通过 `/historical/...` 接口拿。
- 老的事件和系列仍然可以通过原来的接口查到。

## 频率限制

- 注册用户按令牌桶限流。基础档大约每秒 20 次读请求（每秒 200 令牌，多数请求 10 令牌）。超了返回 HTTP 429。
- 不登录的公开访问限额文档没写（待实测）。
- 估算：批量 K 线每次 100 个市场，覆盖 200 个市场每分钟只要 2 次请求，远低于上限。

## 账户和 SSN

- 账户只在三件事上需要：交易、WebSocket 实时推送、更高的接口限额。本项目都不需要。
- 帮助中心说法不一：旧页面写仅限美国居民，所有用户须提供 SSN，不接受 EIN 或 ITIN；新页面写已向部分海外地区开放。都不影响读取公开数据。
- 不需要 WebSocket 也能做到“近实时”：每分钟轮询一次，配合 1 分钟 K 线。

## 待实测清单

1. 不登录能否正常调用 `/series`、`/events`、`/markets`。
2. 单个和批量 K 线接口是否免认证。
3. 不登录时的实际频率限制，触发 429 后的表现。
4. `/search/tags_by_categories` 返回的分类准确名称。
5. `frequency` 字段实际有哪些取值。
6. 一个长期事件（比如美联储利率决议）的 K 线能回溯多久。

## 来源

- [公开数据入门](https://docs.kalshi.com/getting_started/quick_start_market_data)
- [系列列表接口](https://docs.kalshi.com/api-reference/market/get-series-list)
- [市场 K 线接口](https://docs.kalshi.com/api-reference/market/get-market-candlesticks)
- [历史数据说明](https://docs.kalshi.com/getting_started/historical_data)
- [频率限制](https://docs.kalshi.com/getting_started/rate_limits)
- [完整文档索引（适合给 AI 读）](https://docs.kalshi.com/llms.txt)
- [开户与 SSN 说明](https://help.kalshi.com/faq/how-do-i-open-an-account)
