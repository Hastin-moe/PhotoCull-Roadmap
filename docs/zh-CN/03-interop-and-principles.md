# Part III · 跨端互通契约、四大工程铁律与全仓库矩阵

[返回总览](../../README.md) · [Part I 全链路生态](01-full-workflow-ecosystem.md) · [Part II PhotoCull 家族](02-photocull-family.md) · **Part III 跨端互通与工程铁律** · [Part IV 开发编年史与演进思考](04-chronicle-and-decisions.md)

> 规划口径：`2026-12-29` 修订定案 · 阐明各独立项目如何在**零源码耦合、零强制绑定**的前提下实现数据顺滑流转，以及全生态共同坚守的工程底线。

---

## 一、四大公开跨端互通契约

即便 `PhotoCullRE`、`PhotoCullGeRE` / `Studio`、`GeRE-Film 2.0` 与 `portrait-guidance` 各自保持独立仓库与独立进程，摄影师在真实作业中依然可以像使用同一套系统一样顺畅接力：

| 互通链路 | 协议 / 数据载体 | 方向与安全边界 | 解决的真实痛点 |
| :--- | :--- | :--- | :--- |
| **1. 移动端 → 双桌面层单向选片接力** | **`Schema 2` `cull-handoff.json`**（位置无关流式 `content_id` + 人工项按需逐成员 `member_sha256`） | `PhotoCullGeRE` → `PhotoCullRE`（单向接力，**RE 不保留面向移动端的反向输出**）；<br/>`PhotoCullGeRE` → `PhotoCullGeRE Studio`（`Wave W2.0` 同源接力） | 外拍在手机/iPad 挑出的精选、淘汰与人工打分，回桌面插同一张存储卡即可按原片身份精确认领并送入低功耗或高功耗桌面层，绝不篡改原片与旧报告，且防跨卡同名串分与换片误写 |
| **2. GeRE 体系「评价模式 · 已导出目录」** | **GeRE 自有导出目录只读重评协议** | `PhotoCullGeRE`（及同家族 `Studio`）已导出目录 → 移动端评价模式（不涉及 `PhotoCullRE`） | GeRE 自身已导出成片自动在常规筛片中隐藏，统一归集进移动端首页一级「评价模式」，支持零淘汰切换模型或修改拍摄期待重新生成评语 |
| **3. 选片主程序 → 独立光谱胶片暗房** | **OS 原生文件打开 / 可选 `Protocol v1.1+` 本机松耦合桥接** | `PhotoCullRE` / `PhotoCullGeRE Studio` → `GeRE-Film 2.0` | 仅传递本机只读文件路径或唯一批次清单（含独立 `batch_id` 与接收回执），双进程各自管理配置空间与窗口，彻底杜绝源码与安装包耦合 |
| **4. 拍摄策划 → 选片结果按镜归组** | **`.plan.json` 拍摄时段清单** | `portrait-guidance`（S8 进度看板）→ `PhotoCull` 选片结果（兼容 Schema 1/2） | 按每一镜的实际拍摄时段与时区把选片结果自动按分镜归组，立刻识别哪一镜缺少合格成片以便安排补拍 |

> 跨端评分一致性设计：全系列底层沿用冻结契约 `gere-contract-v1.json` 保障跨端数学基准；人读界面统一采用半分制展示（`display_score`），同时保持底层精确分值、XMP 星级映射与接力包传输字段向后兼容。

---

## 二、全生态共同坚守的四大工程铁律

### 1. 相机存储卡（`DCIM`）100% 零写入铁律
- 无论在手机、平板、macOS 还是 Windows 上，只要原片位于相机存储卡（路径包含 `DCIM` 层级或卷根目录存在 `DCIM/`），**任何入口（筛选、预览缓存、报告导出、XMP 写入、胶片试冲、Capture One Link 写星检查）都严禁向存储卡写入 1 个字节**。
- 所有缓存、分析记录、导出成品与接力包均自动重定向至本机隔离目录；移动与桌面均同时核验原始路径与解析后真实路径，防止符号链接绕过。
- 涉及机内相册清理时，一律仅在系统原生确认授权后移入系统「最近删除 / 30 天回收站」，绝不静默永久抹除原片。

