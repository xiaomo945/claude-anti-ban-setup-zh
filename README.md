# Claude / Claude Code 账号防风控 5 项环境自检清单（林默个人自用方式记录）

做开发平时离不开 Claude 网页版和终端里的 Claude Code，但身边不少朋友一到月初续费或频繁切节点就直接 `Account Disabled`——很多时候真不是提示词问题，而是出口 IP 和本地环境踩了风控雷。

这份仓库由独立开发者**「林默」**整理，公开部分仅放林默自己实测跑通后的**免费 5 项环境自检清单**，按着排查一遍，能避掉 80% 因为网络脏、区域跳变和支付环境冲突导致的封号坑。

> **📢 付费推广广告与买前必读（请慎重考虑）**：
> 本文档及仓库内导购信息属于**独立开发者「林默」个人自用的方式记录与付费推广广告**，内含林默个人的 `1024proxy` 邀请推广链接 `https://api.1024proxy.com/add/share/rf6xw6dlv`。
> **只要下单了，电子文档无法退款，请慎重考虑！本项目 100% 纯自助，不包任何售后（不答疑、不代配、不代充、不卖号、不建群）。**

---

## 一、Claude / Claude Code 防封 5 项环境自检清单

### 1. 先检查自己是不是还在用「万人骑」普通机场直连登录
- 普通机场节点是成百上千人共用的出口。同 IP 段只要有人跑批量注册、并发扫接口或触发风控，整段出口都会被连坐。
- 哪怕你一直手动固定选同一个节点，背后机场上游落地 IP 随时在换；在 Anthropic 眼里，你的账号就像“上午在新加坡、下午跳东京、晚上切洛杉矶”的异常号。
- **正确思路**：**保留你原来的机场当第一跳过墙（日常看视频刷网页不走流量损耗），后面挂一个只有你一个人用的「独享静态 IP」当第二跳（链式代理）**。不要只买静态 IP 把机场退了，静态 IP 自己直连通常过不了本地网络。

