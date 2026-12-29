# PhotoCull Roadmap · 全鏈路攝影生態與 PhotoCull 家族總規劃

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

> **唯讀總規劃倉庫聲明（Read-Only Portal）**  
> 本倉庫為面向公眾的**唯讀總規劃與路線圖展示中心**（已關閉 Issues / Wiki / Projects，預設分支受保護，不接受外部 PR，僅由專案所有者定期同步更新）。本倉庫**僅包含公開架構與規劃文件**，不含軟體原始碼、內部演算法門檻或二進位安裝檔。  
> 規劃基準口徑：`2026-12-29` 修訂定案 · 最近同步：`2026-12-29`

本總規劃採用**「雙層分述」**結構，方便不同讀者按需查閱：
1. **第一部分 · 全鏈路攝影工作流生態**：串聯「拍前企劃 → 現場與桌面選片調色 → 獨立物理光譜底片沖印 → 成品輸出與後製銜接」的完整閉環，個人攝影師、小微工作室與拍攝團隊皆可按需走通；
2. **第二部分 · 獨立聚焦：PhotoCull 選片核心家族**：專門拆解 **`PhotoCullRE`** 與 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** 兩條**完全獨立並行**的選片產品線、三層功耗與硬體邊界及各自演進路線。

---

## 深度規劃文件導覽

| 章節 | 核心主題 | 繁體中文正文 |
| :---: | :--- | :--- |
| **Part I** | **全鏈路攝影工作流生態總規劃**（前期企劃 → 選片調色 → 物理底片暗房 → 公共協定與編年史） | [`docs/zh-TW/01-full-workflow-ecosystem.md`](docs/zh-TW/01-full-workflow-ecosystem.md) |
| **Part II** | **PhotoCull 核心家族獨立規劃**（`PhotoCullRE` vs `PhotoCullGeRE` & `PhotoCullGeRE Studio` 三層功耗架構與波次路線） | [`docs/zh-TW/02-photocull-family.md`](docs/zh-TW/02-photocull-family.md) |
| **Part III** | **跨端互通契約、四大工程鐵律與精簡倉庫矩陣**（`Schema 2` 接力、`Protocol v1.1+` 隔離與 5 公開主倉架構） | [`docs/zh-TW/03-interop-and-principles.md`](docs/zh-TW/03-interop-and-principles.md) |
| **Part IV** | **全節點開發編年史與架構演進思考（`M0 – M6`）**（記錄從 `2026-11-10` 至今每一次重大修改背後的工程思考與取捨） | [`docs/zh-TW/04-chronicle-and-decisions.md`](docs/zh-TW/04-chronicle-and-decisions.md) |

---

## 第一部分 · 全鏈路攝影工作流生態（Full-Workflow Ecosystem）

圍繞個人攝影師、小微工作室乃至商業拍攝團隊的真實作業節奏，整套配套專案拆分為四個鬆耦合環節，每個環節皆可獨立安裝使用，並透過標準公開檔案或本機隔離協定按需銜接：

```mermaid
flowchart LR
    P1["1. 前期企劃與現場排程<br/>portrait-guidance<br/>(離線四語 Web)"]
    P2["2. 核心選片與數位暗房<br/>PhotoCull 家族<br/>(行動 / 低功耗桌面 / NVIDIA 工作站)"]
    P3["3. 物理光譜底片暗房<br/>GeRE-Film 2.0<br/>(GPLv3 獨立行程 · 僅 Mac + Win)"]
    P4["4. 成品輸出<br/>社群分享 / 離線報告 / 16-bit 成片 /<br/>Capture One · Lightroom 銜接"]

    P1 -- ".plan.json 依鏡歸組" --> P2
    P2 -- "OS 原生開啟 / Protocol v1.1+" --> P3
    P2 -- "XMP / Link / 成片與報告" --> P4
    P3 -- "單張 / 拼接長卷 / 看片台整頁" --> P4
```

