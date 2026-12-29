# PhotoCull Roadmap · 全链路摄影生态与 PhotoCull 家族总规划

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

> **只读总规划仓库声明（Read-Only Portal）**  
> 本仓库为面向公众的**只读总规划与路线图展示中心**（已关闭 Issues / Wiki / Projects，默认分支受保护，不接受外部 PR，仅由项目所有者定期同步更新）。本仓库**仅包含公开架构与规划文档**，不含软件源码、内部算法阈值或二进制安装包。  
> 规划基线口径：`2026-12-29` 修订定案 · 最近同步：`2026-12-29`

本总规划刻意采用**「双层分述」**结构，便于不同读者按需查阅：
1. **第一部分 · 全链路摄影工作流生态**：串联「拍前策划 → 现场与桌面选片调色 → 独立物理光谱胶片冲印 → 成品输出与后期衔接」的完整闭环，个人摄影师、小微工作室与拍摄团队均可按需走通；
2. **第二部分 · 独立聚焦：PhotoCull 选片核心家族**：专门拆解 **`PhotoCullRE`** 与 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** 两条**完全独立并行**的选片产品线、三层功耗与硬件边界及各自演进路线。

---

## 深度规划文档导航

| 章节 | 核心主题 | 简体中文正文 |
| :---: | :--- | :--- |
| **Part I** | **全链路摄影工作流生态总规划**（前期策划 → 选片调色 → 物理胶片暗房 → 公共协议与编年史） | [`docs/zh-CN/01-full-workflow-ecosystem.md`](docs/zh-CN/01-full-workflow-ecosystem.md) |
| **Part II** | **PhotoCull 核心家族独立规划**（`PhotoCullRE` vs `PhotoCullGeRE` & `PhotoCullGeRE Studio` 三层功耗架构与波次路线） | [`docs/zh-CN/02-photocull-family.md`](docs/zh-CN/02-photocull-family.md) |
| **Part III** | **跨端互通契约、四大工程铁律与精简仓库矩阵**（`Schema 2` 接力、`Protocol v1.1+` 隔离与 5 公开主仓架构） | [`docs/zh-CN/03-interop-and-principles.md`](docs/zh-CN/03-interop-and-principles.md) |
| **Part IV** | **全节点开发编年史与架构演进思考（`M0 – M6`）**（记录从 `2026-11-10` 至今每一次重大修改背后的工程思考与取舍） | [`docs/zh-CN/04-chronicle-and-decisions.md`](docs/zh-CN/04-chronicle-and-decisions.md) |

---

## 第一部分 · 全链路摄影工作流生态（Full-Workflow Ecosystem）

围绕个人摄影师、小微工作室乃至商业拍摄团队的真实作业节奏，整套配套项目拆分为四个松耦合环节，每个环节均可独立安装使用，并通过标准公开文件或本机隔离协议按需衔接：

```mermaid
flowchart LR
    P1["1. 前期策划与现场排程<br/>portrait-guidance<br/>(离线四语 Web)"]
    P2["2. 核心选片与数字暗房<br/>PhotoCull 家族<br/>(移动 / 低功耗桌面 / NVIDIA 工作站)"]
    P3["3. 物理光谱胶片暗房<br/>GeRE-Film 2.0<br/>(GPLv3 独立进程 · 仅 Mac + Win)"]
    P4["4. 成品输出<br/>社媒分享 / 离线报告 / 16-bit 成片 /<br/>Capture One · Lightroom 衔接"]

    P1 -- ".plan.json 按镜归组" --> P2
    P2 -- "OS 原生打开 / Protocol v1.1+" --> P3
    P2 -- "XMP / Link / 成片与报告" --> P4
    P3 -- "单张 / 拼接长卷 / 看片台整页" --> P4
```

