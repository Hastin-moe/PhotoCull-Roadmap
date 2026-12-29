# Part II · PhotoCull 选片核心家族总规划（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

[返回总览](../../README.md) · [Part I 全链路生态](01-full-workflow-ecosystem.md) · **Part II PhotoCull 家族** · [Part III 跨端互通与工程铁律](03-interop-and-principles.md) · [Part IV 开发编年史与演进思考](04-chronicle-and-decisions.md)

> 规划口径：`2026-12-29` 修订定案 · 本章专门聚焦 **PhotoCull 选片核心家族**，不混入前期策划与独立胶片模块，清晰界定独立并行项目关系、移动端单向分流至双桌面层的流向约束、三层功耗边界与各自演进路线。

---

## 一、核心架构定案：独立并行 × `140W` 功耗分层 × 移动端单向分流

1. **项目独立分立与单向流向原则**：
   - **`PhotoCullRE`** 与 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** 共享同一套早期选片原型理念与公开跨端数据契约，但现已正式确立为**完全独立的并行项目，不再合并代码仓与产品形态**；
   - **跨端单向流向定案（`2026-12-29`）**：跨端接力统一确立为**由随身移动端（`PhotoCullGeRE`）单向分流至两种桌面设备层（`≤ 140W` `PhotoCullRE` 与 `> 140W` `PhotoCullGeRE Studio`）**；**`PhotoCullRE` 下次开发起不再保留面向移动端的反向输出或导出格式兼容承诺**，彻底消除独立项目间的双向耦合；
   - 原 macOS 版 `GeRE-Studio` 过渡基线已正式转为**历史只读封存**，**不再迭代发布 `PhotoCullGeRE Studio` 的 macOS 版本**；macOS 桌面端体验由低功耗双端独立项目 `PhotoCullRE` 专职承担。
2. **三层物理功耗与硬件边界矩阵**（彻底消除产品线定位重叠）：

