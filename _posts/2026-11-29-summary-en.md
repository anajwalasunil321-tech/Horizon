---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 124 items, 2 important content pieces were selected

---

**AI Creator Radar**
1. [Gmail &quot;Send as&quot; feature ending January 2027](#item-ai-creator-1) ⭐️ 9.0/10

**Technology News**
1. [Google Requires AI Agents to Use MCP for Workspace Access](#item-tech-news-1) ⭐️ 7.0/10

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Gmail &quot;Send as&quot; feature ending January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 9.0/10

Google announced that the Gmail &quot;Send as&quot; feature, which lets users send email from third‑party addresses or custom domains, will be discontinued on the web and mobile apps starting January 2027. The change applies to all Gmail users who rely on aliases or non‑Gmail accounts for sending mail. Google’s official support page provides the details, and users will need to find alternative methods for sending from external addresses.

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**「Why now」** The announcement marks a significant product change that will affect millions of Gmail users, prompting them to plan migrations or adopt new tools before the 2027 deadline.

**「Content angle」** 可做角度：分析此功能下线对依赖 Gmail 发送别名的个人和企业用户的迁移路径及可选替代方案，如使用第三方邮件客户端、Cloudflare 转发或自建邮件服务器。

**「Community discussion」** 评论中多数用户表达失望并讨论替代方案，包括转向 Thunderbird、使用 Cloudflare 免费转发或自行托管；也有人质疑此举的时机与背后动机。

**Tags**: `#Gmail`, `#Google`, `#邮件功能下线`, `#第三方邮箱`, `#用户影响`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Requires AI Agents to Use MCP for Workspace Access](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

Starting in February 2027, Google will require AI agents that access Gmail, Docs and other Workspace services to route all calls through the Managed Cloud Platform \(MCP\) instead of using the public REST APIs. The rule applies to the entire Workspace suite and is mandatory for developers publishing AI‑powered integrations.

telegram · zaihuapd · Nov 29, 03:00

**「Prerequisite: Google Workspace MCP vs REST APIs」** Google Workspace traditionally lets developers call services like Gmail, Drive, and Calendar directly via REST APIs. The Model Context Protocol \(MCP\) is a newer server‑based gateway that mediates AI‑driven access to these services, providing a controlled interface for agents to discover and interact with Workspace resources. Understanding MCP’s role is essential because Google’s new policy forces AI agents to route all Workspace calls through MCP rather than using the existing REST endpoints.

**「Impact」** Developers will need to rewrite or retrofit existing AI‑agent code to use MCP endpoints, which may delay product launches and increase integration testing effort.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/workspace/guides/configure-mcp-servers">Configure the Google Workspace MCP servers | Google for...</a></li>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>
<li><a href="https://workspace.google.com/terms/ai-tools/">Workspace AI Tools Addendum</a></li>

</ul>
</details>

**Tags**: `#Google Workspace`, `#AI agents`, `#API policy`, `#MCP integration`

---