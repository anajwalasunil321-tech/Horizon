---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 143 items, 5 important content pieces were selected

---

**AI Creator Radar**
1. [Cloudflare Opens Clairic Extraction Models for Local Deployment](#item-ai-creator-1) ⭐️ 8.0/10
2. [DoorDash reduced LLM search costs by 98% without losing accuracy](#item-ai-creator-2) ⭐️ 8.0/10
3. [We Must Pace the Frontier, Part 2 – Key Points](#item-ai-creator-3) ⭐️ 7.0/10

**Technology News**
1. [MediaTek, Marvell and Broadcom develop custom HBM base chips for ASIC storage](#item-tech-news-1) ⭐️ 7.0/10

**Financial News**
1. [China limits exports of advanced humanoid robots](#item-finance-news-1) ⭐️ 7.0/10

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Cloudflare Opens Clairic Extraction Models for Local Deployment](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare announced that the Clairic System One extraction models are now available as open‑weight weights under the Apache License. The models can be downloaded and run locally, enabling developers to integrate document extraction without relying on Cloudflare’s hosted service. The release includes pricing details that are higher than some competitors, and the models target OCR and structured document parsing use cases.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Why Now」** The open‑weight release removes the barrier of cloud‑only access, allowing immediate experimentation and integration in local AI pipelines.

**「Content Angle」** 可做角度：对比Clairic开源模型与主流商用OCR服务（如AWS Textract）在本地部署成本、准确率和延迟上的表现。

**「Community Discussion」** Comments note appreciation for the Apache license but raise concerns about the pricing being higher than alternatives; users report mixed performance compared to competitors and express interest in smaller model variants for lighter deployments.

**Tags**: `#Cloudflare`, `#Open-weight模型`, `#文档提取`, `#OCR`, `#AI基础设施`

---

<a id="item-ai-creator-2"></a>
### [DoorDash reduced LLM search costs by 98% without losing accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐️ 8.0/10

DoorDash published a blog post describing how it cut the cost of using large‑language‑model \(LLM\) search by 98% by caching the results of LLM‑driven retrieval. The engineering team reports that this cost reduction was achieved without a measurable drop in search accuracy. The post provides details of the caching architecture and the evaluation methodology used to compare the cached system against the original approach.

hackernews · ersinesen · Nov 30, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50703563)

**「Why now」** With LLM API fees becoming a major expense for many products, a concrete, reproducible method for dramatically lowering those costs while preserving performance is especially relevant to developers and product teams today.

**「Content angle」** 可做角度：分析 DoorDash 通过检索缓存实现 LLM 成本大幅下降的技术实现细节，并讨论其对搜索准确性的实际影响及可复现性。

**「Community discussion」** 评论中有人指出标题可能夸大了成本节省的范围，实际是缓存了 Web 搜索 API 的费用；也有用户批评 DoorDash 的搜索质量本身不佳，并对准确性评估细节提出疑问；总体上，社区对该做法的简洁性持肯定，但对效果的真实性和搜索体验仍存疑虑。

**Tags**: `#LLM成本优化`, `#检索缓存`, `#AI搜索工程案例`, `#DoorDash技术分享`, `#实用AI实践`

---

<a id="item-ai-creator-3"></a>
### [We Must Pace the Frontier, Part 2 – Key Points](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

In a blog post titled “We Must Pace the Frontier, Part 2”, Dario Amodei argues for imposing a speed limit on frontier AI research and describes concrete internal slowdown mechanisms that Anthropic has implemented. The post was published on November 30 2026 and has sparked discussion about AI safety and governance, focusing on how limiting rapid model development could mitigate existential risks.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Why Now」** The proposal arrives amid heightened industry debate over AI safety and regulatory scrutiny, making the timing relevant for ongoing policy and governance conversations.

**「Content Angle」** 可做角度：分析Anthropic内部的减速功能如何在实际研发流程中实施，并探讨此类速度限制在行业竞争与安全之间的权衡。

**「Community Discussion」** 评论中有人质疑存在风险的严肃性，也有人指出竞争压力可能阻碍自愿减速；还有用户分享了自己在公司内部加入速度限制的经验，认为这有助于提升安全性。

**Tags**: `#AI安全`, `#研发速度限制`, `#Anthropic`, `#AI治理`, `#技术政策`

---

## Technology News

<a id="item-tech-news-1"></a>
### [MediaTek, Marvell and Broadcom develop custom HBM base chips for ASIC storage](https://www.digitimes.com/news/a20261201PD203/mediatek-marvell-broadcom-asic-design.html) ⭐️ 7.0/10

MediaTek, Marvell and Broadcom are each quietly developing custom HBM base dies—the control chips at the bottom of HBM memory stacks—to enable in‑house ASIC storage architectures. The move responds to customer demand for integrated &quot;ASIC storage&quot; solutions and aims to shift storage‑controller design away from Samsung and SK Hynix. No product has been released yet; the companies are still in the development phase.

telegram · zaihuapd · Dec 1, 03:37

**「Prerequisite: HBM architecture and traditional base‑die supply」** High‑bandwidth memory \(HBM\) stacks consist of multiple DRAM dies mounted on an interposer and require a dedicated base \(logic\) die that manages the memory interface and routing. Historically this base die has been supplied by memory manufacturers such as Samsung and SK Hynix, while ASIC designers typically integrate only the compute logic and rely on external memory subsystems. The move by MediaTek, Marvell and Broadcom to develop their own custom HBM base chips therefore represents a shift from using third‑party memory‑controller dies to bringing the entire storage stack design in‑house.

**「Impact」** If the custom HBM base chips reach production, ASIC designers could offer tighter integration of memory and compute, reducing dependence on external memory vendors and potentially shortening time‑to‑market for AI accelerators and high‑performance computing chips.

**Tags**: `#hardware`, `#ASIC`, `#HBM`, `#storage`, `#chip design`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China limits exports of advanced humanoid robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China has imposed export restrictions on its most powerful humanoid robots, marking a new technology export control measure.

rss · CNBC Finance · Dec 1, 02:56

**「Context」** China has been tightening export controls on dual‑use technologies, and in late December it announced that advanced humanoid and legged robots that could be used for military purposes will require export licences, extending its broader tech‑export restriction regime.

**「Impact on robotics firms and markets」** Chinese robotics companies and foreign buyers must obtain export licences for advanced humanoid robots, prompting a share-price drop for firms such as Unitree.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>
<li><a href="https://www.bbc.com/news/articles/cm8x012rged9o">US issues rare warning over risks of doing business in China</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>
<li><a href="https://www.bbc.com/news/articles/cm8x012rged9o">US issues rare warning over risks of doing business in China</a></li>

</ul>
</details>

**Tags**: `#China`, `#Export Controls`, `#Robotics`, `#Technology Policy`

---