| 层级 | 产品名称 | 操作系统 | 整机功耗包络与硬件准入 | 核心算力支点 | 设计哲学 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **随身移动层** | **`PhotoCullGeRE`** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`) | **`3W – 15W`** 移动 SoC（iPhone/Android `≥ 8GB RAM`，iPad `≥ 6GB RAM`，iPhone 限定 USB 3 `10Gbps` Pro 机型纯本地模式） | 共享安全 Rust 光学核 + 移动硬件解码 / Apple Vision ANE + 四源官方云端 VLM | 外拍现场即插即筛、`DCIM` 100% 零写入、单手/平板暗房审片与桌面接力 |
| **低功耗双端桌面层** *(独立并行)* | **`PhotoCullRE`** | **Windows + macOS 双端** | **整机总功耗 `≤ 140W`** 的移动笔记本（MacBook Air/Pro、Windows 核显轻薄本、USB-C PD `65W–140W` 创作本，**无独显要求**） | 系统低功耗媒体引擎（ImageIO / Vision ANE / WIC / 轻量化 CPU SIMD）+ 流式分块导出 + 按需 WebGL2 | 极低内存峰值、离电长续航静音、便携外拍笔记本全流程选片编辑与 Capture One 轻联机 |
| **高功耗 NVIDIA 桌面层** | **`PhotoCullGeRE Studio`** | **仅 Windows 11 (`x86_64`)** | **整机总功耗 `> 140W`**（典型 `350W – 1000W+` 台式/重型工作站）；**准入锁定 `RTX 4080` / `RTX 5070 Ti` 及以上 GPU（`≥ 16 GB VRAM`）** | `CUDA 12.8/12.9` + 同源 Rust 核 + `nvImageCodec` + `TensorRT-RTX` 多流模型 + `16GB+` 本地常驻 `FP8` VLM + 60MP 融合 NVRTC | 面向高像素商业/活动/体育批量作业的 NVIDIA GPU 全栈智能筛选与 16-bit 母版暗房 |

---

## 二、随身移动层：`PhotoCullGeRE` 规划

### 1. 已落地能力基线（Android `v0.9.1-rc1` 已上线 · Apple `v0.9.0-rc1` 定档 `2026-12-31` TestFlight）

- **共享安全 Rust 光学内核**：单句柄零 `mmap` 直提主流相机 RAW（`.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF`）内嵌全尺寸预览并修正竖拍方向；完成 `16 KB` 内核页边界对齐（适配新一代 Android 旗舰）与条带内存削峰。
- **CIE `L*` 零偏色纯暗房交互**：
  - Android 端完成 Darkroom × Photomator 融合双页重构、5 档场景筛选张数下拉（九宫格 `9` / 旅行记录 `10–21` 动态推导 / 正片 `30` / 自定义 / 审查模式全量）、五档自适应屏幕窗口引擎（直板/窄屏/横屏/大折叠方屏/平板）与 OPPO/vivo OTG 供电引导、Pixel `DCIM/Camera/RAW/` 跨目录配对；
  - iPadOS 端落地单屏双栏「暗房处方台」、三态看片台（灯箱网格 / 无框看片台 / 连拍双图同步眼部比对）、实时 `1:1` 眼部光学切片窗与贴边拇指半分棘轮拨条；iPhone Pro 端采用纯本地 NVMe 单手暗房保护模式。
- **质量优先 AI 细评与完整 Exif 守卫**：仅直连 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 四家官方 HTTPS 接口（密钥硬件加密、零中间商）；评前采集主观拍摄期待，内置双币资费速览与独立匿名 API 记账周表；支持两级零像素解码相机 Exif 准入守卫，并将 GeRE 自家已导出目录收纳至首页一级 **「评价模式 · 已导出目录」** 进行零淘汰重评。
- **全生命周期治理**：支持可配置 `24 / 48 / 72h` 自动清理、四级容量熔断保护、多场次零重读秒级合并与按来源卡拆分的 `Schema 2` 桌面接力包导出。

### 2. 下一阶段演进路线

| 波次 | 适用端 | 核心规划目标 | 当前状态 |
| :---: | :---: | :--- | :---: |
| **`v0.9.2`（iOS / iPadOS 全端拉齐与算法重构）** | iPhone Pro + iPadOS | ① **9 档全自动 Apple Silicon 机型性能路由**（取消手动内存档位，按真实物理硬件自动匹配并发、缓存与四重低电量/热力/Jetsam/带宽稳控）；<br/>② **10 项跨端体验同步**（对齐 Android `v0.9.1` 五档场景模式下拉、B+C 双页暗房与配方快车、横屏自适应、人像分野与 HDR/SDR 暗房显示开关）；<br/>③ **本地严选引擎 2.0**：全面调用 Apple Neural Engine 原生 `Vision + CoreImage` 管线，消除闭眼盲区与背景抢焦，落地多维物理锚定评分、语义图聚类多样性优选与五语离线光学判词（已完成离线实证验证） | **方案已定稿，待编码实施** |
| **`Wave A3`（Android 面向未来适配）** | Android 手机 / 折叠屏 / 平板 | ① 平滑升级至 `compileSdk / targetSdk = 35`，原生对齐 Android 15/16/17 Edge-to-Edge 与大屏缩放规范；<br/>② 接入 Jetpack `WindowManager` 物理折痕感知（大折叠屏半折/展开避开中缝与三星 DeX 自由窗口连续重排）；<br/>③ 补齐海外摄影生态快捷分享（Google Photos / Lightroom Mobile / Quick Share） | **中远期规划** |

---

## 三、低功耗双端桌面层：`PhotoCullRE`（独立并行项目）规划

### 1. 现有基线（原型验证中）

- 公开展示仓：[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)（早期原型封存于 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)）。
- 已在离线回归中验证：单端口桌面架构、流式分块 16-bit TIFF 大图导出（显著压降内存峰值）、有界底图缓存与拖动同帧输入合并（Frame Coalescing）、移动端 `Schema 2` `cull-handoff.json` 接力导入工具，以及 macOS 源码版与 **Capture One Link** 的只读核验/分批进度/中断恢复联动（原生 Windows、真实 GPU 窗口与真实 Capture One 图库写入仍待实机验收）。

### 2. 面向 `≤ 140W` 移动笔记本的七大特化方向（`RE-LP-1 ～ RE-LP-7`）

| 编号 | 优化方向 | 面向 `≤ 140W` 设备的工程价值 | 当前状态 |
| :---: | :--- | :--- | :---: |
| **`RE-LP-1`** | **Windows 端卸除重型 CUDA 与历史胶片包袱** | 移除数 GB 级 NVIDIA CUDA 运行时与无关科学计算包，面向无独显轻薄本实现轻量化打包（默认 CPU AVX2 或轻量跨厂商核显路径） | **已立项移交** |
| **`RE-LP-2`** | **独立配置与进程锁物理隔离** | Windows 端与 macOS 端统一归位独立配置空间，确保与同机安装的 `PhotoCullGeRE Studio` 零路径冲突 | **已立项移交** |
| **`RE-LP-3`** | **电源感知（AC vs 电池）+ 热状态 + EcoQoS 调度** | 实时感知拔电、省电模式与机身热力等级，利用 Windows `EcoQoS` 与 macOS `QoS` 自动限流降噪，让无风扇轻薄本全程不烫手、不啸叫 | **已立项移交** |
| **`RE-LP-4`** | **真实物理内存闭环与 `8GB / 16GB` 硬预算封顶** | 以操作系统真实物理内存水位动态调控分析令牌，保障 `8GB / 16GB` 笔记本在同时开着 Capture One 或浏览器时零 Swap 抖动 | **已立项移交** |
| **`RE-LP-5`** | **初筛阶段零全幅软解 RAW** | 初筛与审片统一走零 `mmap` 内嵌预览直提与硬件 DCT 降采样，大幅压低每张图的 CPU 毫瓦时能耗，仅单张精修/导出按需唤醒全幅解码 | **已立项移交** |
| **`RE-LP-6`** | **核显零空转按需 WebGL2 渲染** | 坚持 Dirty-Flag 按需单帧绘制，静止看片时 CPU 与核显近乎零唤醒 | **已立项移交** |
| **`RE-LP-7`** | **低功耗能效基准与无独显 Windows 实机闭环** | 建立「单图 CPU 毫秒预算 + 静止待机能耗 + 无独显核显全链路」三项量化验收线 | **规划中** |

---

## 四、高功耗 NVIDIA 桌面层：`PhotoCullGeRE Studio` 规划

### 1. 为什么锚定 `RTX 4080` / `RTX 5070 Ti`（`≥ 16 GB VRAM`）与 `CUDA 12.8/12.9`

`16 GB` 独立高带宽显存（Ada Lovelace `sm_89` / Blackwell `sm_120`）与 `300W+` 持续散热功率，恰好跨越了桌面端**「多流高精度光学语义模型 + 7B 级本地离线视觉大模型 + 60MP 16-bit 线性 ProPhoto 暗房帧缓冲」**三阶段高速切换而不触发系统内存换页掉速的硬件门槛；而 `RTX 4090 (24GB)` / `RTX 5090 (32GB)` 可进一步解锁更高并发流与 `14B–32B` 旗舰本地模型。工具链统一锁定 **`CUDA 12.8 / 12.9` 兼容轨**，兼顾 Ada 与 Blackwell 原生支持及驱动稳定性。

### 2. 16 GB 显存分时互斥状态机（规划架构）

为避免多阶段显存叠加击穿 `16 GB` 物理天花板，规划引入全局 `VRAMStateController` 在三大阶段之间显式排空与校验空闲显存硬栅栏：

```mermaid
stateDiagram-v2
    [*] --> IDLE: 启动常驻 (系统界面与基础容器)
    IDLE --> STAGE1_TENSOR_CULL: 全盘高速张量初筛 (nvImageCodec + TensorRT-RTX 四联)
    STAGE1_TENSOR_CULL --> STAGE1_DRAIN: 释放批缓冲与临时推理流
    STAGE1_DRAIN --> STAGE2_LOCAL_VLM: 空闲显存达标 -> 挂载本地离线 VLM 边车
    STAGE1_DRAIN --> IDLE: 走云端四源 API 或仅光学+语义直出
    STAGE2_LOCAL_VLM --> STAGE2_DRAIN: 评语完成或切入编辑 -> 卸载模型回收显存
    STAGE2_DRAIN --> IDLE
    IDLE --> STAGE3_DARKROOM_60MP: 60MP 16-bit 线性 ProPhoto 融合 NVRTC 暗房与导出
    STAGE3_DARKROOM_60MP --> IDLE
