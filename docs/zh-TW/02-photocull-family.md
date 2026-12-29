# Part II · PhotoCull 選片核心家族總規劃（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

[返回總覽](../../README.zh-TW.md) · [Part I 全鏈路生態](01-full-workflow-ecosystem.md) · **Part II PhotoCull 家族** · [Part III 跨端互通與工程鐵律](03-interop-and-principles.md) · [Part IV 開發編年史與演進思考](04-chronicle-and-decisions.md)

> 規劃口徑：`2026-12-29` 修訂定案 · 本章專門聚焦 **PhotoCull 選片核心家族**，不混入前期企劃與獨立底片模組，清晰界定獨立並行專案關係、行動端單向分流至雙桌面層的流向約束、三層功耗邊界與各自演進路線。

---

## 一、核心架構定案：獨立並行 × `140W` 功耗分層 × 行動端單向分流

1. **專案獨立分立與單向流向原則**：
   - **`PhotoCullRE`** 與 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** 共享同一套早期選片原型理念與公開跨端資料契約，但現已正式確立為**完全獨立的並行專案，不再合併程式碼倉庫與產品形態**；
   - **跨端單向流向定案（`2026-12-29`）**：跨端接力統一確立為**由隨身行動端（`PhotoCullGeRE`）單向分流至兩種桌面裝置層（`≤ 140W` `PhotoCullRE` 與 `> 140W` `PhotoCullGeRE Studio`）**；**`PhotoCullRE` 下次開發起不再保留面向行動端的反向輸出或匯出格式相容承諾**，徹底消除獨立專案間的雙向耦合；
   - 原 macOS 版 `GeRE-Studio` 過渡基準已正式轉為**歷史唯讀封存**，**不再迭代發布 `PhotoCullGeRE Studio` 的 macOS 版本**；macOS 桌面端體驗由低功耗雙端獨立專案 `PhotoCullRE` 專職承擔。
2. **三層物理功耗與硬體邊界矩陣**（徹底消除產品線定位重疊）：