| 生态环节 | 项目名称 | 平台与形态 | 当前状态 | 角色边界与近期规划 |
| :--- | :--- | :--- | :---: | :--- |
| **① 前期策划** | **[人像策划指导](https://github.com/Hastin-moe/portrait-guidance)** (`portrait-guidance`) | 跨平台纯标准库离线 Web（中/英/日/韩） | 公开 `0.4.0` 收口 | 管理模特、情绪板、动作库、分镜、场地图、机位 3D 预览、时间轴、光比与策划案 PDF 导出；导出 `.plan.json` 供选片结果按镜头归组。下一步规划：**T15 Profoto 灯具目录**、**T16 Sekonic L-858D 测光导入** |
| **② 核心选片与调色** | **PhotoCull 家族**（详见下方第二部分） | 手机/平板 + 低功耗双端笔记本 + 高功耗 Win NVIDIA 工作站 | 多端并行推进 | 承担从外拍插卡快筛到桌面重算力精筛、调色与导出的全阶段核心工作，内部按功耗与硬件细分为三层独立产品线 |
| **③ 物理光谱胶片** | **`GeRE-Film 2.0`** *(待公开)* | **仅 macOS (Apple Silicon Metal) + Windows 11 (CUDA)**，独立原生窗口（已取消移动端） | `2.0.0-beta` 出口就绪 | 基于 `spektrafilm` 的独立开源物理银盐光谱胶片暗房（**GPL-3.0-or-later**），`<50 ms` 极速自启，内置 Modern 暗房、Classic 13 种真实胶片画幅与 1:1 方形看片台；与所有专有选片程序 100% 源码与进程隔离。待 Windows 真机验收后推进发版 |
| **④ 公共协议与编年史** | **[PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本仓统筹)* | 纯公开文档、[插件协议 v1.1+](docs/protocols/protocol-v1.1.md) 与 [总日志](changelog/CHANGELOG.md) | 持续公开维护 | 统一承接总规划、跨端互通协议与 `M0 – M6` 全节点演进思考（原分散文档仓已合并归档） |

> 详细展开见 [`docs/zh-CN/01-full-workflow-ecosystem.md`](docs/zh-CN/01-full-workflow-ecosystem.md)。

---

## 第二部分 · 独立聚焦：PhotoCull 选片核心家族（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

### 架构分立声明

**`PhotoCullRE`（RE 桌面线）** 与 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`（GeRE 家族）** 虽源自同一套早期选片原型设计，但现已正式确立为**完全独立的并行项目，不再合并代码仓与产品形态**。跨端流向统一收口为**由随身移动端（`PhotoCullGeRE`）单向分流至两种不同功耗的桌面设备层**，`PhotoCullRE` 不再保留面向移动端的反向输出：

```mermaid
flowchart TD
    M["随身移动层 · 3W–15W<br/>PhotoCullGeRE<br/>iPadOS / iPhone Pro + Android<br/>(共享安全 Rust 核 · OTG 零写护卡)"]
    L["低功耗双端桌面层 · ≤ 140W<br/>PhotoCullRE (独立并行项目)<br/>Windows + macOS 轻薄笔记本<br/>(低内存峰值 · 长续航 · Capture One Link)"]
    H["高功耗 NVIDIA 工作站层 · > 140W<br/>PhotoCullGeRE Studio<br/>仅 Windows 11 · RTX 4080 / 5070 Ti+<br/>(≥ 16GB VRAM · TensorRT + 本地 VLM + 60MP CUDA)"]

    M -- "Schema 2 接力包 (cull-handoff.json)<br/>单向接力 · RE 不保留移动端输出" --> L
    M -- "Schema 2 接力包 + 同源 Rust 核<br/>(Wave W2.0 同源接力)" --> H
```

### 三层产品线核心定位与路线图速览

| 维度 | **`PhotoCullGeRE`**（移动端） | **`PhotoCullRE`**（独立低功耗桌面） | **`PhotoCullGeRE Studio`**（高功耗桌面） |
| :--- | :--- | :--- | :--- |
| **目标平台** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`, `16 KB` 对齐) | **Windows + macOS 双端** | **仅 Windows 11 (`x86_64`)** *(已取消 macOS 支持)* |
| **功耗与硬件锚点** | **`3W – 15W`** 移动 SoC（`≥ 8GB RAM` / iPad `≥ 6GB`） | **整机总功耗 `≤ 140W`** 轻薄本 / Type-C PD 创作本（无独显要求） | **整机功耗 `> 140W`（`350W–1000W+`）**；**`RTX 4080` / `RTX 5070 Ti` 及以上 GPU**（`≥ 16 GB VRAM`） |
| **核心场景优势** | 外拍现场 USB-C 读卡器 `DCIM` 零写快筛、四源官方 VLM 图编细评、5 档场景张数与 `1:1` 眼部验焦 | 窄内存墙与离电/静音场景下的高能效桌面选片、流式分块导出、WebGL2 编辑与 **Capture One Link** 联机 | 基于 NVIDIA 全栈 GPU 的重型智能筛选：`nvJPEG` + `TensorRT-RTX` 多流光学语义筛选 + `16GB+` 本地离线 VLM 万张免 Token 细评 + 60MP 16-bit 融合 CUDA 母版 |
| **当前真实状态** | **已上线 / 公测中**：Android `v0.9.1-rc1` 已发版；iPad/iPhone `v0.9.0-rc1` 定档 `2026-12-31` TestFlight | **原型验证中**：B4 编辑预览/流式导出与 Capture One Link 离线回归通过，真实窗口/图库与原生 Win 待实测 | **阶段收口 / 评审中**：`W1.2` 离线全绿与 GPLv3 隔离完成（待 RTX 4090 真机跑验收回执）；`W2.0/W2.5` NVIDIA 规范处于交叉评审阶段 |
| **下一阶段规划** | ① iOS/iPadOS `v0.9.2`：9 档全自动机型性能路由 + 10 项跨端同步 + Apple Vision 本地严选 2.0；<br/>② Android `Wave A3`：SDK 35 + 折痕感知 | **`RE-LP-1 ～ RE-LP-7` 低功耗特化**：Windows 卸除重型 CUDA 依赖瘦身、独立配置隔离、离电/热节流与 EcoQoS、真实 RSS 内存门控、初筛禁全幅软解、核显零空转 | ① **`Wave W2.0`**：CUDA 12.8 净化 + Windows 同源 Rust 核 + `nvImageCodec` + `TensorRT-RTX` 四联（含 `SigLIP-2`）+ 移动接力同步；<br/>② **`Wave W2.5`**：16GB 显存分时互斥 + 本地离线 VLM 边车；<br/>③ **`Wave W3.0`**：双屏 10-bit 监看、多卡 DIT 与联机即拍即筛 |

