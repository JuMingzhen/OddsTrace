# 部署、国内访问、域名与 AI 额度调研

- 日期：2026-12-05（国内访问探测在 2026-12-06 06:00–06:20 UTC 进行，即美西 12-05 晚上、北京时间周日下午）
- 方式：官方文档和定价页；国内访问用 Globalping 公共探测服务实测（不登录）；Kalshi 和域名注册信息用 curl 实测
- 标注：【实测 2026-12-05】亲手调用或探测的结果；【文档 2026-12-05】官方页面；【第三方 2026-12-05】论坛、评测站或汇总站，需要再确认
- 本文只记录事实和取舍依据，选型结论见 PLAN.md

---

## 一、结论摘要

1. **Google AI Pro 不提高 Gemini API 的限额**，会员额度只在 AI Studio 网页里有效。但它附带**每月 10 美元的 Google Cloud 额度**（经 Google Developer Program premium 领取），可以支付 Gemini API（付费档）、Compute Engine、Cloud Run 等。【文档 2026-12-05】
2. **Google Cloud 永久免费的 e2-micro 虚拟机仍然有效**（只限 us-west1、us-central1、us-east1），但公网 IPv4 每小时 0.005 美元，约 3.65 美元/月，可以用上面的额度抵扣。【文档 2026-12-05】
3. **服务器必须有 IPv4**：Kalshi 两个接口域名和 github.com 都没有 IPv6 地址。【实测 2026-12-05】
4. **GitHub 学生包里能跑 7×24 服务的只剩 Heroku（每月 13 美元、24 个月、要绑卡）和 Azure for Students（100 美元、12 个月、不用绑卡）**。DigitalOcean 的学生额度已经下线；AWS 新账号 6 个月后自动关闭。【文档 2026-12-05】
5. **没有任何学生计划提供 LLM 额度**。Azure 学生订阅明确不能用 Claude。【文档 2026-12-05】
6. **国内访问**：美西 Google Cloud 6 个大陆探测点都能 ping 通（中位数约 230ms）；香港约 35ms，新加坡约 70ms，东京约 100ms。Heroku、Vercel 的默认域名在国内被 DNS 污染。【实测 2026-12-05】
7. **Gemini API 和 Claude API 都不对香港开放**，日本、新加坡可以用。【文档 2026-12-05】
8. **国内打不开**：kalshi.com、Kalshi 接口、Reuters、NYT、Google News 跳转链接；AP 能打开。【实测 2026-12-05】
9. **oddstrace.com 已被他人注册**（2025-10-10 注册，2027-10-10 到期）；oddstrace.dev / .app 在注册局查询中返回“未注册”。【实测 2026-12-05，RDAP】

---

## 二、Google AI Pro 对本项目的实际帮助

| 权益 | 能否被服务器程序使用 | 依据 |
| --- | --- | --- |
| AI Studio 里更高的每日额度 | **不能**。官方原文：“Your Google AI plan daily quota applies only within the Google AI Studio web interface.” | 【文档 2026-12-05】https://aistudio.google.com/docs/google-ai-plans |
| 每月 10 美元 Google Cloud 额度（Pro；Ultra 为 40 或 100 美元） | **能**。在 AI Studio 点“Claim monthly credits”，绑定一个结算账户。可用于“eligible Google Cloud products”，官方列出 Gemini API、Cloud Run 等。每次发放 12 个月后过期；只给主订阅人；按首次领取日每月发放 | 【文档 2026-12-05】https://developers.google.com/profile/help/benefits ；https://blog.google/innovation-and-ai/technology/developers-tools/gdp-premium-ai-pro-ultra/（2026-01-27） |
| 预付费账户的门槛 | Gemini API 付费档需先预存至少 5 美元；促销额度优先于预存余额使用 | 【文档 2026-12-05】https://aistudio.google.com/docs/billing |
| Gemini CLI / Antigravity / Jules | 面向交互式开发，没找到允许无人值守服务使用的官方条款 | 【文档 + 第三方 2026-12-05】 |

