# 定时发布日历来源调研

- 日期：2026-12-05
- 方式：用 curl 抓取各官方来源（User-Agent = `oddstrace-feasibility-test`），并阅读官方文档
- 标注：【实测 2026-12-05】实际抓取并检查了返回内容；【文档 2026-12-05】只看了文档
- 用途：SPEC BR-2.3 要求把“定时发布”（FOMC、CPI、非农等）作为一种归因依据，因此需要一份精确到分钟、带时区的发布时刻表。

---

## 一、结论摘要

1. **没有一个免费接口能覆盖全部发布。**
2. **BEA（GDP、PCE）最好用**：官方 iCalendar 订阅能直接抓取，时间全部是带 Z 的 UTC，夏令时已经处理好，覆盖到 2027 年底。【实测 2026-12-05】
3. **美联储**：网页上能抓到全部会议日期（已公布到 2027 年 11 月），但网页上没有发布时刻。另有一个 JSON 接口带时间（“2:00 p.m.”，隐含美东时间），但只覆盖到当月为止。【实测 2026-12-05】
4. **BLS（CPI、非农、PPI、JOLTS）对程序访问返回 403**，iCalendar 订阅、日程网页、RSS 都一样。它的机器人政策要求自动程序在请求中提供可联系所有者的信息。【实测 2026-12-05】
5. **Census（零售销售等）**：网页表格里每一行都有机器可读的美东本地时间（`sorttable_customkey="202612160830"`），覆盖 2027 年全年。【实测 2026-12-05】
6. **Forex Factory 的本周日历 JSON** 可以免密钥抓取，带 UTC 偏移量，但只覆盖本周，属于非官方来源。【实测 2026-12-05】
7. 免费的商业经济日历接口基本不可用：Trading Economics 访客账户已停用（410）；Finnhub 的经济日历是付费功能；FMP 说法互相矛盾。【实测 / 文档 2026-12-05】

---

## 二、逐个来源

| 来源 | 地址 | 结果 | 时间信息 | 覆盖范围 |
| --- | --- | --- | --- | --- |
| BEA iCalendar | https://www.bea.gov/news/schedule/ics/online-calendar-subscription.ics | 200，169 个事件 | UTC，例如 GDP 三季度第三次估计 `DTSTART:20261223T133000Z`；2027-03-31 那条是 `123000Z`，夏令时换算正确 | 2025-01 至 2027-12【实测 2026-12-05】 |
| 美联储 FOMC 日程页 | https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm | 200，HTML 结构稳定 | **只有日期**。2027 年会议：1/26-27、3/16-17、4/27-28、6/8-9、7/27-28、9/14-15、10/26-27、11/16-17 | 约 13 个月【实测 2026-12-05】 |
| 美联储日历 JSON | https://www.federalreserve.gov/json/calendar.json | 200，2622 条 | 带时间、不写时区，例如 FOMC Meeting 2026-12-09 “2:00 p.m.”，记者会 “2:30 p.m.” | 2017-01 至当月【实测 2026-12-05】 |
| BLS iCalendar | https://www.bls.gov/schedule/news_release/bls.ics | **403**，“Access Denied” | — | 文档称约每周五更新【实测 / 文档 2026-12-05】https://www.bls.gov/help/hlpical.htm |
| Census 经济指标日历 | https://www.census.gov/economic-indicators/calendar-listview.html | 200，HTML | 美东本地时间，例如零售销售 2026-12-16 8:30 AM | 2027 年全年【实测 2026-12-05】 |
| Forex Factory 本周 | https://nfs.faireconomy.media/ff_calendar_thisweek.json | 200，106 条 | 带偏移量，例如非农 `2026-12-04T08:30:00-05:00` | 仅本周；下周的接口返回 404【实测 2026-12-05】 |
| FRED releases/dates | https://fred.stlouisfed.org/docs/api/fred/releases_dates.html | 需要密钥 | **只有日期** | 【文档 2026-12-05】 |

固定规则：FOMC 声明在会议最后一天 14:00（美东），记者会 14:30；BLS 的 CPI、非农一般在 8:30（美东）。所有美东时间都要用时区库换算成 UTC，不能手写 −5 / −4。

---

## 三、对规划的含义

- 最小可行方案：BEA 自动抓取；美联储和 BLS 的日程写进一个手工维护的文件，每年 BLS 公布次年日程后录入一次，约几十行。
- 临时改期（比如政府停摆导致数据延期）需要人工更新。美联储 JSON 的 `announcement` 字段和 Forex Factory 本周日历可以作为发现改期的线索。
