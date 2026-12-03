---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 139 items, 4 important content pieces were selected

---

**AI Creator Radar**
1. [Prelude 9B open European model](#item-ai-creator-1) ⭐️ 8.0/10
2. [Post-quantum key exchange in Tailscale v1.106](#item-ai-creator-2) ⭐️ 8.0/10

**Technology News**
1. [AWS advises developers to avoid cutting‑edge AI models to curb costs](#item-tech-news-1) ⭐️ 7.0/10
2. [Salesforce launches new AI agent infrastructure capabilities](#item-tech-news-2) ⭐️ 7.0/10

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Europe has released the Prelude 9B model, a fully open‑source large language model with 9 billion parameters. The release includes the model weights, training data, configuration files, code, W&amp;B training logs and evaluation results, all under the Apache 2.0 license. It is described as the first complete open‑source 9B‑parameter model originating from Europe, aiming to support AI technological sovereignty for EU developers and the broader open‑source community.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Why now」** The announcement arrives in December 2026, marking the first time Europe has made a full‑stack 9B‑parameter model publicly available, which signals a concrete step toward AI self‑reliance.

**「Content angle」** 可做角度：分析 Prelude 9B 开源全套资源对欧洲 AI 生态系统和技术主权的潜在影响。

**「Community discussion」** 评论者普遍对完全开源表示赞赏，强调模型、数据和训练日志的透明度；也有声音对其实际影响持怀疑，担心项目动机可能与获取欧盟资金有关，并期待后续更大规模模型（如 32 B）的发布。

**Tags**: `#open-source-LLM`, `#European-AI`, `#model-release`, `#AI-sovereignty`, `#machine-learning`

---

<a id="item-ai-creator-2"></a>
### [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 1.106 adds a post‑quantum key‑exchange mechanism that generates quantum‑resistant session keys while preserving the existing WireGuard security properties. The change is documented in the official Tailscale blog and applies to VPN and mesh‑network users of the service.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Why now」** The release introduces concrete post‑quantum cryptography to a widely deployed VPN product at a time when quantum‑resistance is becoming a practical concern for network security.

**「Content angle」** 可做角度：解析 Tailscale 新增的后量子密钥交换机制对现有 WireGuard 安全模型的影响及其在实际部署中的权衡。

**「Community discussion」** 评论中有人赞赏其速度和易用性，也有人指出该机制仅提供临时密钥的量子抗性，仍可能在完整握手层面缺乏全面防 MITM 的保障，暗示行业仍在适应去曲线认证的过渡期。

**Tags**: `#post‑quantum‑cryptography`, `#Tailscale`, `#WireGuard`, `#VPN‑security`, `#network‑infrastructure`

---

## Technology News

<a id="item-tech-news-1"></a>
### [AWS advises developers to avoid cutting‑edge AI models to curb costs](https://news.google.com/rss/articles/CBMiowFBVV95cUxOeHUzazJYaTdfanhtc29oQkI2V0k5dTVuR0c4d2NaT1d0RHM5QnF3czN6TzBxdHlFdFBjUzlicWppM3pwek9sNTdBZkt6NlRQdFc0dWJNeUx2bW1BN0VCYmlJRThncTZVSUstYWZxallTOFU3WDlQakFueEhwbjZNcEotYVJ5eFV0ZkU3a3gzR2pqSXMzN2JSM1RxVjJzaHgtb2tB?oc=5) ⭐️ 7.0/10

AWS is urging developers building AI workloads on its cloud to rein in spending by steering clear of the newest, most expensive model versions. Instead, it recommends using older or lower‑priced alternatives and applying existing cost‑management features. The guidance targets customers who need to balance performance with budget constraints.

google\_news · Computerworld · Dec 3, 14:29

**「AWS AI service pricing basics」** AWS provides a range of AI services such as Bedrock and SageMaker whose costs are tied to the compute and inference usage of each model. Newer, larger foundation models typically consume more GPU time and memory, leading to higher per‑token or per‑hour rates compared with earlier, smaller models. Understanding this pricing structure is essential to appreciate why AWS now advises developers to avoid the most cutting‑edge models when cost is a priority.

**「Impact」** Customers that adopt the advice can shift to cheaper model tiers or optimize usage, leading to noticeably lower AI‑related cloud bills without sacrificing core functionality.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/">Cloud Computing and AI Services - Amazon Web Services ( AWS )</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#AI cost management`, `#cloud computing`

---

<a id="item-tech-news-2"></a>
### [Salesforce launches new AI agent infrastructure capabilities](https://news.google.com/rss/articles/CBMiowFBVV95cUxQVERmSGNEdUVCWnV0TjN6c2x4QzlzRVlSeVBuR0s3dkVMY0lHQ0dTcU1DT0JCOUdNWUlMVUpBQUlLZ1Q2ZDlraXgwT1lWRjVkZE1waGphRDZkZjJLRk9pMTVCYkNlaTJBUWZ2RFpsbGdZTElIYWtrVU9mZThzeGpxOEw4OTh0aE5kUHhaQy1DUG5JalFmQTZSZlhzMHFlaWtKZ2s4?oc=5) ⭐️ 7.0/10

Salesforce announced that its platform now includes new AI agent infrastructure capabilities, providing additional tools for building enterprise AI applications. The features are released today and are intended for developers and customers who want to create AI‑driven automation within the Salesforce ecosystem. No specific version numbers or performance metrics were disclosed, and the capabilities are available to existing Salesforce users through the standard cloud service.

google\_news · CIO · Dec 3, 13:03

**「Prerequisite developments」** Salesforce has been expanding its AI platform throughout 2026, first unveiling a suite of AI‑related features at Dreamforce 2026, including a new CRM reasoning model and long‑horizon agents. In September 2026 the company also launched the Trusted Enterprise AI Harness, which extends Salesforce AI services to external apps such as Claude, Slack, and Microsoft Teams. These prior announcements laid the groundwork for the AI agent infrastructure now being released.

**「Impact」** Customers can begin using the new infrastructure to develop and deploy AI agents directly on Salesforce, potentially simplifying integration and reducing reliance on third‑party AI services.

<details><summary>References</summary>
<ul>
<li><a href="https://www.salesforce.com/blog/dreamforce-2026-announcements/">21 Things We Announced at Dreamforce 2026 - Salesforce</a></li>
<li><a href="https://www.salesforce.com/news/stories/enterprise-ai-harness/">Salesforce Introduces the Trusted Enterprise AI Harness</a></li>

</ul>
</details>

**Tags**: `#Salesforce`, `#AI agents`, `#cloud computing`, `#enterprise software`

---