| 生態環節 | 專案名稱 | 平台與形態 | 目前狀態 | 角色邊界與近期規劃 |
| :--- | :--- | :--- | :---: | :--- |
| **① 前期企劃** | **[人像企劃指導](https://github.com/Hastin-moe/portrait-guidance)** (`portrait-guidance`) | 跨平台純標準函式庫離線 Web（中/英/日/韓） | 公開 `0.4.0` 收尾 | 管理模特兒、情緒板、動作庫、分鏡、場地圖、機位 3D 預覽、時間軸、光比與企劃書 PDF 匯出；匯出 `.plan.json` 供選片結果依鏡頭歸組。下一步規劃：**T15 Profoto 燈具目錄**、**T16 Sekonic L-858D 測光匯入** |
| **② 核心選片與調色** | **PhotoCull 家族**（詳見下方第二部分） | 手機/平板 + 低功耗雙端筆電 + 高功耗 Win NVIDIA 工作站 | 多端並行推進 | 承擔從外拍插卡快篩到桌面重算力精篩、調色與匯出的全階段核心工作，內部依功耗與硬體細分為三層獨立產品線 |
| **③ 物理光譜底片** | **`GeRE-Film 2.0`** *(待公開)* | **僅 macOS (Apple Silicon Metal) + Windows 11 (CUDA)**，獨立原生視窗（已取消行動端） | `2.0.0-beta` 出口就緒 | 基於 `spektrafilm` 的獨立開源物理銀鹽光譜底片暗房（**GPL-3.0-or-later**），`<50 ms` 極速自啟，內建 Modern 暗房、Classic 13 種真實底片片幅與 1:1 方形看片台；與所有專有選片程式 100% 原始碼與行程隔離。待 Windows 實機驗收後推進發版 |
| **④ 公共協定與編年史** | **[PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本倉統籌)* | 純公開文件、[外掛協定 v1.1+](docs/protocols/protocol-v1.1.md) 與 [總日誌](changelog/CHANGELOG.md) | 持續公開維護 | 統一承接總規劃、跨端互通協定與 `M0 – M6` 全節點演進思考（原分散文件倉已合併歸檔） |

> 詳細展開見 [`docs/zh-TW/01-full-workflow-ecosystem.md`](docs/zh-TW/01-full-workflow-ecosystem.md)。

---

## 第二部分 · 獨立聚焦：PhotoCull 選片核心家族（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

### 架構分立聲明

**`PhotoCullRE`（RE 桌面線）** 與 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`（GeRE 家族）** 雖源自同一套早期選片原型設計，但現已正式確立為**完全獨立的並行專案，不再合併程式碼倉庫與產品形態**。跨端流向統一收口為**由隨身行動端（`PhotoCullGeRE`）單向分流至兩種不同功耗的桌面裝置層**，`PhotoCullRE` 不再保留面向行動端的反向輸出：

```mermaid
flowchart TD
    M["隨身行動層 · 3W–15W<br/>PhotoCullGeRE<br/>iPadOS / iPhone Pro + Android<br/>(共享安全 Rust 核 · OTG 零寫護卡)"]
    L["低功耗雙端桌面層 · ≤ 140W<br/>PhotoCullRE (獨立並行專案)<br/>Windows + macOS 輕薄筆電<br/>(低記憶體峰值 · 長續航 · Capture One Link)"]
    H["高功耗 NVIDIA 工作站層 · > 140W<br/>PhotoCullGeRE Studio<br/>僅 Windows 11 · RTX 4080 / 5070 Ti+<br/>(≥ 16GB VRAM · TensorRT + 本機 VLM + 60MP CUDA)"]

    M -- "Schema 2 接力包 (cull-handoff.json)<br/>單向接力 · RE 不保留行動端輸出" --> L
    M -- "Schema 2 接力包 + 同源 Rust 核<br/>(Wave W2.0 同源接力)" --> H
```

### 三層產品線核心定位與路線圖速覽

| 維度 | **`PhotoCullGeRE`**（行動端） | **`PhotoCullRE`**（獨立低功耗桌面） | **`PhotoCullGeRE Studio`**（高功耗桌面） |
| :--- | :--- | :--- | :--- |
| **目標平台** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`, `16 KB` 對齊) | **Windows + macOS 雙端** | **僅 Windows 11 (`x86_64`)** *(已取消 macOS 支援)* |
| **功耗與硬體錨點** | **`3W – 15W`** 行動 SoC（`≥ 8GB RAM` / iPad `≥ 6GB`） | **整機總功耗 `≤ 140W`** 輕薄筆電 / Type-C PD 創作筆電（無獨顯需求） | **整機功耗 `> 140W`（`350W–1000W+`）**；**`RTX 4080` / `RTX 5070 Ti` 及以上 GPU**（`≥ 16 GB VRAM`） |
| **核心場景優勢** | 外拍現場 USB-C 讀卡機 `DCIM` 零寫快篩、四源官方 VLM 圖編細評、5 檔場景張數與 `1:1` 眼部驗焦 | 窄記憶體牆與離電/靜音場景下的高能效桌面選片、串流分塊匯出、WebGL2 編輯與 **Capture One Link** 聯機 | 基於 NVIDIA 全棧 GPU 的重型智慧篩選：`nvJPEG` + `TensorRT-RTX` 多流光學語義篩選 + `16GB+` 本機離線 VLM 萬張免 Token 細評 + 60MP 16-bit 融合 CUDA 母版 |
| **目前真實狀態** | **已上線 / 公測中**：Android `v0.9.1-rc1` 已發版；iPad/iPhone `v0.9.0-rc1` 定檔 `2026-12-31` TestFlight | **原型驗證中**：B4 編輯預覽/串流匯出與 Capture One Link 離線回歸通過，真實視窗/圖庫與原生 Win 待實測 | **階段收尾 / 評審中**：`W1.2` 離線全綠與 GPLv3 隔離完成（待 RTX 4090 實機跑驗收回執）；`W2.0/W2.5` NVIDIA 規範處於交叉評審階段 |
| **下一階段規劃** | ① iOS/iPadOS `v0.9.2`：9 檔全自動機型效能路由 + 10 項跨端同步 + Apple Vision 本機嚴選 2.0；<br/>② Android `Wave A3`：SDK 35 + 摺疊螢幕折痕感知 | **`RE-LP-1 ～ RE-LP-7` 低功耗特化**：Windows 卸除重型 CUDA 依賴瘦身、獨立設定隔離、離電/熱節流與 EcoQoS、真實 RSS 記憶體門控、初篩禁全幅軟解、內顯零空轉 | ① **`Wave W2.0`**：CUDA 12.8 淨化 + Windows 同源 Rust 核 + `nvImageCodec` + `TensorRT-RTX` 四聯（含 `SigLIP-2`）+ 行動接力同步；<br/>② **`Wave W2.5`**：16GB 顯存分時互斥 + 本機離線 VLM 邊車；<br/>③ **`Wave W3.0`**：雙螢幕 10-bit 監看、多卡 DIT 與聯機即拍即篩 |