```

### 3. 分波次演进路线（`W1.2 → W2.0 → W2.5 → W3.0`）

| 波次 | 阶段目标 | 核心技术内容 | 当前状态 |
| :---: | :--- | :--- | :---: |
| **`Milestone W1.2`** | **Day 3 基准收口与合规底座** | 双口径基准（纯解码微基准 vs 完整本地选片全链路）、9 组融合 NVRTC CUDA 导出核、全仓静态 AST 零 GPLv3 导入门禁、非 N 卡自检友好回退、RTX 4080/5070 Ti+ 硬件准入分级与 `PhotoCullGeRE Studio` 品牌统一 | **离线验收全绿；待 RTX 4090 真机跑回执** |
| **`Wave W2.0`** | **跨端同源拉齐 + NVIDIA 全 GPU 初筛流水线** | ① 净化 Windows 依赖至 `CUDA 12.8/12.9` 兼容轨；<br/>② 编译接入与移动端同源的 Windows 安全 Rust 核（`gere_core.dll`），确保严格模式下双端初筛零偏差且大幅提速 RAW 预览提取；<br/>③ `nvImageCodec`（GPU 混合解码）零拷贝直通自定义 CUDA 预处理核（统一权威 EXIF 方向防双重旋转）；<br/>④ `TensorRT for RTX` 四联模型按需级联（人脸框 + 眼睑开合/虹膜锐度 + 前景显著性防背景抢焦 + `SigLIP-2` 多语语义匹配与去重）；<br/>⑤ 同步移动端 `Schema 2` 单向入站接力中枢、5 档场景张数、半分展示、相机 Exif 准入守卫与「评价模式」 | **技术规范 v1.0 交叉评审中** |
| **`Wave W2.5`** | **本地离线 VLM 边车（零上云 · 零账单 · NDA 断网合规）** | ① 安装包不捆绑模型权重，设置中心按显卡显存自动推荐下载校验外置本地 VLM（16GB 卡推荐 7B 量化档，24GB/32GB 可选 14B/32B）；<br/>② 基于 MIT 许可原生 CUDA 边车服务与 Win32 Job Object 内核绑定，确保主程序意外退出时 1 秒内 100% 回收全部显存；<br/>③ 落地 `VRAMStateController` 显存分时互斥与不足自动降级引导，支持万张商业活动全量零边际成本细评 | **技术规范 v1.0 交叉评审中** |
| **`Wave W3.0`** | **高功耗桌面工作室独占壁垒** | ① **双屏 10-bit 硬件校色客户监看台**与完整 ICC 软打样（主屏调度打分、副屏全屏同步看片与 2–4 帧 `1:1` 眼部对比）；<br/>② **多读卡器并发 DIT 摄取台**（拷贝同时完成校验、指纹、初筛与冷备双写，同盘硬链接秒级分流伴随视频）；<br/>③ **影棚联机热目录即拍即筛**（快门落盘亚秒级弹出 `1:1` 眼部切片与闭眼告警）；<br/>④ **多机位时钟偏移自动对齐**、跨场次人物检索与无热降频后台无人值守批处理队列 | **中远期规划** |
