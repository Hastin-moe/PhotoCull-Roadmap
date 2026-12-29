# Part I · 全链路摄影工作流生态总规划

[返回总览](../../README.md) · **Part I 全链路生态** · [Part II PhotoCull 家族](02-photocull-family.md) · [Part III 跨端互通与工程铁律](03-interop-and-principles.md) · [Part IV 开发编年史与演进思考](04-chronicle-and-decisions.md)

> 规划口径：`2026-12-29` 修订定案 · 适用范围：覆盖从拍前策划、现场快筛、桌面精修到物理光谱胶片冲印与多场景成品输出的完整配套工具链（个人摄影师、小微工作室与商业团队均适用）。

---

## 一、设计愿景：用一组克制的专职工具覆盖摄影全链路

摄影工作流天然横跨多种算力、屏幕形态与使用规模——无论是个人日常创作、小微工作室外拍，还是商业拍摄团队：拍前可以把场地图、灯位与分镜理顺；外拍现场用手机或平板在不碰坏存储卡的前提下快速挑片与返图；回到桌面既可用 `≤ 140W` 轻薄笔记本便携处理，也可用 `> 140W` 的 RTX 工作站处理大批高像素原片与 60MP 16-bit 胶片冲印，最后按需直出社媒分享、离线报告、16-bit 成片或接入外部后期软件。

因此，整个生态**不追求把所有功能塞进一个臃肿的巨石应用**，而是拆分为职责单一、互不强绑定的四个独立环节，通过**开放文件格式与本机隔离协议**松耦合衔接：

```mermaid
flowchart TD
    subgraph S1["阶段 1 · 前期策划与现场执行"]
        PG["portrait-guidance (人像策划指导)<br/>模特 / 情绪板 / 动作库 / 分镜 / 场地图 / 3D 机位 / 光比 / 进度看板"]
    end

    subgraph S2["阶段 2 · 核心选片与数字暗房 (PhotoCull 家族)"]
        MOB["PhotoCullGeRE (3W–15W 移动端)<br/>iPadOS / iPhone Pro + Android"]
        RE["PhotoCullRE (≤140W 低功耗双端)<br/>Windows + macOS 笔记本"]
        STU["PhotoCullGeRE Studio (>140W NVIDIA)<br/>Windows 11 · RTX 4080 / 5070 Ti+"]
    end

    subgraph S3["阶段 3 · 独立物理光谱胶片暗房 (GPLv3 隔离)"]
        FILM["GeRE-Film 2.0 (仅 macOS + Windows)<br/>Modern 暗房 · Classic 13 画幅 · 1:1 方形看片台"]
    end

    subgraph S4["阶段 4 · 成品输出与外部衔接"]
        EXT["社媒分享 & 相册 / 离线图文报告 / 16-bit TIFF 成片 /<br/>Capture One (Link) · Lightroom Classic (XMP)"]
    end

    PG -- "S8 导出 .plan.json<br/>按每镜拍摄时段自动归组" --> RE & STU
    MOB -- "Schema 2 cull-handoff.json<br/>移动端单向分流至双桌面层" --> RE & STU
    RE & STU -. "OS 原生文件打开 / 可选 Protocol v1.1+<br/>(独立进程 · 零源码耦合)" .-> FILM
    MOB --> EXT
    RE & STU --> EXT
    FILM --> EXT
```

---

## 二、生态各配套项目定位与演进规划

### 1. 前期策划与现场管理：`portrait-guidance`（人像策划指导）