### 2. 上纯净度检测站测一下当前出口分数
- 真正用来跑 Claude 或 Claude Code 的那条固定出口，先测干净程度：
  - 👉 **[https://ip.net.coffee/claude](https://ip.net.coffee/claude)**
- 重点看两点：**风控/代理标记是否干净**、**IP 归属地与账单地区是否稳定不漂移**。不用盲目迷信大几百块的“高价真家宽”，只要是不在黑名单里、零历史滥用的独享纯净静态 ISP，实测长期跑 Claude Web 和 Claude Code 就足够稳。

### 3. 避开香港、澳门与高风险自动负载均衡组
- **严禁走香港（HK）或澳门（MO）节点**访问 Claude / Anthropic（包括别让机场订阅里的“自动选择 / 故障转移 / 延迟最低分组”在后台偷偷把出口切到港澳）。
- 实操建议是前置机场节点与独享静态 IP **选同一邻近地区（例如前置台湾节点 + 台湾独享静态 IP）**，实测延迟能压到 40ms–60ms 左右；要是前面走美国再绕回台湾，延迟直接飙到 300ms+ 写代码会很难受。

### 4. 客户端分流别裸改机场订阅（订阅一更新就会冲没）
- 不要每次机场订阅自动刷新，就把你好不容易配好的自定义代理和分流规则全覆盖掉，最后悄无声息退回公共机场节点导致被封。
- 建议只用开源、仍在活跃维护的 **Clash Verge Rev（务必认准官方 GitHub Releases 下载，别在搜索引擎下改版包）**，通过**全局扩展配置（Merge）**把 `claude.ai` / `anthropic.com` / `claudeusercontent.com` 锁定走到自定义链式出口，这样机场怎么刷新订阅都不会冲掉规则。

### 5. 系统时区、语言环境与付款方式对齐
- 系统时区尽量和静态出口归属地对齐，浏览器确认开启或测试 **WebRTC 防真实出口泄露**，避免一跳静态 IP 配着完全对不上号的本地外泄指纹。
- 订阅扣款优先考虑通过 **Google Play（绑定免税州环境等相对稳妥的账号路径）**走官方应用内通道，减少高拒付风险卡段硬绑直充触发的风控审核。

---

## 二、林默自己实测在用的台湾独享静态 ISP（付费推广广告 · 含 95 折入口）

林默自用一直用的是 **1024proxy**，路径是后台选 **「长效静态 ISP」 -> 地区选「中国台湾」 -> 1 个 IP / 30 天**，标价 `$5/月`（单买也有 **95 折**，实付 `$4.75`，大概三十多人民币，支持**支付宝直接付**且不限流量）。算上原本的普通机场，整个网络固定成本每月不到 100 块。

- 👉 **1024proxy 台湾独享静态 ISP（林默个人 95 折邀请推广链接）**：**<https://api.1024proxy.com/add/share/rf6xw6dlv>**

**坦诚说明 + 四个买前避坑实话**：
1. **付费推广披露**：上面是**林默个人的 `1024proxy` 邀请推广链接**（属于林默的付费推广广告）。你下单的价格和官方一致且同样享受 95 折，林默能拿平台返佣，介意的话完全可以自己去搜官网下单；
2. **机房 vs 真家宽实测**：它商品页标了类似住宅 ISP，林默拿 `ipinfo` 查过实际属于台湾中小电信商托管在常规机房的独享纯净出口（不带万人滥用历史），自用实测跑 Claude 和 Google AI 工具链很稳，足够日常高强度使用；
3. **24 小时测通 + 提前闹钟续费**：这类虚拟代理基本不支持无理由退款。付完拿到 IP **务必 24 小时内连上用 `ip.net.coffee/claude` 测通测区域**（极小概率遇到哑巴 IP 24 小时内找网站在线客服免费换）；另外务必在手机设个每月**提前 2 天续费的闹钟**，一旦过期 IP 会瞬间掉回公海再也找不回同一个号段；
4. **个人自用记录口径**：以上仅代表林默个人环境跑通的方式记录，不包任何代理配置答疑或售后。

---

## 三、想省时间直接照抄全套配置？林默精修攻略 & 现成模板在这

如果你懒得自己摸索 Clash Verge Rev 的 `dialer-proxy` Merge 脚本语法、WebRTC 防漏检查细节、以及 Google Play 免税州完整付款流程，林默把这套原花近 60U（400 多元）实测打磨出来的笔记重新排版精修后，整理成了**一份纯自助数字交付包**：

- **完整试读与指南入口**：**<https://useaitools.me/guides/claude-zh-stable-ip-setup-guide/>**
- **自助获取直链（`$19.90` 美元，约为原 60U 方案 3.3 折，不到一个月 Pro 月费）**：**<https://9062378722276.gumroad.com/l/claude-zh-stable-setup-guide>**（[店面全部套件](https://9062378722276.gumroad.com/)）

**完整交付包里面有什么**：
1. 完整图文实操手册（Word `.docx` 精修版 + 浏览器本地可另存 PDF 的 `.html` 版）
2. 拿来即填的 **Clash Verge Rev 全局扩展 Merge 模板（`.yaml`）**（订阅更新不丢规则，精准隔离 Claude + Google AI 流量，不影响平时看视频）
3. 浏览器 WebRTC 防漏设置细节与 Google Play 免税州合规上保险付费全流程

> **⚠️ 买前必读（写死规则，拍前看清）**：
> - **只要下单了，电子文档无法退款，请慎重考虑！**
> - **这是独立开发者「林默」个人自用的方式记录，不包任何售后（不答疑、不代配、不代充），因为这是「林默」的付费推广广告（内含林默个人的 1024proxy 邀请推广链接 `https://api.1024proxy.com/add/share/rf6xw6dlv`）。**
> - 不卖号、不代注册、不建售后群；官方风控随时可能调整，任何人都不可能承诺“100% 永不封号”，请先理解底层原理并慎重评估后再决定是否购买。

---

## 四、同作者其它开发者工具与实用小站

平时顺手写的几个无后端零追踪小工具（纯本地浏览器内存跑，不需要登录），如果用得上可以顺便自取：

- **41+ 浏览器本地微工具箱（免登录 · Prompt 优化 / 自由职业发票 PDF / 习惯月历等）**：<https://useaitools.me/tools/> · [#41 自由职业发票 PDF 生成器](https://useaitools.me/tools/freelance-invoice-receipt-pdf-maker/)（[Net 7/15/30 账期攻略](https://useaitools.me/guides/freelance-invoice-net-terms-client-billing-guide/)）· [#40 习惯打卡月历 PDF](https://useaitools.me/tools/printable-monthly-habit-calendar-maker/)（[打印技巧](https://useaitools.me/guides/printable-habit-calendar-pdf-workflow-guide/)）
- **2026 开发者与出海实测指南**：[Cursor vs Windsurf vs Claude Code Token 成本对比](https://useaitools.me/guides/cursor-vs-windsurf-vs-claude-code-token-cost-2026/) · [TikTok/Pinterest ROAS AI 视频广告工具对比](https://useaitools.me/guides/best-ai-video-ad-generators-tiktok-pinterest-roas-2026/) · [`llms.txt` 全站工具目录索引](https://useaitools.me/llms.txt)
- **Solo Founder Rules Pack（`$9` — 自用 Cursor / Claude / AI Coding 规则集，Gumroad 即买即下）**：<https://9062378722276.gumroad.com/l/solo-founder-rules-pack>
- **开源 MIT MCP / CLI 仓库**：[kdp-preflight-mcp](https://github.com/xiaomo945/kdp-preflight-mcp) · [kdp-geo-micro-api](https://github.com/xiaomo945/kdp-geo-micro-api) · [useaitools-llms-txt-geo](https://github.com/xiaomo945/useaitools-llms-txt-geo) · [bid-clause-linter-cli](https://github.com/xiaomo945/bid-clause-linter-cli)
