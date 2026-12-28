---
title: "AI实践16 | M5 Ultra 256GB 跑本地视频模型：能跑多快，卡在哪"
published: 2026-12-27
description: "在 Apple M5 Ultra 256GB Mac Studio 上实测 LTX-2.5 与 MiniMax H3，给出从 30 秒极速到 720p+FlashVSR 4K 超分的单帧成本、五组对比与真实边界。"
image: "./cover.png"
tags: ["AI", "AIPractice"]
category: AIPractice
draft: false
---

上一篇[《AI实践15》](https://blog.underlaminar.com/posts/aipractice15macstudio/)发完，有读者关心这台 **M5 Ultra 256GB Mac Studio** 跑本地开源视频模型行不行。

直接在同台机器上（80 核 GPU，256GB 统一内存），把 2026 年 8 月同代双强 **LTX-2.5（22B）** 和 **MiniMax H3（33B）** 完整跑完一轮，从 30 秒极速档一直测到 4K。

## 01 能不能跑，不同清晰度要花多久

<mark style="background:linear-gradient(transparent 52%, #FCE6B4 52%);color:inherit;font-weight:600;padding:0 2px;">能跑，而且延续上一篇的安静</mark>：全程 CPU 占用不到 2%，散热保持在正常温区。

| 模型与档位 | 分辨率 · 时长 | 总耗时 · 每秒视频 | 单帧 · 峰值显存 |
| :--- | :--- | :--- | :--- |
| **LTX-2.5 · 极速** | 896×512 · 5.0s | 30–34s · 6.0–6.6s/秒 | 0.25–0.28s/帧 · 52–56 GB |
| **LTX-2.5 · 720p** | 1280×704 · 5.0s | 57–67s · 11.3–13.3s/秒 | 0.47–0.55s/帧 · 74–92 GB |
| **LTX-2.5 · 1080p / 2K** | 1080p / 2K · 5.0s | 199s / 267s · 39.5 / 53.0s/秒 | 1.65 / 2.21s/帧 · 160.5 / 87.2 GB |
| **LTX-2.5 · 720p→4K（推荐）** | 3840×2160 · 5.0s | 6.6 分钟 · 78.5s/秒 | 3.32s/帧 · 89.6 GB |
| **LTX-2.5 · 原生 4K** | 3840×2176 · 2.0s | 8.0 分钟 · 234s/秒 | 9.76s/帧 · 123.3 GB |
| **MiniMax H3 · 480p** | 864×480 · 4.5s | 61–96s · 13.6–21.4s/秒 | 0.57–0.89s/帧 · 21–22 GB |
| **MiniMax H3 · 720p** | 1280×704 · 4.5s | 235–242s · 52.7–54.2s/秒 | 2.20–2.26s/帧 · 22–23 GB |
| **MiniMax H3 · 720p→4K（推荐）** | 3840×2160 · 4.5s | 8.7–8.9 分钟 · 117–119s/秒 | 4.89–4.97s/帧 · 84–92 GB |

注：两款均保留原生立体声音轨；4K 推荐路线为 720p 底片接 FlashVSR v1.1 流式超分（约 2.63–2.77s/帧）；H3 权重 144 GB 采用分阶段加载，768p 精确档需 501s（4.68s/帧）；LTX-2.5 原生 4K 分配池逼近 249 GB 上限。

日常出片看单帧成本最直观：<mark style="background:linear-gradient(transparent 52%, #FCE6B4 52%);color:inherit;font-weight:600;padding:0 2px;">LTX-2.5 极速档 30 秒就能出 5 秒带声音视频</mark>，主力 720p 约 1 分钟；MiniMax H3 在 480p 需 1 分钟出头，<span style="border-bottom:2px solid #E5352B;font-weight:600;padding-bottom:1px;">拉到 720p 升至 4 分钟左右</span>。

## 02 五组实测，效果和耗时差在哪

风格尽量拉宽，直接对照五组同题输出。

**场景 1 · 商业硬件微距（720p）**：LTX-2.5 66.7s（0.55s/帧），边缘平滑、运镜顺畅；H3 235.0s（2.20s/帧），<span style="border-bottom:2px solid #E5352B;font-weight:600;padding-bottom:1px;">高对比斜边有明显锯齿</span>。接 4K 超分后，LTX-2.5 端到端 6.6 分钟，金属边缘干净利落；H3 端到端 8.9 分钟，材质提升明显，但原片斜边已定型的锯齿无法彻底抹平。

![720p 同分辨双强横评：LTX-2.5 66.7s（0.55s/帧） vs MiniMax H3 235.0s（2.20s/帧）](./compare_v2_S1_hardware.png)

**场景 2 · 自然光人像**：LTX-2.5 720p 59.0s（0.49s/帧），逆光发丝与转身自然；H3 480p 95.6s（0.89s/帧），五官稳定、胶片质感好。

![自然光人像双强横评：LTX-2.5 720p 59.0s（0.49s/帧） vs MiniMax H3 480p 95.6s（0.89s/帧）](./compare_v2_S5_portrait.png)

**场景 3 · 手作定格动画**：LTX-2.5 720p 57.1s（0.47s/帧），大幅推镜入屋、粘土质感细腻，<mark style="background:linear-gradient(transparent 52%, #FCE6B4 52%);color:inherit;font-weight:600;padding:0 2px;">表现非常出彩</mark>；H3 480p 83.8s（0.78s/帧），美术稳健但镜头偏静。

![定格微缩动画双强横评：LTX-2.5 720p 57.1s（0.47s/帧） vs MiniMax H3 480p 83.8s（0.78s/帧）](./compare_v2_S6_stopmotion.png)

**场景 4 · 咖啡萃取音画（720p + 4K）**：LTX-2.5 59.4s（0.49s/帧）对比 H3 241.5s（2.26s/帧），两家表现都稳、均带原生立体声；H3 接 FlashVSR 4K（端到端 8.7 分钟，4.89s/帧）后<mark style="background:linear-gradient(transparent 52%, #FCE6B4 52%);color:inherit;font-weight:600;padding:0 2px;">画质跃升明显</mark>，杯壁凝露和咖啡油脂微气泡都清晰起来。

![720p 同分辨咖啡音画双强横评：LTX-2.5 59.4s（0.49s/帧） vs MiniMax H3 241.5s（2.26s/帧）](./compare_v2_S3_espresso.png)

**场景 5 · Mac Studio 实拍图生视频**：直接拿《AI实践15》桌面图做首帧。LTX-2.5 720p 67.0s（0.55s/帧）运镜明显更好，主动抬升环绕顶部 Logo；H3 480p 89.5s（0.84s/帧）首帧稳锚，表现中规中矩。

![承接《AI实践15》桌面图首帧 I2V 横评：LTX-2.5 720p 67.0s（0.55s/帧） vs MiniMax H3 480p 89.5s（0.84s/帧）](./compare_v2_S4_macstudio_i2v.png)

![LTX-2.5 场景 5 Mac Studio 主动环绕俯拍实测动图（2.63 MB）](./gif_v2_ltx25_S4_macstudio_i2v.gif)

## 03 4K 怎么跑最值，以及现在卡在哪

双模型都已经能在这台机器上跑通 4K，但路线差异很大。

LTX-2.5 开启流式低显存后，可无缝原生直出真 2K（267s，2.21s/帧），甚至跑通原生 4K（478s，9.76s/帧）。不过<span style="border-bottom:2px solid #E5352B;font-weight:600;padding-bottom:1px;">原生 4K 耗时陡增、画幅与稳定性反而不如超分路线</span>，实测更推荐**「720p 底片 + FlashVSR v1.1 4K 超分」**两阶段方案。

![FlashVSR v1.1 4K 超分画质实测（366 KB）：咖啡萃取 H3 720p→4K（8.7 分钟 / 4.89s/帧 / 83.7 GB）+ 硬件微距 LTX-2.5 720p→4K（6.6 分钟 / 3.32s/帧 / 89.6 GB）](./compare_v2_4k_flashvsr.jpg)

流式 4K 超分稳定在约 2.63–2.77s/帧，峰值活跃显存 82–92 GB（不随视频时长增长），且完整保留原生立体声音轨。按此推算，15 秒 4K 超分约 16 分钟，加上前段 720p 底片总计约 20–24 分钟。

![M5 Ultra 256GB 速度与单帧成本阶梯图](./fig-6.svg)

**256GB 掀翻的是「装得下」的天花板，真正卡住日常体验的仍是高分辨率下的时间成本。** 单帧耗时从极速档 0.25s 涨到 4K 超分的 3.3–5.0s，<span style="border-bottom:2px solid #E5352B;font-weight:600;padding-bottom:1px;">原生 4K 接近 10s</span>。现阶段这台机器跑视频，最适合**离线创意打样、实拍图微动和敏感素材本地验证**，<span style="border-bottom:2px solid #E5352B;font-weight:600;padding-bottom:1px;">还不是替代云端高并发出片的主力</span>。