- **产品定位**：面向棚拍与外景人像摄影师的离线拍摄策划工作台。把模特档期与尺码、情绪板借鉴点、跨项目动作库、按场景继承的分镜表、带光束角和 15° 档位相对夹角的俯视场地图、20mm 机位三维预览、自动排程时间轴、EX 光比估算与实测对照、现场进度看板整合为一份结构化项目，并一键导出给团队或打印带入影棚的 PDF 策划案。
- **技术特征**：
  - 100% 本机离线运行、零外部 CDN、零付费依赖；仅使用 Python 标准库与零构建原生 ES 模块；
  - 支持 **中 / 英 / 日 / 韩** 四语界面，自动保存并支持 80 步撤销/重做与版本快照；
  - 隐私设计：模特联系方式、费用与 MCN 合同信息默认不进入导出策划案，不设身份证号录入项。
- **与选片链路衔接**：现场进度看板（S8）记录每一镜的实际拍摄时段与时区并导出 `.plan.json`；内置纯标准库归组工具可将 `PhotoCull` 输出的选片结果（兼容 Schema 1 / Schema 2 报告与 RAW+JPEG 配对）按分镜自动归组，便于快速发现哪一镜尚无合格成片。
- **当前状态与路线图**：
  - **已完成（`0.4.0` · [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance)）**：S0–S9 与 EX 光比核心流程全部收口，`.plan.json` 归组脚本已就绪；
  - **近期规划**：
    1. **T15 · Profoto 器材目录**：补齐继神牛、爱图仕、Bron 之后的专业闪光灯与修饰器光学目录；
    2. **T16 · Sekonic L-858D 测光记录导入**：基于真实测光表导出格式实现现场测光数据导入与估算对照；
  - **中远期预留**：`cull_brief` 拍摄期待模板与选片 AI 细评联动、客户分享简化视图。

---

### 2. 核心选片与数字暗房：`PhotoCull` 家族

承担全链路中耗时最重、设备跨度最大的核心环节——从成百上千张连拍原片中剔除脱焦/闭眼/废片，结合摄影师主观拍摄期待完成精选与初修交付。

- 该家族由 **`PhotoCullRE`**（独立低功耗双端桌面线）与 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**（移动端 + Windows 高功耗 NVIDIA 工作站线）组成三层互补架构。
- 为避免篇幅混淆，家族内部的分立定案、功耗边界与全部波次路线详见独立专章 **[Part II · PhotoCull 选片核心家族总规划](02-photocull-family.md)**。

---

### 3. 独立物理光谱胶片暗房：`GeRE-Film 2.0`

- **产品定位**：独立自启动、跨平台桌面专属的**物理银盐光谱胶片与相纸冲印暗房工作站**，以 **GPL-3.0-or-later** 独立开源许可发布，底层由 Andrea Volpato 的 [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) 厂商数据手册光谱模型驱动（负片曝光 → 显影耦合 → 放大机印放 → 扫描）。
- **平台硬边界（`2026-12-23` 重新定义）**：
  - **仅支持 macOS（Apple Silicon `MLX Metal` + `CoreImage RAW`）与 Windows 11 x64（`CuPy CUDA` + `NVRTC`）**，双端内置分块 CPU 兜底；
  - **正式取消 Android / iPadOS 移动端胶片插件计划**，不在受限移动硬件上堆叠重型光谱仿真栈；移动端现场挑片经桌面接力后再进入桌面 `GeRE-Film` 冲印。
- **三大暗房模式与核心工程能力**：
  1. **Modern 现代模式**：单张快冲、8 款经典胶卷接触印相小样对比、A/B 留样对照、锁定测光与 1:1 局部放大查看；
  2. **Classic 胶卷经典模式**：内置 **13 种真实胶片画幅**（135 半格/全幅/XPan、120 `645` 至 `6×17`、大画幅 `4×5` 与 `8×10` 双面片夹），在线性 ProPhoto 空间无损裁切并传入真实底片物理毫米规格，统一入罐冲洗产出单张成品、拼接超长卷轴（含 `64,000 px` 安全护栏）与 4 条看片台整页；
  3. **1:1 方形纯白看片台（Light Table）**：无级缩放漫游底片条、红蜡笔圈选/打叉（`pick` / `reject`）、原地仅冲红笔圈选帧与档案印样整页导出；
  4. **10× 独立架构**：纯标准库 `< 50 ms` 零阻塞冷启、`pywebview` 独立原生桌面窗口、常驻预热 GPU 单例与三阶段有界并发冲印罐（8GB Apple M1 稳态内存 `< 250 MB`）。
