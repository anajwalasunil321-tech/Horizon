---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 140 items, 4 important content pieces were selected

---

**AI Creator Radar**
1. [Unprivileged TCP Port Hijack Vulnerability in Linux Kernels \(CVE‑2026‑143532\)](#item-ai-creator-1) ⭐️ 8.0/10
2. [Zero‑day RCE discovered in Zoom’s custom video codec](#item-ai-creator-2) ⭐️ 8.0/10

**Technology News**
1. [Meta launches machine‑learning powered WhatsApp scam alerts](#item-tech-news-1) ⭐️ 7.0/10
2. [California AG and Senator Introduce AI Guardrails and Speed Limits Bill](#item-tech-news-2) ⭐️ 7.0/10

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Unprivileged TCP Port Hijack Vulnerability in Linux Kernels \(CVE‑2026‑143532\)](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A vulnerability \(CVE‑2026‑143532\) discovered in Linux kernels version 4.11 and later allows non‑privileged users to hijack TCP ports that are already in use. The flaw lets an attacker bind to a port that a legitimate process is listening on, effectively taking over the connection. It affects all Linux distributions that ship kernels from 4.11 onward, and exploit code and patches have been published.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Why now」** The issue was publicly disclosed on 7 December 2026, and many production systems still run unpatched kernels, making immediate remediation important.

**「Content angle」** 可做角度：对该端口劫持漏洞进行技术剖析，说明攻击原理、已公开的利用代码以及针对不同场景（如跳板机、IPv6 服务）的防御措施与补丁部署指南。

**「Community discussion」** 评论者普遍认为该漏洞在共享系统（如 bastion）上风险较大，建议通过更新内核、使用 auditd 规则或 SELinux 对网络端口进行标记来检测和限制利用；也有人指出 IPv6 服务可规避部分攻击，且对 &lt;1024 端口的特权检查仍然有效。

**Tags**: `#Linux内核`, `#安全漏洞`, `#TCP端口劫持`, `#系统管理员`, `#CVE-2026-143532`

---

<a id="item-ai-creator-2"></a>
### [Zero‑day RCE discovered in Zoom’s custom video codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A zero‑day remote code execution \(RCE\) vulnerability has been found in Zoom’s proprietary video codec. The flaw could allow an attacker to execute arbitrary code on a victim’s machine during a Zoom call, potentially affecting the large user base of the Zoom conferencing platform. The discovery was reported on 2026‑12‑08.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Why now」** The vulnerability is newly disclosed and targets a widely used video‑conferencing service, making it a timely security concern for both individual users and organizations that rely on Zoom for remote meetings.

**「Content angle」** Possible angle: Examine the technical details of the zero‑day RCE in Zoom’s custom video codec and discuss its implications for remote‑meeting security and corporate risk management.

**Tags**: `#Zoom`, `#零日漏洞`, `#远程代码执行`, `#视频编解码器`, `#网络安全`

---

## Technology News

<a id="item-tech-news-1"></a>
### [Meta launches machine‑learning powered WhatsApp scam alerts](https://news.google.com/rss/articles/CBMigAFBVV95cUxOOGRSejRkUGpKa0h2RlhETFQ3aFY2d2twX004aXJZX1c1dDNubE1ZMGZhSDF6aGpYck01cTRSb3ZfblVkYmlHcDRxYlNnaC1jWlZQWnpKSDhYRVNMODdxS09KQmRoYXl5Szg0WVBBR1ZoY2FfaHVPMDRpLXFrZWYzaw?oc=5) ⭐️ 7.0/10

Meta has added a new feature to WhatsApp that uses machine‑learning models to identify messages that appear to be scams and presents users with in‑app alerts. The alerts are triggered when the system flags a message as potentially fraudulent, warning the recipient before they interact with the content. The feature is being rolled out to WhatsApp users globally, though specific rollout timelines and any false‑positive handling details were not disclosed.

google\_news · CyberScoop · Dec 8, 05:04

**「Prerequisite: On‑device AI and prior beta rollout」** WhatsApp messages are protected by end‑to‑end encryption, meaning the platform cannot read content on its servers. To detect scams without breaking this privacy model, Meta previously began a limited beta of an on‑device machine‑learning model in August 2026 that runs locally on users&\#x27; phones to flag suspicious messages. The new Scam Alert feature expands that beta into a broader optional rollout.

**「Impact」** WhatsApp users will now receive real‑time warnings about suspected scam messages, which should help reduce the success rate of phishing and fraud attempts on the platform.

<details><summary>References</summary>
<ul>
<li><a href="https://cyberscoop.com/meta-whatsapp-scam-alert-on-device-machine-learning/">Meta debuts WhatsApp scam alerts, powered by machine learning</a></li>
<li><a href="https://www.techtimes.com/articles/324245/20260813/whatsapp-scam-alert-device-ai-proves-safety-needs-no-server-backdoor.htm">WhatsApp Scam Alert: On-Device AI Proves Safety Needs No ...</a></li>

</ul>
</details>

**Tags**: `#WhatsApp`, `#Machine Learning`, `#Security`, `#Meta`

---

<a id="item-tech-news-2"></a>
### [California AG and Senator Introduce AI Guardrails and Speed Limits Bill](https://news.google.com/rss/articles/CBMipwFBVV95cUxPeXNibW0taXpQQWZXRENEV0FqNjc4NlVWdGhWeTZsaHhnem9FTlNvRDRDQzhWQzR4VW1Bakl1NkNCcTBPQmRXTW9aaUExZnM1LTJaWHlLUFpTM0hqMjZLeDc4YTFfYXo0MlJXTWlBdy1oLWgwY0hRZ2ZCQ1V3RldfYl9yZndUNGhLLWI2cWVzMnFaNk5ack9kVC1mOUxBZ05rRUZGLXphNA?oc=5) ⭐️ 7.0/10

California Attorney General Rob Bonta and State Senator Dave Min have introduced legislation that would require AI developers and providers operating in the state to implement specific safety guardrails and impose &quot;speed limits&quot; on AI system operation. The proposal is a bill, not yet law, and targets any AI applications deployed or offered to California users, mandating new compliance requirements if enacted.

google\_news · CBS News · Dec 7, 21:35

**「Background」** The legislation draws on growing policy concerns that AI models can be iterated extremely quickly—developers can take a newly released model and use it to train the next generation within days, a process known as recursive self‑improvement. To curb this rapid escalation, the bill proposes a mandatory &quot;speed‑limit&quot; waiting period before a newer model may be employed as training data for subsequent models, a safeguard that has been discussed in prior AI‑governance proposals.

**「Impact」** If the bill passes, AI companies and developers with products in California will need to redesign or configure their systems to meet the mandated safeguards and speed limits, potentially incurring development costs and altering deployment timelines.

<details><summary>References</summary>
<ul>
<li>California AG, state senator, introduce bill to strengthen AI guardrails, enact &quot;speed limits&quot; – KION Central Coast</li>

</ul>
</details>

**Tags**: `#AI policy`, `#Regulation`, `#Technology industry`

---