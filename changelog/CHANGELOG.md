# 全生态里程碑总更新日志（Master CHANGELOG · `M0 – M6`）

[返回总览](../README.md) · [Part IV 开发编年史与演进思考](../docs/zh-CN/04-chronicle-and-decisions.md) · [公开插件协议 v1.1+](../docs/protocols/protocol-v1.1.md)

本文件按时间倒序汇总整个摄影配套生态（`PhotoCullGeRE`、`PhotoCullGeRE Studio`、`PhotoCullRE`、`GeRE-Film`、`portrait-guidance`）每一个重大工程节点的变更记录与关键实测指标。每次架构转向背后的思考与决策复盘详见 [Part IV · 全节点开发编年史与架构演进思考](../docs/zh-CN/04-chronicle-and-decisions.md)。

---

## [M6 · 2026-12-28 ～ 12-29] 独立并行定案、`140W` 三层功耗分层、移动端 `v0.9.1-rc1` 上线、单向流向与 5 公开主仓精简

1. **终局产品线与功耗物理分层定案（`2026-12-28`）**：
   - 正式确立 **`PhotoCullRE`** 与 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** 为完全独立的并行项目（不再合并代码仓与目录），并**取消 `PhotoCullGeRE Studio` 对 macOS 的支持**（旧 Mac 仓封存）；
   - 按整机功耗建立互不重叠的三层结构：**`PhotoCullGeRE`（`3W–15W` 移动）**、**`PhotoCullRE`（`≤ 140W` Windows + macOS 轻薄笔记本低功耗双端）** 与 **`PhotoCullGeRE Studio`（`> 140W` 仅 Windows 11 · `RTX 4080 / 5070 Ti+` `≥ 16 GB VRAM`）**。
2. **移动端 `PhotoCullGeRE` 公开上线与多端演进**：
   - **Android `v0.9.1-rc1`** 正式上线 GitHub Release 与 GitHub Pages：Darkroom × Photomator 双页暗房重构、5 档场景张数下拉（九宫格/旅行记录 10–21/正片 30/自定义/审查模式）、两级零解码相机 Exif 准入守卫、5 档自适应窗口引擎（窄屏/竖屏/横屏挖孔/大折叠方屏/平板）、OPPO/vivo OTG 提示、Pixel `DCIM/Camera/RAW/` 跨目录配对、`16 KB` ARM64 模拟器 6 组黄金视口全闭环与小米 14 Ultra 实测冷启 `169 ms`；五语扩至 `658 keys × 5 langs`；
   - **Apple Universal `v0.9.0-rc1`** 完成 iPhone `402pt` 紧凑引导修复与 TestFlight 合规预检（定档 `2026-12-31`），并基于 iPhone 17 Pro 首次装机实测完成 **`v0.9.2` 方案定稿与 Apple Vision ANE 实证验证**（9 档全自动机型路由 + 10 项跨端同步 + 本地严选 2.0）。
3. **双桌面线分道推进**：
   - **`PhotoCullGeRE Studio`（Windows）**：完成 `Milestone W1.2`（双口径基准、9 组融合 NVRTC CUDA 对拍、全仓 AST 零 GPLv3 导入门禁、非 N 卡 CPU 回退、RTX 4080/5070 Ti+ 分级识别）；归档 `W2.0 / W2.5` NVIDIA 全栈 + 16GB 显存分时本地离线 VLM 规范并进入交叉评审；
   - **`PhotoCullRE`（Win + macOS `≤ 140W`）**：推进 B4 流式导出/预览与 Capture One Link 联机，并确立 `RE-LP-1 ～ RE-LP-7` 低功耗笔记本特化路线。
4. **单向流向收口、通用成品输出与全生态 5 公开主仓精简（`2026-12-29`）**：
   - 明确 **`PhotoCullRE` 下次开发起不再保留面向移动端的反向输出**，跨端接力统一为**移动端单向分流至双桌面层**；
   - 将全链路末段定位于普适的「成品输出」（个人摄影师、小微工作室与团队通用）；
   - 建立公开只读总枢纽 **`Hastin-moe/PhotoCull-Roadmap`**（吸收整合公开协议与全节点编年史），并将原 `GeRE-Studio-Win` 更名为 **`PhotoCullGeRE-Studio`**、被合并退役仓转私有归档。

---

## [M5 · 2026-12-23 ～ 12-27] 三层共享安全 Rust 光学核、移动端 `v0.9.0-rc1` 双旗舰闭环与 `GeRE-Film 2.0-beta` 瘦身

1. **三层共享安全 Rust 光学内核与 8GB 移动内存削峰**：
   - 完成纯算法核心 + Apple `16` 符号 `GeRECore.xcframework` + Android `16 KB` 页对齐 `libgere_poc_core.so` 拆分；
   - `Wave R1` 16 行环形条带旋转缩放使 61MP 峰值直降 `57%`；`prev_sim` 流式收尾使跨 FFI JSON 缩减 `98.04%`、提速 `32.9×`；`101/101` 半分制黄金向量全端零偏差。