| 層級 | 產品名稱 | 作業系統 | 整機功耗包絡與硬體準入 | 核心算力支點 | 設計哲學 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **隨身行動層** | **`PhotoCullGeRE`** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`) | **`3W – 15W`** 行動 SoC（iPhone/Android `≥ 8GB RAM`，iPad `≥ 6GB RAM`，iPhone 限定 USB 3 `10Gbps` Pro 機型純本機模式） | 共享安全 Rust 光學核 + 行動硬體解碼 / Apple Vision ANE + 四源官方雲端 VLM | 外拍現場即插即篩、`DCIM` 100% 零寫入、單手/平板暗房審片與桌面接力 |
| **低功耗雙端桌面層** *(獨立並行)* | **`PhotoCullRE`** | **Windows + macOS 雙端** | **整機總功耗 `≤ 140W`** 的行動筆電（MacBook Air/Pro、Windows 內顯輕薄筆電、USB-C PD `65W–140W` 創作筆電，**無獨顯需求**） | 系統低功耗媒體引擎（ImageIO / Vision ANE / WIC / 輕量化 CPU SIMD）+ 串流分塊匯出 + 按需 WebGL2 | 極低記憶體峰值、離電長續航靜音、便攜外拍筆電全流程選片編輯與 Capture One 輕聯機 |
| **高功耗 NVIDIA 桌面層** | **`PhotoCullGeRE Studio`** | **僅 Windows 11 (`x86_64`)** | **整機總功耗 `> 140W`**（典型 `350W – 1000W+` 桌機/重型工作站）；**準入鎖定 `RTX 4080` / `RTX 5070 Ti` 及以上 GPU（`≥ 16 GB VRAM`）** | `CUDA 12.8/12.9` + 同源 Rust 核 + `nvImageCodec` + `TensorRT-RTX` 多流模型 + `16GB+` 本機常駐 `FP8` VLM + 60MP 融合 NVRTC | 面向高畫素商業/活動/體育批次作業的 NVIDIA GPU 全棧智慧篩選與 16-bit 母版暗房 |

---

## 二、隨身行動層：`PhotoCullGeRE` 規劃

### 1. 已落地能力基準（Android `v0.9.1-rc1` 已上線 · Apple `v0.9.0-rc1` 定檔 `2026-12-31` TestFlight）

- **共享安全 Rust 光學核心**：單控制代碼零 `mmap` 直提主流相機 RAW（`.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF`）內嵌全尺寸預覽並修正直拍方向；完成 `16 KB` 核心頁邊界對齊（適配新一代 Android 旗艦）與條帶記憶體削峰。
- **CIE `L*` 零偏色純暗房互動**：
  - Android 端完成 Darkroom × Photomator 融合雙頁重構、5 檔場景篩選張數下拉（九宮格 `9` / 旅行紀錄 `10–21` 動態推導 / 正片 `30` / 自訂 / 審查模式全量）、五檔自適應螢幕視窗引擎（直板/窄螢幕/橫向/大摺疊方螢幕/平板）與 OPPO/vivo OTG 供電引導、Pixel `DCIM/Camera/RAW/` 跨目錄配對；
  - iPadOS 端落地單螢幕雙欄「暗房處方台」、三態看片台（燈箱網格 / 無框看片台 / 連拍雙圖同步眼部比對）、即時 `1:1` 眼部光學切片窗與貼邊拇指半分棘輪撥條；iPhone Pro 端採用純本機 NVMe 單手暗房保護模式。
- **品質優先 AI 細評與完整 Exif 守衛**：僅直連 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 四家官方 HTTPS 介面（金鑰硬體加密、零中間商）；評前採集主觀拍攝期待，內建雙幣資費速覽與獨立匿名 API 記帳週表；支援兩級零像素解碼相機 Exif 準入守衛，並將 GeRE 自家已匯出目錄收納至首頁一級 **「評價模式 · 已匯出目錄」** 進行零淘汰重評。
- **全生命週期治理**：支援可設定 `24 / 48 / 72h` 自動清理、四級容量熔斷保護、多場次零重讀秒級合併與依來源卡拆分的 `Schema 2` 桌面接力包匯出。

### 2. 下一階段演進路線

| 波次 | 適用端 | 核心規劃目標 | 目前狀態 |
| :---: | :---: | :--- | :---: |
| **`v0.9.2`（iOS / iPadOS 全端拉齊與演算法重構）** | iPhone Pro + iPadOS | ① **9 檔全自動 Apple Silicon 機型效能路由**（取消手動記憶體檔位，依真實實體硬體自動匹配並行、快取與四重低電量/熱力/Jetsam/頻寬穩控）；<br/>② **10 項跨端體驗同步**（對齊 Android `v0.9.1` 五檔場景模式下拉、B+C 雙頁暗房與配方快車、橫向自適應、人像分野與 HDR/SDR 暗房顯示開關）；<br/>③ **本機嚴選引擎 2.0**：全面呼叫 Apple Neural Engine 原生 `Vision + CoreImage` 管線，消除閉眼盲區與背景搶焦，落地多維物理錨定評分、語義圖聚類多樣性優選與五語離線光學判詞（已完成離線實證驗證） | **方案已定稿，待編碼實施** |
| **`Wave A3`（Android 面向未來適配）** | Android 手機 / 摺疊機 / 平板 | ① 平滑升級至 `compileSdk / targetSdk = 35`，原生對齊 Android 15/16/17 Edge-to-Edge 與大螢幕縮放規範；<br/>② 接入 Jetpack `WindowManager` 實體折痕感知（大摺疊螢幕半摺/展開避開中縫與三星 DeX 自由視窗連續重排）；<br/>③ 補齊海外攝影生態快捷分享（Google Photos / Lightroom Mobile / Quick Share） | **中遠期規劃** |

---

## 三、低功耗雙端桌面層：`PhotoCullRE`（獨立並行專案）規劃

### 1. 現有基準（原型驗證中）

- 公開展示倉：[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)（早期原型封存於 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)）。
- 已於離線回歸中驗證：單連接埠桌面架構、串流分塊 16-bit TIFF 大圖匯出（顯著壓降記憶體峰值）、有界底圖快取與拖曳同幀輸入合併（Frame Coalescing）、行動端 `Schema 2` `cull-handoff.json` 接力匯入工具，以及 macOS 原始碼版與 **Capture One Link** 的唯讀核驗/分批進度/中斷恢復連動（原生 Windows、真實 GPU 視窗與真實 Capture One 圖庫寫入仍待實機驗收）。

### 2. 面向 `≤ 140W` 行動筆電的七大特化方向（`RE-LP-1 ～ RE-LP-7`）

| 編號 | 最佳化方向 | 面向 `≤ 140W` 裝置的工程價值 | 目前狀態 |
| :---: | :--- | :--- | :---: |
| **`RE-LP-1`** | **Windows 端卸除重型 CUDA 與歷史底片包袱** | 移除數 GB 級 NVIDIA CUDA 執行時期與無關科學計算套件，面向無獨顯輕薄筆電實現輕量化打包（預設 CPU AVX2 或輕量跨廠商內顯路徑） | **已立項移交** |
| **`RE-LP-2`** | **獨立設定與行程鎖實體隔離** | Windows 端與 macOS 端統一歸位獨立設定空間，確保與同機安裝的 `PhotoCullGeRE Studio` 零路徑衝突 | **已立項移交** |
| **`RE-LP-3`** | **電源感知（AC vs 電池）+ 熱狀態 + EcoQoS 排程** | 即時感知拔電、省電模式與機身熱力等級，利用 Windows `EcoQoS` 與 macOS `QoS` 自動限流降噪，讓無風扇輕薄筆電全程不燙手、不嘯叫 | **已立項移交** |
| **`RE-LP-4`** | **真實實體記憶體閉環與 `8GB / 16GB` 硬預算封頂** | 依作業系統真實實體記憶體水位動態調控分析權杖，保障 `8GB / 16GB` 筆電在同時開啟 Capture One 或瀏覽器時零 Swap 抖動 | **已立項移交** |
| **`RE-LP-5`** | **初篩階段零全幅軟解 RAW** | 初篩與審片統一走零 `mmap` 內嵌預覽直提與硬體 DCT 降採樣，大幅壓低每張圖的 CPU 毫瓦時能耗，僅單張精修/匯出按需喚醒全幅解碼 | **已立項移交** |
| **`RE-LP-6`** | **內顯零空轉按需 WebGL2 渲染** | 堅持 Dirty-Flag 按需單幀繪製，靜止看片時 CPU 與內顯近乎零喚醒 | **已立項移交** |
| **`RE-LP-7`** | **低功耗能效基準與無獨顯 Windows 實機閉環** | 建立「單圖 CPU 毫秒預算 + 靜止待機能耗 + 無獨顯內顯全鏈路」三項量化驗收線 | **規劃中** |

---

## 四、高功耗 NVIDIA 桌面層：`PhotoCullGeRE Studio` 規劃

### 1. 為何錨定 `RTX 4080` / `RTX 5070 Ti`（`≥ 16 GB VRAM`）與 `CUDA 12.8/12.9`

`16 GB` 獨立高頻寬顯示記憶體（Ada Lovelace `sm_89` / Blackwell `sm_120`）與 `300W+` 持續散熱功率，恰好跨越了桌面端**「多流高精度光學語義模型 + 7B 級本機離線視覺大模型 + 60MP 16-bit 線性 ProPhoto 暗房影格緩衝」**三階段高速切換而不觸發系統記憶體換頁掉速的硬體門檻；而 `RTX 4090 (24GB)` / `RTX 5090 (32GB)` 可進一步解鎖更高並行流與 `14B–32B` 旗艦本機模型。工具鏈統一鎖定 **`CUDA 12.8 / 12.9` 相容軌**，兼顧 Ada 與 Blackwell 原生支援及驅動穩定性。

### 2. 16 GB 顯示記憶體分時互斥狀態機（規劃架構）

為避免多階段顯存疊加擊穿 `16 GB` 實體上限，規劃引入全域 `VRAMStateController` 於三大階段之間顯式排空並校驗空閒顯存硬柵欄：

```mermaid
stateDiagram-v2
    [*] --> IDLE: 啟動常駐 (系統介面與基礎容器)
    IDLE --> STAGE1_TENSOR_CULL: 全盤高速張量初篩 (nvImageCodec + TensorRT-RTX 四聯)
    STAGE1_TENSOR_CULL --> STAGE1_DRAIN: 釋放批次緩衝與暫存推論流
    STAGE1_DRAIN --> STAGE2_LOCAL_VLM: 空閒顯存達標 -> 掛載本機離線 VLM 邊車
    STAGE1_DRAIN --> IDLE: 走雲端四源 API 或僅光學+語義直出
    STAGE2_LOCAL_VLM --> STAGE2_DRAIN: 評語完成或切入編輯 -> 卸載模型回收顯存
    STAGE2_DRAIN --> IDLE
    IDLE --> STAGE3_DARKROOM_60MP: 60MP 16-bit 線性 ProPhoto 融合 NVRTC 暗房與匯出
    STAGE3_DARKROOM_60MP --> IDLE
