---
title: "AI实践15 | M5 Ultra 256GB Mac Studio 实测：算力到了，还在等什么"
published: 2026-12-27
description: "9 月下单的 M5 Ultra 256GB Mac Studio 终于到了。对比 3 月的 M4 Max，硬件和引擎都前进了一大步，接下来真正等的，是能在本地独立平滑跑起来的小模型。"
image: "./cover.png"
tags: ["AI", "AIPractice"]
category: "AIPractice"
draft: false
---

## 01 开箱：等了三个月

今年 3 月写[《深潜1 | Mac本地部署LLM》](https://blog.underlaminar.com/posts/deepdive01maclocalllm/)时，我还在用 M4 Max 128GB 试水本地模型，开头顺手提过一句期待 M5 Ultra 的 Mac Studio。5 月在[《深潜3》](https://blog.underlaminar.com/posts/deepdive03maclocalagent/)里，又靠早期的 oMLX 把本地模型第一次接进了 Claude Code。

9 月下单，等了三个月，这台 **Mac Studio（Apple M5 Ultra，80 核 GPU，256GB 统一内存，4TB SSD）** 终于到了。

![](./fig-1.svg)

<span style="border-bottom:2px solid #0B8A6A;padding-bottom:1px;color:#141C1A;font-weight:700;">上桌后的第一感受是安静</span>。GPU 满载压测时，CPU 占用只有 3%–7%，散热全程保持在正常温区，放在桌面几乎听不到动静。

## 02 从 M4 Max 到 M5 Ultra：硬件与引擎的两层变化

把 3 月和 5 月在 M4 Max 128GB 上测过的数据，和现在 M5 Ultra 256GB（`oMLX 0.8.9`）按不同并发度对照着看，变化比较明显：

| 档位 · 并发 | M4 Max（3月/5月） | M5 Ultra 裸跑 | M5 Ultra 调优 |
| :--- | :--- | :--- | :--- |
| **27B · 1并发** | 3月：207 / 28 | 2.1K / 52 | 2.8K / 123–154 |
| **27B · 4并发** | — | 171 | 261 |
| **35B · 1并发** | 5月：1.3K / 115 | 11.3K / 173 | 12.6K / 158–358\* |
| **35B · 8并发** | 5月：337（6.1s） | 666（1.1s） | — |
| **百B · 1并发** | 3月：317 / 54 | 4.8K / 70–79 | 4.96K / 70–79 |

注：单并发格式为 PP / TG（tok/s），多并发为聚合 TG，8 并发括号内为平均 TTFT；3 月为 mlx-lm（35B 1 并发 784 / 111），5 月为 oMLX 0.3.9，12 月为 oMLX 0.8.9；百 B 档为同档位不同代模型参考（3 月 122B-A10B，12 月 88GB Flash-Next，4 并发 184）；\*35B 在 32K 代码续写单并发峰值 539.8，日常对话大多在 160–240。

这九个月的提升拆开看是两块：

* **硬件换代**：M5 Ultra 80 核 GPU、原生 INT8 算力与更高内存带宽，不开任何软件加速，<strong style="background-color:#E3F5EE;color:#0F2922;padding:1px 5px;border-radius:3px;font-weight:700;">裸解码速度就达到 M4 Max 的 1.6×–1.8×</strong>。
* **引擎升级**：oMLX 补上了 M5 原生 INT8 预填充、DFlash2 投机解码、连续批处理和 **Paged SSD Prefix Cache**。喂一段 15K 代码库上下文，<strong style="background-color:#E3F5EE;color:#0F2922;padding:1px 5px;border-radius:3px;font-weight:700;">冷启动首字 4.2 秒，热内存命中和重载后从 SSD 恢复都只要 <strong>0.2 秒</strong></strong>。<span style="border-bottom:2px solid #0B8A6A;padding-bottom:1px;color:#141C1A;font-weight:700;">3 月卡住本地 Agent 的 KV Cache 问题，基本算解决</span>。

![](./fig-2.svg)

## 03 通用与专用：oMLX 和 Splash 的分工

把 oMLX 按社区高分配置调好之后，我顺手测了另一个苹果芯片引擎 **Splash 1.9.2（`incoai/splash`）**。

两者的定位不一样。<span style="border-bottom:2px solid #0B8A6A;padding-bottom:1px;color:#141C1A;font-weight:700;">oMLX 是<strong>通用底座</strong></span>，通吃主流 MLX 和异构量化权重；<span style="border-bottom:2px solid #0B8A6A;padding-bottom:1px;color:#141C1A;font-weight:700;">Splash 走<strong>专用路线</strong></span>，只挑约 8 个常用模型家族，逐个手写 Metal 4 内核，启动时自动校准 GPU 与神经网络引擎分工。

用同一份本地权重、对齐 INT8 精度同台测下来，差异很清楚：

| 对比项 | oMLX 0.8.9（调优） | Splash 1.9.2（专用） |
| :--- | :--- | :--- |
| **模型生态** | 通用（主流 MLX / 异构量化） | 仅约 8 个模型家族 |
| **27B · 1并发** | 2.8K / 123–154 | 3.5K / 152–232（~1.4×） |
| **27B · 4并发** | 261 | 339（~1.3×） |
| **35B · 1并发** | 12.6K / 158–358（峰值 540） | 15K / 326–384（更稳） |
| **35B · 128K** | 11.8K / 137（4-bit KV 206） | 15.5K / 330（衰减更小） |
| **35B · 8并发** | 666（裸跑） | 818（PLE 常驻） |
| **协作方式** | `splash_path` 原生挂载 | 作为 oMLX 外部后端 |

注：单并发格式为 PP / TG（tok/s），多并发为聚合 TG。

![](./fig-3.svg)

专用性带来的速度优势在长上下文和高并发下很明显，但生态边界也窄。好在 oMLX 原生支持用 `splash_path` 挂载 Splash——用 <strong style="background-color:#E3F5EE;color:#0F2922;padding:1px 5px;border-radius:3px;font-weight:700;">oMLX 做统一底座和广度兜底，把支持的主力模型交给 Splash 跑</strong>，是目前最顺手的用法。

## 04 还在等什么

<span style="border-bottom:2px solid #0B8A6A;padding-bottom:1px;color:#141C1A;font-weight:700;">算力和引擎这一侧，其实已经够用</span>。M5 Ultra 256GB 放在桌上安静、够快，oMLX 加 Splash 也把首字延迟和吞吐压到顺手的位置。

比如上一篇聊的 **[Skydive](https://blog.underlaminar.com/posts/aipractice14skydivemeeting/)**，最近我们就在会议室用它不碰键盘开会。这类直接看屏、控屏的桌面智能体，本来就适合跑在本地——少一层网络延迟，也少了隐私和额度顾虑。

接下来一两个月，我最期待的是<strong style="background-color:#FEF6E4;color:#6E4505;padding:1px 5px;border-radius:3px;font-weight:700;border-bottom:2px solid #C27D0E;">能在 Mac Studio 这类本地设备上独立平滑运行的小模型</strong>：体量不大，但推理和工具调用足够稳，能把 Skydive 这类本地操控和日常任务接住，不用频繁切回云端 API。

<strong style="background-color:#E3F5EE;color:#0F2922;padding:1px 5px;border-radius:3px;font-weight:700;">等这类模型出来，桌面上这台铝盒子才算真正立得住</strong>。

![](./fig-4.svg)
