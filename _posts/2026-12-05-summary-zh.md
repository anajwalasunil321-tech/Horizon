---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 143 条内容中筛选出 3 条重要资讯。

---

**AI 创作者雷达**
1. [eMudhra ECDSA 私钥 d=4 近乎泄露的安全警示](#item-ai-creator-1) ⭐️ 7.0/10

**科技新闻**
1. [Google Search 向 AI Pro/Ultra 订阅用户推送 Gemini 4 Neon 模型](#item-tech-news-1) ⭐️ 7.0/10
2. [科技巨头在国王会晤后承诺十项 AI 开发准则](#item-tech-news-2) ⭐️ 7.0/10

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [eMudhra ECDSA 私钥 d=4 近乎泄露的安全警示](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 7.0/10

2026 年 12 月 4 日，安全研究者披露 eMudhra 证书机构在生成 ECDSA 私钥时使用了极低的随机数，仅为 d=4，导致私钥几乎可以被直接推算。该漏洞表明低熵私钥在 TLS/HTTPS 场景下存在严重的泄露风险，受影响的主要是使用该 CA 颁发证书的服务器和其访问者。

hackernews · hannob · 12月4日 09:15 · [社区讨论](https://news.ycombinator.com/item?id=50758376)

**「为何值得关注」** 该披露刚刚出现，提醒业界即使是成熟的证书机构也可能因实现缺陷产生低熵密钥，需立即审视密钥生成流程。

**「内容切入角度」** 可做角度：从低熵 ECDSA 私钥的产生原因、实际危害以及防御措施（如使用合规的随机数生成器）进行深度解析。

**「社区讨论」** 评论中有人探讨是否可以大规模爬取 HTTPS 主机并尝试暴力破解，亦有读者询问为何会出现如此低的私钥值以及其背后的动机，整体呈现出对低熵密钥风险的好奇与担忧。

**标签**: `#cryptography`, `#security`, `#eMudhra`, `#TLS`, `#private-key-vulnerability`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google Search 向 AI Pro/Ultra 订阅用户推送 Gemini 4 Neon 模型](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

Google 于 12 月 4 日宣布，在搜索的 AI 模式中开始向全球 Google AI Pro 与 Ultra 订阅用户推送 Gemini 4 Neon 模型。订阅用户可在搜索界面的模型下拉菜单中选择该模型，以处理更复杂、需要多步分析的问题。此为官方发布的功能预告，尚未提供独立性能测评。

telegram · zaihuapd · 12月4日 05:52

**「Gemini 4 Neon 与 Google AI 订阅的前置概念」** Gemini 4 Neon 是 Google 在 Gemini 4 系列中推出的最新大语言模型，之前已通过 Gemini API 和 Google AI Studio 向开发者提供 Gemini 4 的其他变体。Google AI Pro 与 Ultra 订阅计划允许付费用户在搜索 AI 模式以及 Gemini 应用中选择模型，下拉菜单中即可切换到 Neon，以处理更复杂的多步推理任务。

**「影响」** AI Pro 与 Ultra 订阅用户现在可以手动切换到 Gemini 4 Neon，预计可获得更高质量的搜索答案，尤其在多步骤推理场景下。但用户需留意模型切换可能带来的配额或计费变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gemini.google/us/subscriptions/?hl=en">Google AI Pro &amp; Ultra — get access to Gemini 4 Neon &amp; more</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>

</ul>
</details>

**标签**: `#Google AI`, `#Gemini 4`, `#Search AI`, `#Large Language Models`

---

<a id="item-tech-news-2"></a>
### [科技巨头在国王会晤后承诺十项 AI 开发准则](https://news.google.com/rss/articles/CBMiW0FVX3lxTFB2cWVNQ3dKRmxHeUMyTWdkNjdlWnhUV2hEZ3NLNlEzZUNSUE9yNk54bU1XYXRFbGV4LS13UHlKMEZ5UGJfRTdIdGl4N1h6clBDaTRrWUpsZnQ3LTQ?oc=5) ⭐️ 7.0/10

在与国王会晤后，多家大型科技公司共同承诺遵守十项 AI 开发准则，旨在统一行业的安全与伦理实践。这些规则是自愿性的行业协定，而非法律强制。该承诺标志着企业在 AI 治理方面的协同努力。

google\_news · BBC · 12月4日 18:26

**「背景」** 本次协议被称为“Dumfries House 原则”，是一套以会议举办地——苏格兰杜弗里斯庄园命名的自愿性人工智能开发指南，参与公司包括英伟达、谷歌和微软等大型科技企业。此类自愿性原则延续了业界此前通过非强制性框架（如早期的 AI 伦理原则）推动人工智能负责任发展的做法。

**「影响」** 相关公司需要在内部建立审查流程，以确保其 AI 产品符合这十项准则，这可能导致研发计划的调整和额外的合规成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.co.uk/news/articles/cq4gnw481y3mo">Tech giants agree to 10 rules for AI development after ... - BBC</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#industry policy`, `#software engineering`

---