```

### 3. 分波次演進路線（`W1.2 → W2.0 → W2.5 → W3.0`）

| 波次 | 階段目標 | 核心技術內容 | 目前狀態 |
| :---: | :--- | :--- | :---: |
| **`Milestone W1.2`** | **Day 3 基準收尾與合規底座** | 雙口徑基準（純解碼微基準 vs 完整本機選片全鏈路）、9 組融合 NVRTC CUDA 匯出核、全倉靜態 AST 零 GPLv3 匯入門禁、非 N 卡自檢友善回退、RTX 4080/5070 Ti+ 硬體準入分級與 `PhotoCullGeRE Studio` 品牌統一 | **離線驗收全綠；待 RTX 4090 實機跑回執** |
| **`Wave W2.0`** | **跨端同源拉齊 + NVIDIA 全 GPU 初篩流水線** | ① 淨化 Windows 依賴至 `CUDA 12.8/12.9` 相容軌；<br/>② 編譯接入與行動端同源的 Windows 安全 Rust 核（`gere_core.dll`），確保嚴格模式下雙端初篩零偏差且大幅提速 RAW 預覽提取；<br/>③ `nvImageCodec`（GPU 混合解碼）零拷貝直通自訂 CUDA 前處理核（統一權威 EXIF 方向防雙重旋轉）；<br/>④ `TensorRT for RTX` 四聯模型按需級聯（人臉框 + 眼瞼開合/虹膜銳度 + 前景顯著性防背景搶焦 + `SigLIP-2` 多語語義匹配與去重）；<br/>⑤ 同步行動端 `Schema 2` 單向入站接力中樞、5 檔場景張數、半分展示、相機 Exif 準入守衛與「評價模式」 | **技術規範 v1.0 交叉評審中** |
| **`Wave W2.5`** | **本機離線 VLM 邊車（零上雲 · 零帳單 · NDA 斷網合規）** | ① 安裝包不捆綁模型權重，設定中心依顯卡顯存自動推薦下載校驗外置本機 VLM（16GB 卡推薦 7B 量化檔，24GB/32GB 可選 14B/32B）；<br/>② 基於 MIT 授權原生 CUDA 邊車服務與 Win32 Job Object 核心綁定，確保主程式意外退出時 1 秒內 100% 回收全部顯存；<br/>③ 落地 `VRAMStateController` 顯存分時互斥與不足自動降級引導，支援萬張商業活動全量零邊際成本細評 | **技術規範 v1.0 交叉評審中** |
| **`Wave W3.0`** | **高功耗桌面工作室獨佔壁壘** | ① **雙螢幕 10-bit 硬體校色客戶監看台**與完整 ICC 軟打樣（主螢幕排程評分、副螢幕全螢幕同步看片與 2–4 格 `1:1` 眼部對比）；<br/>② **多讀卡機並行 DIT 攝取台**（拷貝同時完成校驗、指紋、初篩與冷備雙寫，同碟硬連結秒級分流伴隨影片）；<br/>③ **影棚聯機熱目錄即拍即篩**（快門落碟亞秒級彈出 `1:1` 眼部切片與閉眼告警）；<br/>④ **多機位時鐘偏移自動對齊**、跨場次人物檢索與無熱降頻背景無人值守批次處理佇列 | **中遠期規劃** |