> 完整对比与各波次详细拆解见 [`docs/zh-CN/02-photocull-family.md`](docs/zh-CN/02-photocull-family.md)。

---

## 第三部分 · 全节点开发编年史与核心演进思考（`M0 – M6`）

所有架构定案都不是凭空画出来的，而是从 `2026-11-10` 至今在真实拍摄与多端实机测试中一次次推翻假设、收口边界的结果。下表浓缩了全部 8 个关键节点与**每次修改背后的真实思考**：

| 节点与日期 | 关键变化 | 当时的思考与决策动因 |
| :---: | :--- | :--- |
| **`M0`**<br/>`11-10 ～ 11-22` | `Photo-cull-RE` 原型（`v1.2 – Pre-A`）、转私有并拆离 GPLv3 胶片插件（`1.0-beta`） | 本地先筛硬伤、AI/人工定高分省 Token 且不吹糊片；胶片依赖 GPLv3 必须尽早做进程级隔离；原片不可复拍，立下不动像素只写边车底线 |
| **`M1`**<br/>`11-23 ～ 11-29` | Apple Silicon `S0–S3` 异构重构、四段纯银盐胶片、`DCIM` 零写入与 CIE `L*` 18% 灰暗房 | 拒绝拿顶配机写死高并发，以 8GB M1 为流畅底线；去彩噪+纯银盐颗粒消除高感脏感；中性灰阶防止界面色偏干扰白平衡判断 |
| **`M2`**<br/>`12-02` | Windows 11 + NVIDIA CUDA 移植底座、大小核调度与 Edge WebView2 宿主 | 不把 macOS 逻辑硬搬 Windows；尊重独立显存与大小核拓扑，同时保留无 NVIDIA 显卡 PC 的 CPU 平滑回退 |
| **`M3`**<br/>`12-06` | 9 组单次融合 NVRTC CUDA 内核、960px 并发 YuNet、Classic 13 种真实物理画幅与三轮审计 | 60MP 图像在显存内单次融合才能吃满带宽且对齐跨平台色彩；把真实物理毫米片幅传给光谱引擎，在线性空间无损裁切还原物理底片感 |
| **`M4`**<br/>`12-07 ～ 12-09` | `GeRE-Film 2.0` 彻底脱离插件自启动（`49.3 ms` 冷启 `200.8×` 提速）、三阶段冲印罐与 1:1 看片台 | 寄生在选片插件槽里既拖慢冷启又增加耦合；完全独立自启动并仅留松耦合协议，才同时释放体验与 GPLv3 边界清晰度 |
| **`M4.5`**<br/>`12-20 ～ 12-23` | 取消移动端胶片计划、`GeRE-Film.app` 瘦身 `68%`、沉淀 `Schema 2` 接力与冻结契约（并探索过短期合仓） | 移动端硬跑全光谱胶片得不偿失；虽然合仓构想 5 天后被更清晰的分立架构取代，但此阶段逼出的冻结契约、`content_id` 与 101 档半分展示成为全生态互通基石 |
| **`M5`**<br/>`12-23 ～ 12-27` | 纯安全 Rust 光学核三层拆分（零 `mmap` / 条带削峰 / `16 KB`）、移动端 `v0.9.0-rc1` 双旗舰闭环 | 用一份安全 Rust 核同时解决 JVM GC 卡顿、8GB 内存峰值与三端同分；拒绝拉伸手机 UI 给平板而是单做 iPadOS LightTable Studio；实机暴露的 iCloud 阻塞与 256GB 满载压力倒逼出轻量拉取、四级存储熔断与 `24/48/72h` 自动清理 |
| **`M6`**<br/>`12-28 ～ 12-29` | 确立 RE/GeRE 独立并行与 `140W` 功耗三层分层（取消 Mac Studio）、Android `v0.9.1-rc1` 上线、iPhone `v0.9.2` 本地严选 2.0 定稿、收口移动端单向流向双桌面层与 5 仓精简 | 按 `140W` 物理功耗而非 OS 切分才能让轻薄本极简省电、`RTX 4080/5070 Ti+` 满血释放；取消 RE 面向移动端输出彻底砍断循环耦合；用全自动机型路由取代手动内存按钮、用原生 ANE 替代纯 CPU 简算，并将 14 个分散仓精简至 5 个零重叠公开主仓 |

