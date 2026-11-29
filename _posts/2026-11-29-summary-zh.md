---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 124 条内容中筛选出 2 条重要资讯。

---

**AI 创作者雷达**
1. [Gmail “Send as” 功能将于 2027 年 1 月下线](#item-ai-creator-1) ⭐️ 9.0/10

**科技新闻**
1. [Google 要求 AI 代理通过 MCP 接入 Workspace，停止直接 REST API 调用](#item-tech-news-1) ⭐️ 7.0/10

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [Gmail “Send as” 功能将于 2027 年 1 月下线](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 9.0/10

Google 官方宣布，Gmail 将于 2027 年 1 月停止对第三方邮箱地址的 “Send as” 功能。届时，用户在网页端和移动端均无法再使用 Gmail 发送来自别名、非 Gmail 域名或自定义域的邮件。此变更影响所有依赖该功能的 Gmail 用户，需要自行寻找替代方案。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「为何关注」** 该功能的下线已在官方公告中明确，属于 Gmail 近期的重大产品调整，用户需在 2027 年前规划迁移路径。

**「内容切入角度」** 可做角度：对比现有的 “Send as” 替代方案（如自建 SMTP、第三方转发服务或其他邮件客户端），并提供迁移步骤与注意事项。

**「社区讨论」** 评论中多数用户表达失望并猜测 Google 此举的商业动机；也有人分享已在寻找免费 Cloudflare 转发或自托管方案的经验，讨论替代方案的可行性。

**标签**: `#Gmail`, `#Google`, `#邮件功能下线`, `#第三方邮箱`, `#用户影响`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 要求 AI 代理通过 MCP 接入 Workspace，停止直接 REST API 调用](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

Google 宣布自明年 2 月起，所有 AI 代理必须通过其 Managed Cloud Platform（MCP）服务器访问 Gmail、Docs 等 Workspace 应用，禁止直接调用 Workspace 的 REST API。此政策覆盖整个 Workspace 系列，要求开发者重新配置其 AI 集成入口。

telegram · zaihuapd · 11月29日 03:00

**「背景」** Google 的模型上下文协议（MCP）服务器是用于让 AI 代理安全访问 Workspace 的中转层，最初在开发者预览中提供。2024 年 11 月 24 日，Google 将八个 MCP 服务器正式上线并在 API 条款中加入条款，要求自 2027 年 2 月 1 日起，任何 AI 代理必须通过 MCP 访问 Gmail、Drive、Calendar 等服务，而非直接调用 REST API。

**「影响」** 开发者需要将现有的直接 REST 调用迁移到 MCP 中转，这将导致代码改动、潜在的延迟增加以及对 MCP 计费和配额的额外关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.google.com/workspace/guides/configure-mcp-servers">Configure the Google Workspace MCP servers | Google for...</a></li>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>
<li><a href="https://workspace.google.com/terms/ai-tools/">Workspace AI Tools Addendum</a></li>

</ul>
</details>

**标签**: `#Google Workspace`, `#AI agents`, `#API policy`, `#MCP integration`

---