**Gemini API 免费档**：不再公布每个模型的限额（只在 AI Studio 里看），2025 年 12 月起大幅收紧（第三方报道 Flash 从每天 250 次降到 20 次）；免费档的提示和输出可能被 Google 用于改进产品；条款写明向欧洲经济区、瑞士、英国用户提供服务时只能用付费档。**结论：生产环境用付费档，由 AI Pro 额度支付。**【文档 + 第三方 2026-12-05】https://aistudio.google.com/docs/terms

**Gemini 付费价格（每百万 token，输入 / 输出）**【文档 2026-12-05】https://aistudio.google.com/docs/pricing

| 模型 | 输入 | 输出 | 备注 |
| --- | --- | --- | --- |
| Gemini 3.5 Flash-Lite | $0.30 | $2.50 | 无停用日期 |
| Gemini 3.1 Flash-Lite | $0.25 | $1.50 | 2027-05-07 停用 |
| Gemini 3.8 Flash / 3.6 Flash | $0.75（2027-01-01 起 $1.50） | $3.75（起 $7.50） | 2027 年起价格翻倍 |

输出价格包含思考 token。Batch 接口半价。

**Google 搜索接地（Grounding with Google Search）不能用作新闻源**：条款要求结果只能展示给“提交提示的那位用户”，不得缓存、转发；返回的是跳转链接和域名级标题，没有发布时间。这和“生成一次、存下来、展示给所有访客”的用法冲突。【文档 2026-12-05】

**Claude API 价格（参考）**：Claude Haiku 5.5 为 $0.10 / $0.50（每百万 token，提示不超过 10 万 token）。【文档 2026-12-05，Anthropic 官方模型价格表】

---

## 三、托管方案

### 3.1 通用方案

| 方案 | 本项目每月费用 | 会休眠或有时长限制吗 | 存储 | 关键问题 | 依据 |
| --- | --- | --- | --- | --- | --- |
| Google Cloud e2-micro（美国 3 个区） | 主机 $0；IPv4 约 $3.65 | 否 | 30GB 标准盘 | 1GB 内存；需绑卡；90 天内要把试用结算账户升级为正式 | 【文档 2026-12-05】https://docs.cloud.google.com/free/docs/free-cloud-features ；https://cloud.google.com/vpc/network-pricing |
| Oracle Always Free | $0 | 否 | 200GB | 7 天低负载会被判为闲置并回收；Arm 机型常“容量不足” | 【文档 2026-12-05】 |
| Fly.io 免费计划 | 绑卡后每月 $5 用量；512MB 机器 + 3GB 盘约 $4.1 | 否 | 卷最大 5GB | 超过 $5 整月按量计费 | 【文档 2026-12-05】https://docs.fly.io/about/pricing |
| Render | ≥ $7 | 免费网页服务 15 分钟无访问休眠；免费 Postgres 30 天过期 | — | 不可行 | 【文档 2026-12-05】 |
| Railway | 免费档卷只有 0.5GB；Hobby ≥ $5 | 免费档无定时任务 | — | 不可行 | 【文档 2026-12-05】 |
| Hetzner | 芬兰 €5.49；美国 €17.99 | 否 | 20GB | 超预算 | 【文档 2026-12-05】 |
| Cloudflare Workers + D1 | 免费档每天只能写 10 万行，不够；付费 $5 | 免费档每次 10ms CPU | D1 单库 ≤ 10GB | Python 包要编译成 WebAssembly | 【文档 2026-12-05】 |
| GitHub Actions 定时任务 | $0 | 最短 5 分钟，常延迟、可能被丢弃 | — | 不能做分钟级采集 | 【文档 2026-12-05】 |
| Neon / Supabase 免费 Postgres | $0 | Neon 计算时长不够 | 1GB / 500MB | 一年内存满 | 【文档 2026-12-05】 |

### 3.2 GitHub Student Developer Pack

【文档 2026-12-05】https://education.github.com/pack