2. **`PhotoCullGeRE v0.9.0-rc1` 双端完备收口**：
   - 落地外卡 `DCIM` 100% 零写入、四源官方 AI 直连（`Gemini / DeepSeek / Xiaomi MiMo / Qwen` + 五语双币资费与独立匿名 API 记账周表）、多场次 `0 RAW I/O` 去重合并、`24/48/72h` 自动清理、两步式轻量 iCloud 拉取、四级存储熔断、iPadOS `LightTable Studio`（`1:1` 眼部实时切片 + 贴边拇指棘轮）、iPhone Pro 减重 `28.6%` 本地暗房及 Android 零高危权限 `RSA-4096` 正式签名 APK；M4 真机 `120×45MP` 工作导出 `4.06 s / +14.8 MB`。
3. **`GeRE-Film 2.0-beta` 桌面专属化与 `68.0%` 无损瘦身**：
   - 取消移动端胶片插件计划，上线 `pywebview` 独立原生窗口（macOS `WKWebView` / Windows `Edge WebView2`），无损压降 macOS `GeRE-Film.app` 至实占盘 **`347.3 MB`**（`.zip 127.7 MB`），隔离测试与冻结自检全绿。

---

## [M4 · 2026-12-07 ～ 12-09] 首次家族命名统一 & `GeRE-Film 2.0-alpha` 10× 脱离自启动

1. **`GeRE-Film 2.0-alpha` 独立脱离自启动**：
   - 零重依赖标准库启动外壳将冷启动从 `9,890.2 ms` 降至 **`49.3 ms`**（**`200.8×` 提速**），后台守护线程静默预热 GPU；
   - 落地进程级常驻预热 GPU 单例 + 三阶段重叠并发冲印罐（8GB M1 稳态内存 `< 250 MB`；12 帧 120 `6×6` 单张 + 超长图 + 4 条看片台总耗时 `4.197 s`）；
   - 升级 1:1 方形纯白看片台与统一 Mac Metal + Win CUDA 单仓 HAL，并建立全家族五语文档规范。

---

## [M3 · 2026-12-06] Windows 融合 NVRTC CUDA 核 + 960px 并发 YuNet + Classic 13 画幅与看片台

1. **Windows 融合 NVRTC CUDA 导出核与并发检测**：
   - 新增 9 组 `gere_fused_*` CUDA C 单次融合内核，与 CPU/Metal 色彩对拍精度 **`94–148 dB`**；
   - 升级 960px 动态 32 对齐并发 CUDA YuNet 会话池（与 OpenCV `0.0 px` 偏差）。
2. **Classic 13 种真实胶片画幅与三轮深度审计**：
   - 内置 135（半格/全幅/XPan）、120（`645`–`6×17`）、4×5 与 8×10 双面片夹真实毫米物理片幅、线性 ProPhoto 无损裁切、拟真齿孔/黑边/页片缺口超长拼接（`64,000 px` 安全护栏）与 4 条均分看片台；三轮全链路审计清零 15 项安全、并发与跨平台字体问题。

---

## [M2 · 2026-12-02] Windows 11 + NVIDIA CUDA 独立移植底座

1. 建立 Windows 宿主兼容层（Win32 混合大小核 `W0–W3` 调度、卷标级 `DCIM` 零写入、Edge WebView2 宿主、免整套 CUDA Toolkit 运行时）；
2. `i9-13900KF + RTX 4090` 实测 913 张多机身原片（23.49 GB）选片 `31.46 s`（`29.02 张/秒`），徕卡 60.4MP `.DNG` CUDA 导出 `102.41 ms`（`uint8`）/ `151.28 ms`（`uint16`）；胶片 CUDA 移植完成，60.4MP 光谱导出 `4.22 s`。

---

## [M1 · 2026-11-23 ～ 11-29] Apple Silicon 异构引擎、纯银盐胶片与 `Pre-A-GeRE-G2`

1. 建成 Apple Silicon `S0`（8GB M1）至 `S3`（Max/Ultra）四档硬件调度与单端口网关，整卡选片提速 `2.17×–2.68×`（索尼 α1 II `196×50MP` `.ARW` 耗时 `9.07 s`）；
2. 落地 `<10 ms` 1440P 嵌入快览与四级纯银盐无彩噪管线（50MP `.ARW` 彩噪 `-68.2%`）；
3. 上线 WebGL2 `RGBA16F` 实时暗房、CIE `L*` 18% 中性灰、`DCIM` 100% 零写入保护、伴随视频零空间归档及五语国际化（1,114 键）。

---

## [M0 · 2026-11-10 ～ 11-22] 前代主线 `Photo-cull-RE` 原点（`v1.2 – Pre-A`）

1. 搭建本地技术初筛 + 多模型 AI 审美细评 + 审片台键盘打分 + XMP 星级色标 + RAW/JPEG 配对整理 + 3D LUT 编辑底座；
2. 确立 `AI<YYMMDD-HHMM>-<序号>` 统一编号、高速连拍入围与流程卡片交互；从 `Pre-A` 起转为私有软件，并将胶片冲印剥离为独立 GPLv3 插件（`1.0-beta`），奠定后续全生态演进原点（早期原型沿革存档于 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)）。
