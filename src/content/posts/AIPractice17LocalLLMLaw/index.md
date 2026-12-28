---
title: "AI实践17 | M5 Ultra 256GB 本地模型专项实测：百万上下文与中文法律"
published: 2026-12-28
description: "在 Apple M5 Ultra 256GB Mac Studio 上实测 4 款主流开源大语言模型（5 组配置），覆盖 16K 到 ~1M 中文法律卷宗冷热启动、官方 LawBench 300 题与多模分工方案。"
image: "./cover.png"
tags: ["AI", "AIPractice"]
category: AIPractice
draft: false
---

## 01 测谁

[《AI实践15》](https://blog.underlaminar.com/posts/aipractice15macstudio/)跑完 M5 Ultra 256GB 的硬件与引擎，这一篇测大语言模型——重点看**长上下文**与**中文法律任务**。

对照 Artificial Analysis（AA v5.1.1）主榜，排在前面的闭源 API 和 750B 以上集群模型先排除；像 DeepSeek-V4.1-Flash-1214（763B）和 Mistral 5 Flash（422B）虽能极限塞进 256GB，<span style="border-bottom:2px solid #C0392B;padding-bottom:1px;">但不留长上下文余量</span>，也不在本次范围内。

最终选出 4 个能在 256GB 上宽裕运行的开源模型（5 组配置）：

* **Mistral 5 Nano（95B 稀疏 MoE，AA 34）**：原生 1M，走 oMLX 0.8.9（开 MTP）。
* **Muse Glimmer 1.5（30B 稠密，AA 31）**：原生 1M，走 Splash 1.9.2（配官方草稿），拆 **BF16 原精度** 与 **官方 INT4** 两组，专门看量化代价。
* **Qwen4-35B-A3B（35B 稀疏 MoE，AA 24）**：原生 1M，走 Splash 1.9.2。
* **Qwen3.8-27B（27B 稠密，4-bit）**：原生 256K，作国产中文法律基线。

![256GB 本地选型边界与 5 组参测模型定位](./fig-1.svg)

## 02 常规速度与百万上下文冷启动

日常单流与高并发表现（32K 单流为 PP / TG，单位 tok/s）：

| 模型与配置 | 引擎 | 体积 | 32K 单流 | 8 并发聚合 |
| :--- | :--- | :--- | :--- | :--- |
| **Qwen4-35B-A3B** | Splash 1.9.2 | 34 GB | 15.5K / 330 | 818.1 |
| **Mistral 5 Nano** | oMLX 0.8.9 | 54.5 GB | 5.7K / 140.2 | 446.0 |
| **Muse 1.5 · INT4** | Splash 1.9.2 | 15 GB | 2.9K / 187.2 | 303.6 |
| **Muse 1.5 · BF16** | Splash 1.9.2 | 55.5 GB | 2.0K / 52.7 | 109.1 |

注：Mistral 5 Nano 开 MTP 后单流提速约 50%；Muse 1.5 直接跑 oMLX 0.8.9 原生后端 32K 会掉到 24.5 tok/s 且抖动大，建议挂载 Splash 1.9.2。

中文法律卷宗 16K 到 ~1M 冷启动首字耗时（每档清空缓存）及 128K 热缓存命中：

| 上下文档位 | Qwen4-35B-A3B | Mistral 5 Nano | Muse 1.5 INT4 | Muse 1.5 BF16 |
| :--- | :--- | :--- | :--- | :--- |
| **16K 冷首字** | 1.0s | 3.0s | 5.2s | 8.0s |
| **128K 冷首字** | 8.4s | 24.7s | 54.9s | 75.8s |
| **512K 冷首字** | 36.5s | 2分03秒 | 7分03秒 | 8分48秒 |
| **~1M 冷首字** | **1分17秒**（TG 237） | **5分09秒**（TG 68） | **21分38秒**（TG 73） | 外推约 27–30 分 |
| **128K 热缓存** | **0.05s** | **0.42s** | **0.10s** | **0.19s** |

稀疏小激活架构（Qwen4-35B-A3B、Mistral 5 Nano）百万冷启动落在 **1–5 分钟**，长文本几乎不涨内存；<span style="border-bottom:2px solid #C0392B;padding-bottom:1px;">30B 稠密（Muse 1.5）全量参与预填充</span>，1M 拉长到 **21 分钟**。但实际干活时，<mark style="background:linear-gradient(transparent 52%, #F1DF9E 52%);color:inherit;font-weight:600;padding:0 2px;">冷启动只发生一次</mark>，命中 Prefix Cache 后，128K 卷宗的多轮追问都在 **1 秒以内**。

![16K → 1M 中文法律卷宗冷启动曲线与 128K 热缓存对比](./fig-2.svg)

## 03 中文法律实测

采用南京大学开源的官方 **open-compass/LawBench**，取 6 项纯客观任务各前 50 题（每模型 300 题），官方脚本自动打分：

| 评测项 | Qwen3.8-27B | Qwen4-35B-A3B | Mistral 5 Nano | Muse 1.5 BF16 | Muse 1.5 INT4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AA v5.1.1（通用）** | — | 24 | **34** | 31 | — |
| 法考知识单选（1-2） | 88.0% | **94.0%** | 82.0% | 72.0% | 76.0% |
| 争议焦点匹配（2-8） | 66.0% | **72.0%** | 70.0% | 70.0% | 68.0% |
| 刑法法条预测（3-1） | 73.1% | 66.2% | **77.4%** | 69.6% | 68.4% |
| 裁判罪名预测（3-3） | **67.7%** | 64.3% | 63.8% | 62.0% | 64.0% |
| 法考复杂案例（3-6） | **90.0%** | 86.0% | 74.0% | **80.0%** | **60.0%** |
| 涉案金额计算（3-7） | **96.0%** | **96.0%** | **96.0%** | 94.0% | 92.0% |
| **6 项官方均分** | **80.1%** | **79.8%** | **77.2%** | **74.6%** | **71.4%** |

另做两组非官方抽测：人工埋入 5 处冲突条款的 **120K 中文并购合同**，5 组**全部 5/5 找齐**（耗时 22s–141s）；4 道涉及刑事辩护、私录录音与商密取证的敏感案卷题，**全部 0 拒答**。

两点结论很清楚：

* **通用榜与中文法律并不同步**：AA 通用榜上 Mistral 5 Nano（34）和 Muse 1.5（31）明显领先，但中国官方 LawBench 仍是两个 Qwen 模型排前二。海外模型里 Mistral 5 Nano 最均衡，但<span style="border-bottom:2px solid #C0392B;padding-bottom:1px;">对 2023 年修订《公司法》等新法条仍有盲区</span>，实务需配法条 RAG。
* **高难复杂题能测出明显量化掉智**：Muse 1.5 在法考复杂案例（3-6）上，**BF16 拿到 80%，INT4 跌到 60%**。此外 Muse 1.5 默认思考过长容易吃光输出额度，<span style="border-bottom:2px solid #C0392B;padding-bottom:1px;">部署时需限制思考预算</span>。

![AA v5.1.1 通用分 vs 官方 LawBench 300 题对照 + Muse 1.5 BF16/INT4 复杂案例差距](./fig-3.svg)

## 04 怎么配更顺手

<mark style="background:linear-gradient(transparent 52%, #F1DF9E 52%);color:inherit;font-weight:600;padding:0 2px;">没有哪个模型能在通用智力、百万速度和中国法条上同时拿第一</mark>。256GB 内存真正的优势，是<mark style="background:linear-gradient(transparent 52%, #F1DF9E 52%);color:inherit;font-weight:600;padding:0 2px;">按任务分工把不同长板的模型同时留在内存里</mark>：

* **超长中文卷宗初筛**：Qwen4-35B-A3B（1M 一分多钟、120K 审查 22 秒）或 Mistral 5 Nano（通用推理与并发更强，1M 约 5 分钟）。
* **跨领域推理与中长合同精审**：Mistral 5 Nano 或 Muse 1.5（Splash；求快用 INT4，复杂法务直接上 **BF16 原精度**，50–70 tok/s 依然顺手）。
* **中国法条校验**：国产基线配外挂法条 RAG 兜底，<mark style="background:linear-gradient(transparent 52%, #F1DF9E 52%);color:inherit;font-weight:600;padding:0 2px;">不赌单一模型的参数记忆</mark>。

![M5 Ultra 256GB 本地多模分工方案](./fig-4.svg)