| 权益 | 内容 | 绑卡 | 到期 |
| --- | --- | --- | --- |
| Azure for Students | $100 额度，12 个月；新客户 12 个月内 B1s、B2pts v2、B2ats v2 虚拟机各 750 小时免费 | 否 | 额度用完订阅即停用；学生身份每年重新验证。自 2025-08 起通常只允许在美国几个区部署（【第三方 2026-12-05】微软社区回复） |
| Heroku | 每月 $13，共 24 个月 | 是 | 到期后按原价扣费。Basic 容器 $7（不休眠），Postgres 1GB $5、10GB $9。Heroku 自 2026-02 起进入维护模式（https://heroku.com/blog/an-update-on-heroku） |
| DigitalOcean | **已不在学生包内**，原链接跳转到官网首页 | — | — |
| 域名 | Name.com、Namecheap（.me）、.TECH 各免费 1 年，见第五节 | — | — |
| 监控 | Sentry（学生额度，可续）、Datadog（2 年）、New Relic（学生期间免费） | — | — |

### 3.3 亚洲机房价格（满足“国内访问更快”时的备选）

| 方案 | 最便宜可用配置 | 月费 | 依据 |
| --- | --- | --- | --- |
| 腾讯云国际版轻量服务器 | 新加坡 / 东京 / 硅谷 2 核 2G 40GB | $4.20；香港 $6.00 | 【文档 2026-12-05】https://www.tencentcloud.com/document/product/1103/47794 。实名要用“注册国家签发”的证件，海外注册的中国护照持有人怎么认证需核实 |
| 阿里云国际版轻量应用服务器 | 1 核 0.5G $3.5；1 核 1G $4.5 | $3.5 起 | 【文档 2026-12-05】https://www.alibabacloud.com/product/swas/pricing |
| Vultr / Linode | 1 核 1G | $5 | 【文档 2026-12-05】 |
| Google Cloud e2-micro 亚洲区（不免费） | 2 核共享 1GB | 约 $7.1–8.6 + IPv4 $3.65 | 【第三方 2026-12-05】https://gcloud-compute.com/e2-micro.html |

---

## 四、国内访问实测（Globalping）

测量条件：6 个大陆探测点——柳州电信、广州电信、武汉联通、桂林联通、成都移动、北京移动。每个目标测一次，**不是晚高峰**。防火长城的表现随时段和运营商变化，下列数字只表示大致方向。桂林联通这个点到所有目标都在 200ms 以上，像是探测点自身线路差。

### 4.1 各机房 ping（每次 6 包）【实测 2026-12-05】

目标 IP 取自位于各云机房的 Globalping 探测点的公网 IP，代表“该机房里的一台普通虚拟机”。

| 机房 | 成功 | 延迟中位数 | 丢包 | 测量 ID |
| --- | --- | --- | --- | --- |
| 阿里云国际 香港 | 6/6 | 35ms | 全部 0% | 2dAUSzxQ9sxZa0NiY00021dM5 |
| Google Cloud 香港 | 6/6 | 35ms | 0–17% | 2hZLcghZGhdJBF3HT00021dM5 |
| Google Cloud 新加坡 | 6/6 | 70ms | 0–17% | 22688bRm8MgIy6tft00021dM5 |
| Google Cloud 东京 | 6/6 | 101ms | 0–33% | 2FCzrKY92P1UAwwt800021dM5 |
| Oracle 东京 | 6/6 | 120ms | 0–33% | 24vRLYmzfE4G13gkZ00021dM5 |
| Oracle 圣何塞 | 6/6 | 211ms | 0–17% | 2dJvFRAc0W232fasN00021dM5 |
| Vultr 东京 | 6/6 | 215ms | 0–67% | 2RBDE39Q1EQYfghv400021dM6 |
| **Google Cloud 美西 us-west1**（Standard 网络层级） | 6/6 | **230ms** | 0–17% | 21I13lIE6ijydq6Pt00021dM5 |
| Oracle 首尔 | 6/6 | 248ms | 0–83% | 2XCoBif6VVp1P2A1r00021dM5 |

Azure 虚拟机不回 ping，只用 traceroute 测到微软网络入口：日本东部 57–89ms，新加坡 88–108ms，美国西部 2 为 179–206ms。

**同一城市不同厂商差距很大**（东京：Google 101ms，Vultr 215ms），所以亚洲机器要拿到真实 IP 后再测。

### 4.2 网站和托管平台的 HTTPS 访问（HEAD 请求）【实测 2026-12-05】