> 完整對比與各波次詳細拆解見 [`docs/zh-TW/02-photocull-family.md`](docs/zh-TW/02-photocull-family.md)。

---

## 第三部分 · 全節點開發編年史與核心演進思考（`M0 – M6`）

所有架構定案都不是憑空畫出來的，而是自 `2026-11-10` 至今在真實拍攝與多端實機測試中一次次推翻假設、收斂邊界的結果。下表濃縮全部 8 個關鍵節點與**每次修改背後的真實思考**：

| 節點與日期 | 關鍵變化 | 當時的思考與決策動因 |
| :---: | :--- | :--- |
| **`M0`**<br/>`11-10 ～ 11-22` | `Photo-cull-RE` 原型（`v1.2 – Pre-A`）、轉私有並拆離 GPLv3 底片外掛（`1.0-beta`） | 本機先篩硬傷、AI/人工定高分省 Token 且不吹糊片；底片依賴 GPLv3 必須盡早做行程級隔離；原片不可重拍，立下不動像素只寫邊車底線 |
| **`M1`**<br/>`11-23 ～ 11-29` | Apple Silicon `S0–S3` 異質重構、四段純銀鹽底片、`DCIM` 零寫入與 CIE `L*` 18% 灰暗房 | 拒絕拿頂配機寫死高並行，以 8GB M1 為流暢底線；去彩噪+純銀鹽顆粒消除高感髒感；中性灰階防止介面色偏干擾白平衡判斷 |
| **`M2`**<br/>`12-02` | Windows 11 + NVIDIA CUDA 移植底座、大小核排程與 Edge WebView2 宿主 | 不把 macOS 邏輯硬搬 Windows；尊重獨立顯存與大小核拓撲，同時保留無 NVIDIA 顯卡 PC 的 CPU 平滑回退 |
| **`M3`**<br/>`12-06` | 9 組單次融合 NVRTC CUDA 核心、960px 並行 YuNet、Classic 13 種真實物理片幅與三輪審計 | 60MP 影像在顯存內單次融合才能吃滿頻寬且對齊跨平台色彩；把真實物理毫米片幅傳給光譜引擎，於線性空間無損裁切還原物理底片感 |
| **`M4`**<br/>`12-07 ～ 12-09` | `GeRE-Film 2.0` 徹底脫離外掛自啟動（`49.3 ms` 冷啟 `200.8×` 提速）、三階段沖印罐與 1:1 看片台 | 寄生在選片外掛槽裡既拖慢冷啟又增加耦合；完全獨立自啟動並僅留鬆耦合協定，才同時釋放體驗與 GPLv3 邊界清晰度 |
| **`M4.5`**<br/>`12-20 ～ 12-23` | 取消行動端底片計畫、`GeRE-Film.app` 瘦身 `68%`、沉澱 `Schema 2` 接力與凍結契約（並探索過短期合倉） | 行動端硬跑全光譜底片得不償失；雖然合倉構想 5 天後被更清晰的分立架構取代，但此階段逼出的凍結契約、`content_id` 與 101 檔半分展示成為全生態互通基石 |
| **`M5`**<br/>`12-23 ～ 12-27` | 純安全 Rust 光學核三層拆分（零 `mmap` / 條帶削峰 / `16 KB`）、行動端 `v0.9.0-rc1` 雙旗艦閉環 | 用一份安全 Rust 核同時解決 JVM GC 卡頓、8GB 記憶體峰值與三端同分；拒絕拉伸手機 UI 給平板而是單做 iPadOS LightTable Studio；實機暴露的 iCloud 阻塞與 256GB 滿載壓力倒逼出輕量拉取、四級儲存熔斷與 `24/48/72h` 自動清理 |
| **`M6`**<br/>`12-28 ～ 12-29` | 確立 RE/GeRE 獨立並行與 `140W` 功耗三層分層（取消 Mac Studio）、Android `v0.9.1-rc1` 上線、iPhone `v0.9.2` 本機嚴選 2.0 定稿、收口行動端單向流向雙桌面層與 5 倉精簡 | 按 `140W` 物理功耗而非 OS 切分才能讓輕薄筆電極簡省電、`RTX 4080/5070 Ti+` 滿血釋放；取消 RE 面向行動端輸出徹底砍斷循環耦合；用全自動機型路由取代手動記憶體按鈕、用原生 ANE 替代純 CPU 簡算，並將 14 個分散倉精簡至 5 個零重疊公開主倉 |