- **当前状态与路线图**：
  - **已完成（`2.0.0-beta` 出口就绪）**：独立原生桌面窗口落地、macOS `GeRE-Film.app` 深度无损瘦身至 `347.3 MB`（压缩包 `127.7 MB`）、五语界面全覆盖与 GPLv3 合规隔离（Windows 构建绝不捆绑专有 NVIDIA CUDA DLL）；
  - **下一步待验收与发布**：
    1. Windows 11 + NVIDIA RTX 真机验证 CUDA 管线、Edge WebView2 原生窗口与便携打包；
    2. macOS 真机 Finder 打开方式与物理相机卡零写入人工终验；
    3. 完成双端验收后按项目节奏推进公开版本与 GitHub Releases 分发（早期旧插件归档于 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)）。

---

### 4. 成品输出、公共协议与外部软件衔接

- **多场景灵活输出（个人 · 小微工作室 · 团队通用）**：
  - **个人与社媒快捷输出**：移动端一键生成专属相册、8 渠道二级分享与离线图文报告，个人摄影师拍完即可在手机/平板闭环成片；
  - **工作室与后期软件衔接**：`PhotoCullRE` 通过独立 **Capture One Link** 提供只读核验、预览确认与可撤销写星联动；全系列桌面端支持非破坏性标准 `.xmp` 边车（RAW）/ 无损元数据（JPEG）直通 **Adobe Lightroom Classic / Bridge**，以及 16-bit 线性 ProPhoto 成片与离线 HTML 选片报告包。
- **公开文档基础设施（统一归口本仓）**：
  - **[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)**（CC BY 4.0 · 本仓库）：全生态总规划、[公开插件协议 `Protocol v1.1+`](../protocols/protocol-v1.1.md)、[全节点开发编年史与演进思考](04-chronicle-and-decisions.md)及[总更新日志](../../changelog/CHANGELOG.md)的唯一只读总入口（原分散文档仓已合并归档）。

---

## 三、全生态阶段节奏总表

| 阶段 | 时间窗口 / 里程碑 | 生态关键目标 | 当前状态 |
| :---: | :--- | :--- | :---: |
| **Phase 1** | 已完成基线（至 `2026-12-28`） | 确立 RE / GeRE 独立并行与三层功耗硬件分层；上线 `PhotoCullGeRE` Android `v0.9.1-rc1` 公测与 Pages 宣传页；完成 `GeRE-Film 2.0-beta` macOS 无损瘦身与 `PhotoCullGeRE Studio W1.2` 离线收口 | **已完成** |
| **Phase 2** | 近期交付（`2026-12-31` ～ `2027 Q1`） | 启动 `PhotoCullGeRE` Apple Universal TestFlight 首批公测并推进 `v0.9.2` 本地严选 2.0；完成 `PhotoCullGeRE Studio` RTX 4090 真机基线与 `Wave W2.0` 启动；推进 `PhotoCullRE` `≤ 140W` 低功耗特化与 Capture One 实机验证；完成 `GeRE-Film 2.0` Windows 真机验收 | **进行中 / 评审中** |
| **Phase 3** | 中远期演进（`2027 Q1 – Q2`） | `PhotoCullGeRE Studio` 落地 `Wave W2.5`（16GB 显存分时本地离线 VLM）与 `Wave W3.0`（双屏 10-bit 校色监看 / 多卡 DIT / 联机即拍即筛）；`PhotoCullGeRE` Android 落地 `Wave A3`（SDK 35 + 折叠屏折痕感知）；`portrait-guidance` 补齐 Profoto 目录与 L-858D 测光导入 | **中远期规划** |