> 完整节点详档与 10 项核心架构决策反思表（`ADR-01 ～ ADR-10`）见 [`docs/zh-CN/04-chronicle-and-decisions.md`](docs/zh-CN/04-chronicle-and-decisions.md)；完整里程碑日志见 [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md)。

---

## 精简后的全生态 GitHub 仓库导航（方案 A · 零冗余零死链）

为根治多仓分散、口径漂移与失效外链，全生态核心公开仓精简收敛如下（被合并及退役的旧仓已统一转私有并归档）：

| 仓库 | 定位 | 可见性 | 许可 / 状态 |
| :--- | :--- | :---: | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本仓)* | 全链路生态与 PhotoCull 家族只读总规划、[公开协议](docs/protocols/protocol-v1.1.md)与[全节点编年史](changelog/CHANGELOG.md)（五语） | Public (只读) | 文档 CC BY 4.0 · **活跃** |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | `PhotoCullGeRE` 移动端公测门户、[Pages 宣传页](https://hastin-moe.github.io/PhotoCull-GeRE/)、隐私政策与 Android 签名 APK | Public | 专有软件 / 文档 CC BY 4.0 · **公测中** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | `PhotoCullRE` 独立并行低功耗双端桌面（`≤140W`）概念、架构与工程验证展示仓 | Public | 专有软件（仅展示文档）· **活跃** |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | `PhotoCullGeRE Studio` 仅 Windows 11（`>140W` · `RTX 4080 / 5070 Ti+`）公开文档与基准仓 | Public | 专有许可 · **活跃** |
| **`GeRE-Film`** *(待双端验收后公开)* | `GeRE-Film 2.0` 独立自启动物理光谱胶片暗房（Mac Metal + Win CUDA，与专有程序严格隔离） | 即将公开 | **GPL-3.0-or-later** · `2.0.0-beta` 就绪 |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 前期人像拍摄策划、场地图、灯位光比与现场进度工具（独立配套项目） | Public | 独立配套 · `0.4.0` |

> **归档与私有说明**：已合并/退役的历史仓（`GeRE-Studio`、`GeRE-Changelog` 等）及各专有核心源码仓均已转为私有或封存；公开留存的历史只读归档仓仅保留 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（GPLv3 合规留存）与 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（早期原型追溯），详见 [`docs/zh-CN/03-interop-and-principles.md`](docs/zh-CN/03-interop-and-principles.md)。仓库结构见 [`仓库说明.md`](仓库说明.md)，许可隔离声明见 [`LICENSE.md`](LICENSE.md)。