> 完整節點詳檔與 10 項核心架構決策反思表（`ADR-01 ～ ADR-10`）見 [`docs/zh-TW/04-chronicle-and-decisions.md`](docs/zh-TW/04-chronicle-and-decisions.md)；完整里程碑日誌見 [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md)。

---

## 精簡後的全生態 GitHub 倉庫導覽（方案 A · 零冗餘零死鏈）

為根治多倉分散、口徑漂移與失效外鏈，全生態核心公開倉精簡收斂如下（被合併及退役的舊倉已統一轉私有並歸檔）：

| 倉庫 | 定位 | 可見性 | 授權 / 狀態 |
| :--- | :--- | :---: | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本倉)* | 全鏈路生態與 PhotoCull 家族唯讀總規劃、[公開協定](docs/protocols/protocol-v1.1.md)與[全節點編年史](changelog/CHANGELOG.md)（五語） | Public (唯讀) | 文件 CC BY 4.0 · **活躍** |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | `PhotoCullGeRE` 行動端公測入口、[Pages 宣傳頁](https://hastin-moe.github.io/PhotoCull-GeRE/)、隱私權政策與 Android 簽章 APK | Public | 專有軟體 / 文件 CC BY 4.0 · **公測中** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | `PhotoCullRE` 獨立並行低功耗雙端桌面（`≤140W`）概念、架構與工程驗證展示倉 | Public | 專有軟體（僅展示文件）· **活躍** |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | `PhotoCullGeRE Studio` 僅 Windows 11（`>140W` · `RTX 4080 / 5070 Ti+`）公開文件與基準倉 | Public | 專有授權 · **活躍** |
| **`GeRE-Film`** *(待雙端驗收後公開)* | `GeRE-Film 2.0` 獨立自啟動物理光譜底片暗房（Mac Metal + Win CUDA，與專有程式嚴格隔離） | 即將公開 | **GPL-3.0-or-later** · `2.0.0-beta` 就緒 |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 前期人像拍攝企劃、場地圖、燈位光比與現場進度工具（獨立配套專案） | Public | 獨立配套 · `0.4.0` |

> **歸檔與私有說明**：已合併/退役的歷史倉（`GeRE-Studio`、`GeRE-Changelog` 等）及各專有核心原始碼倉皆已轉為私有或封存；公開留存的歷史唯讀歸檔倉僅保留 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（GPLv3 合規留存）與 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（早期原型追溯），詳見 [`docs/zh-TW/03-interop-and-principles.md`](docs/zh-TW/03-interop-and-principles.md)。倉庫結構見 [`仓库说明.md`](仓库说明.md)，授權隔離聲明見 [`LICENSE.md`](LICENSE.md)。
