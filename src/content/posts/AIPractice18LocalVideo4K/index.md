---
title: "AI实践18 | M5 Ultra 本地 4K 视频实测：180 条成片画出的选型曲线"
published: 2026-12-29
description: "在 Apple M5 Ultra 256GB 上实测 11.4 小时、180 条真 15 秒本地 4K AI 视频（LTX-2.5 与 MiniMax H3 × 8 场景 × 21 管线），整理速度、画质与显存帕累托前沿及 3×5s 对比单镜 15s 实测数据。"
image: "./cover.png"
tags: ["AI", "AIPractice"]
category: AIPractice
draft: false
---

承接[《AI实践16》](https://blog.underlaminar.com/posts/aipractice16localvideo/)：在 Apple M5 Ultra（256 GB）上，我们围绕 **LTX-2.5** 与 **MiniMax H3** 跑了 **11.4 小时、180 条真 15 秒视频**，覆盖 8 个高难场景和 21 条管线，把本地 4K 的「速度 × 画质 × 显存」整理成一张一眼能选的帕累托前沿。

## <span style="background:#041d29;color:#59ebdc;padding:0.08em 0.55em;border-radius:1em;font-family:ui-monospace,monospace;font-size:0.85em">01</span> 为什么同样出 15 秒 4K，耗时差出近 10 倍

总耗时拆开看只有两段：**生成 15 秒底片 + 超分放大至 4K**。

- **底片端**：LTX-2.5 保留 BF16 原精度，靠官方步数蒸馏压缩到 8+3 步；MiniMax H3 用「12 步实算 7 步 + 50 层门控跳 5 层 + INT8 量化」，把算量降到 315 块、显存压到 23 GB。
- **超分端**：轻量 2×SPAN 接力只要 **33 秒**，而扩散超分 FlashVSR 要 **17 分钟**——光是后半段就差了 30 倍。

![本地 4K 视频生成的两道核心时间杠杆](./fig-1.svg)

## <span style="background:#041d29;color:#59ebdc;padding:0.08em 0.55em;border-radius:1em;font-family:ui-monospace,monospace;font-size:0.85em">02</span> 8 个工业级压力场景

不挑「糖水风景」，这次专门设计 8 个容易暴露模型短板的 3×5 秒场景：表盘微文字、亚裔口播、双手遮挡、高速滑板、细密织物防摩尔纹、暗光散景、3D 动画与商拍 I2V。

![8 个工业级压力场景](./fig-2.svg)

## <span style="background:#041d29;color:#59ebdc;padding:0.08em 0.55em;border-radius:1em;font-family:ui-monospace,monospace;font-size:0.85em">03</span> 帕累托前沿：4 档按预算直选

把 21 条路径按「15 秒总耗时 × 8 场景综合画质」画成帕累托前沿——同等时间下画质更高的方案都在绿线上，按需对号入座即可：

- **3.55 分钟 · 极速出稿**：LTX 720p + 2×SPAN（81.3 分，需 ~91 GB 显存）
- **7.56 分钟 · 小显存友好**：H3 544p（20 步）+ 2×SPAN（80.3 分，仅 **21.6 GB**）
- **12.05 分钟 · 商用甜点**：H3 720p（12 步）+ 2×SPAN（87.0 分，仅 **23.2 GB**，综合最稳）
- **28.29 分钟 · 写实上限**：H3 720p（12 步）+ FlashVSR（87.8 分，多等 16 分钟仅换 +0.8 均值）

![15 秒 4K 帕累托前沿](./fig-3.svg)

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;">
<source src="/posts/aipractice18localvideo4k/vid01_T7_3d_4quad.mp4" type="video/mp4">
</video>

## <span style="background:#041d29;color:#59ebdc;padding:0.08em 0.55em;border-radius:1em;font-family:ui-monospace,monospace;font-size:0.85em">04</span> 8 场景 4 : 4 平分秋色，按题材选模型

拆到单场景，没有全能冠军——**MiniMax H3 与 LTX-2.5 原生 1080p 正好各赢 4 场**：

- **写实人物、手部遮挡与细纹稳健**（T1/T2/T3/T5）：选 **MiniMax H3 720p**；
- **高速动态、暗光散景、3D 动画与商拍 I2V**（T4/T6/T7/T8）：**12 分钟的 LTX 原生 1080p + 2×SPAN 直接赢过 28 分钟的 FlashVSR**。

超分只需记住一条避坑：**远离 RealESRGAN-4×**（易拉出织物摩尔纹与蜡像肤质，均值倒扣 7.1 分）；FlashVSR 则只在极度讲究写实微纹理时再开。

![8 场景 4 : 4 冠军成绩单](./fig-4.svg)

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;">
<source src="/posts/aipractice18localvideo4k/vid02_T2_portrait_4quad.mp4" type="video/mp4">
</video>

## <span style="background:#041d29;color:#59ebdc;padding:0.08em 0.55em;border-radius:1em;font-family:ui-monospace,monospace;font-size:0.85em">05</span> 3×5 秒拼接 vs 单镜 15 秒一镜到底

在 T3（慢动作）和 T4（高速滑板）实测单镜 361/362 帧直出：LTX 720p 底片耗时膨胀 **1.78–1.91 倍**、峰值显存冲上 **100 GB**，而 H3 544p 显存仍稳守 **25.5 GB**。

两者本质上是不同的镜头选择：**需要连续运镜或动作不中断（尤其慢节奏稳机位），直接上单镜 15 秒就很稳**；如果是高速大动态（长镜后段更易漂移）或本来就要多机位剪辑，拆成 **3×5 秒**能省下约四成时间并降低显存门槛。

![3×5s vs 单镜 15s 性能对比](./fig-5.svg)

## 小结

本地 4K 视频不必动辄等上半小时——选对步数、分辨率和超分，**3 分半出快稿，12 分钟稳出商用 4K**，剩下的时间留给分镜和创意就够了。