| 目标 | 成功 | 总耗时中位数 | 说明 |
| --- | --- | --- | --- |
| www.baidu.com（对照） | 6/6 | 0.10s | |
| www.google.com（对照） | 0/6 | — | DNS 污染 |
| *.github.io | 6/6 | 0.66s | |
| *.fly.dev | 6/6 | 0.84s | 走美国节点 |
| Cloudflare 免费代理的自定义域名 | 5/6 | 0.8–1.9s | 走美国节点，武汉联通 TLS 超时 |
| *.pages.dev | 6/6 | 1.2s | |
| Cloud Run（*.run.app，香港区） | 6/6 | 1.26s | |
| *.netlify.app | 6/6 | 3.4s | 首字节约 3 秒 |
| *.herokuapp.com | 0/6 | — | DNS 污染 |
| *.vercel.app | 0/6 | — | DNS 污染 |
| fonts.googleapis.com | 6/6 | 0.19s | 解析到境内缓存 |

Cloudflare 的境内节点只对企业版开放，并要求 ICP 备案。免费版不会让国内访问变快，作用只是提供 HTTPS、缓存和防护。【文档 2026-12-05】https://developers.cloudflare.com/china-network/

### 4.3 内容相关【实测 2026-12-05】

- kalshi.com、Kalshi 接口域名、polymarket.com：DNS 污染（0/6）。**浏览器端不能直接请求 Kalshi，数据必须经过我们自己的服务器。**
- reuters.com、nytimes.com：DNS 污染；news.google.com：TCP 被阻断；apnews.com：能连通。
- 结论：国内访客点开新闻来源链接大多打不开，AI 解释必须写得不点链接也能看懂；不要在页面上放 Google News 跳转链接。

### 4.4 从亚洲访问 Kalshi【实测 2026-12-05】

15 个境外探测点（Google Cloud 美西 / 香港 / 东京 / 新加坡，Azure 美西 2 / 日本东部 / 东南亚，Oracle 东京 / 大阪 / 首尔 / 新加坡 / 圣何塞，AWS 香港，阿里云香港，腾讯云香港）请求 `/trade-api/v2/historical/cutoff`，全部返回 200。**Kalshi 公开行情接口不屏蔽亚洲 IP。**测量 ID：2PDUWrEY7S2Yvs2i700021dM2。

### 4.5 未测的部分

- 北京时间晚高峰（20:00–23:00）的复测；
- 腾讯云、阿里云东京 / 新加坡机器到大陆的延迟；
- Google Cloud 免费 e2-micro 默认使用 Premium 网络层级，本次测的美西机器是 Standard 层级，线路可能不同。

---

## 五、域名

【文档 2026-12-05】https://education.github.com/pack ；续费价格来自 Porkbun 官方比价页【第三方 2026-12-05】

| 来源 | 免费后缀 | 第 1 年 | 第 2 年起每年 | 能转到 Cloudflare 注册商 |
| --- | --- | --- | --- | --- |
| Name.com | .dev、.app、.live、.studio、.software 等 25 种以上，不含 .com | 免费，每人 1 个 | 转到 Cloudflare 后 .dev 约 $12.20、.app 约 $14.20 | 支持 |
| Namecheap | .me | 免费 | Namecheap $23.98；Cloudflare $16.56 | 支持 |
| .TECH | .tech | 免费 | 约 $49–60 | 支持 |
| 参考：.com（不在学生包内） | — | — | Cloudflare $11.17（Verisign 自 2026-11-01 涨价） | — |

- **oddstrace.com 已被注册**：注册商 Amazon Registrar，2025-10-10 注册，2027-10-10 到期。【实测 2026-12-05，Verisign RDAP】
- oddstrace.dev、oddstrace.app：Google 注册局 RDAP 返回 404，即未注册；是否属于高价溢价域名，要到结账时才知道。【实测 2026-12-05】
- 转到 Cloudflare 注册商：注册满 60 天才能转出；转入时付一年费用，到期日顺延一年。【文档 2026-12-05】https://developers.cloudflare.com/registrar/get-started/transfer-domain-to-cloudflare/
- 国内：没有找到 .dev、.app、.me、.tech“整个后缀被封”的可靠证据。web.dev、go.dev 被封是因为属于 Google，按域名封，不是按后缀封。未备案的域名在微信里常被拦截，这一点所有后缀都一样。【第三方 2026-12-05】