### 2. GPLv3 严格隔离铁律
- 所有专有软件（`PhotoCullRE`、`PhotoCullGeRE`、`PhotoCullGeRE Studio`、`portrait-guidance`）与 GPLv3 开源项目（`GeRE-Film`、`GeRE-Film-Legacy`、`spektrafilm`）保持 **100% 独立仓库、独立进程、独立安装包**，严禁跨项目直接 `import` 一行源码，严禁打包进同一个应用包。
- 分发 GPLv3 桌面应用时，随包附带完整 `LICENSE` 与上游光谱许可声明；Windows 端打包严格禁止捆绑专有 NVIDIA CUDA DLL。

### 3. 本地优先与零中间商官方直连
- 全部本地光学初筛、连拍分组、调色渲染与光谱模拟均 100% 在本机离线完成，默认零联网遥测。
- 开启云端 AI 图编细评时，仅发送缩小后的预览图至用户自备官方 API Key 的源头厂商接口（移动端锁定 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 四家官方直连；桌面端同步四源并支持本地离线 VLM），绝无第三方中转抽成或账号强制登录。

### 4. CIE `L*` 零偏色暗房与真实硬件自适应
- 审片与看片台界面坚持 CIE `L*` 中性灰阶（纯黑 `#111111` 与标准 18% 反射率校准灰 `#777777`），不叠加干扰白平衡判断的彩色底纹。
- 各端拒绝「按单台顶配开发机写死并发」：从 `8GB` 手机/轻薄本、`16GB` iPad Pro 到 `RTX 4080 / 5070 Ti / 4090 / 5090` 工作站，均依据真实内存、显存、核数、功耗状态与热力等级动态自适应调度。

---

## 三、精简后的全生态仓库矩阵（方案 A · 零冗余零死链）

为根治早期多仓分散、口径漂移与失效外链，全生态对外收敛为以下零重叠的公开主仓，原合并及退役的旧仓已统一转为私有并归档：

### 核心公开主仓

| 仓库 | 所属板块 | 可见性 | 许可协议 | 角色说明 |
| :--- | :---: | :---: | :--- | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本仓)* | 总规划与编年史 | Public (只读) | 文档 CC BY 4.0 | 唯一五语只读总规划、[公开协议 v1.1+](../protocols/protocol-v1.1.md)与[全节点编年史](../../changelog/CHANGELOG.md)中心 |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | 随身移动层 | Public | 专有 / 文档 CC BY 4.0 | `PhotoCullGeRE` 移动端公测门户、GitHub Pages 宣传页、隐私政策与 Android 签名 APK |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 低功耗桌面 | Public | 专有（仅公开文档） | `PhotoCullRE` 双端（`≤140W`）低功耗桌面概念设计、架构与工程验证展示 |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | 高功耗桌面 | Public | 专有许可 | `PhotoCullGeRE Studio` 仅 Windows 11（`>140W` · `RTX 4080 / 5070 Ti+`）公开文档与基准仓 |
| **`GeRE-Film`** *(待双端验收后公开)* | 物理光谱胶片 | 即将公开 | **GPL-3.0-or-later** | `GeRE-Film 2.0` 独立自启动桌面物理光谱胶片暗房（Mac Metal + Win CUDA，与专有软件严格隔离） |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 前期策划 | Public | 独立配套 | 前期人像拍摄策划指导离线四语工具（`0.4.0`） |

### 私有封存与公开留存归档说明

- **已合并 / 退役转私有归档仓（不再对外展示链接）**：`GeRE-Studio`（旧 macOS 桌面基线，已取消 Mac Studio 支持）、`GeRE-Changelog`（内容已全部并入本仓）、`GeRE-Studio-Core`（旧 Mac 私有源码）及各现役专有核心源码仓。
- **公开只读历史归档仓**：仅保留 [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（早期 1.0 插件版，按 GPLv3 合规要求保持公开只读留存）与 [`Hastin-moe/Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（早期 `Pre-A` 原型沿革）。
