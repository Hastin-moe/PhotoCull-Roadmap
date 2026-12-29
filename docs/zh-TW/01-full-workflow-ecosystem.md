# Part I · 全鏈路攝影工作流生態總規劃

[返回總覽](../../README.zh-TW.md) · **Part I 全鏈路生態** · [Part II PhotoCull 家族](02-photocull-family.md) · [Part III 跨端互通與工程鐵律](03-interop-and-principles.md) · [Part IV 開發編年史與演進思考](04-chronicle-and-decisions.md)

> 規劃口徑：`2026-12-29` 修訂定案 · 適用範圍：涵蓋從拍前企劃、現場快篩、桌面精修到物理光譜底片沖印與多場景成品輸出的完整配套工具鏈（個人攝影師、小微工作室與商業團隊皆適用）。

---

## 一、設計願景：用一組克制的專職工具覆蓋攝影全鏈路

攝影工作流天然橫跨多種算力、螢幕形態與使用規模——無論是個人日常創作、小微工作室外拍，還是商業拍攝團隊：拍前可以把場地圖、燈位與分鏡理順；外拍現場用手機或平板在不碰壞記憶卡的前提下快速挑片與返圖；回到桌面既可用 `≤ 140W` 輕薄筆電攜帶處理，也可用 `> 140W` 的 RTX 工作站處理大批高畫素原片與 60MP 16-bit 底片沖印，最後按需直出社群分享、離線報告、16-bit 成片或接入外部後製軟體。

因此，整個生態**不追求把所有功能塞進一個臃腫的巨石應用**，而是拆分為職責單一、互不強綁定的四個獨立環節，透過**開放檔案格式與本機隔離協定**鬆耦合銜接：

```mermaid
flowchart TD
    subgraph S1["階段 1 · 前期企劃與現場執行"]
        PG["portrait-guidance (人像企劃指導)<br/>模特兒 / 情緒板 / 動作庫 / 分鏡 / 場地圖 / 3D 機位 / 光比 / 進度看板"]
    end

    subgraph S2["階段 2 · 核心選片與數位暗房 (PhotoCull 家族)"]
        MOB["PhotoCullGeRE (3W–15W 行動端)<br/>iPadOS / iPhone Pro + Android"]
        RE["PhotoCullRE (≤140W 低功耗雙端)<br/>Windows + macOS 筆電"]
        STU["PhotoCullGeRE Studio (>140W NVIDIA)<br/>Windows 11 · RTX 4080 / 5070 Ti+"]
    end

    subgraph S3["階段 3 · 獨立物理光譜底片暗房 (GPLv3 隔離)"]
        FILM["GeRE-Film 2.0 (僅 macOS + Windows)<br/>Modern 暗房 · Classic 13 片幅 · 1:1 方形看片台"]
    end

    subgraph S4["階段 4 · 成品輸出與外部銜接"]
        EXT["社群分享 & 相簿 / 離線圖文報告 / 16-bit TIFF 成片 /<br/>Capture One (Link) · Lightroom Classic (XMP)"]
    end

    PG -- "S8 匯出 .plan.json<br/>依每鏡拍攝時段自動歸組" --> RE & STU
    MOB -- "Schema 2 cull-handoff.json<br/>行動端單向分流至雙桌面層" --> RE & STU
    RE & STU -. "OS 原生檔案開啟 / 可選 Protocol v1.1+<br/>(獨立行程 · 零原始碼耦合)" .-> FILM
    MOB --> EXT
    RE & STU --> EXT
    FILM --> EXT
```

---

## 二、生態各配套專案定位與演進規劃

### 1. 前期企劃與現場管理：`portrait-guidance`（人像企劃指導）

- **產品定位**：面向棚拍與外景人像攝影師的離線拍攝企劃工作台。把模特兒檔期與尺碼、情緒板借鏡點、跨專案動作庫、依場景繼承的分鏡表、帶光束角與 15° 檔位相對夾角的俯視場地圖、20mm 機位三維預覽、自動排程時間軸、EX 光比估算與實測對照、現場進度看板整合為一份結構化專案，並一鍵匯出給團隊或列印帶進棚裡的 PDF 企劃書。
- **技術特徵**：
  - 100% 本機離線執行、零外部 CDN、零付費依賴；僅使用 Python 標準函式庫與零建置原生 ES 模組；
  - 支援 **中 / 英 / 日 / 韓** 四語介面，自動儲存並支援 80 步復原/重做與版本快照；
  - 隱私設計：模特兒聯絡方式、費用與 MCN 合約資訊預設不進入匯出企劃書，不設身分證字號輸入欄。
- **與選片鏈路銜接**：現場進度看板（S8）紀錄每一鏡的實際拍攝時段與時區並匯出 `.plan.json`；內建純標準函式庫歸組工具可將 `PhotoCull` 輸出的選片結果（相容 Schema 1 / Schema 2 報告與 RAW+JPEG 配對）依分鏡自動歸組，便於快速發現哪一鏡尚無合格成片。
- **目前狀態與路線圖**：
  - **已完成（`0.4.0` · [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance)）**：S0–S9 與 EX 光比核心流程全部收尾，`.plan.json` 歸組腳本已就緒；
  - **近期規劃**：
    1. **T15 · Profoto 器材目錄**：補齊繼神牛、愛圖仕、Bron 之後的專業閃光燈與修飾器光學目錄；
    2. **T16 · Sekonic L-858D 測光紀錄匯入**：基於真實測光表匯出格式實現現場測光資料匯入與估算對照；
  - **中遠期預留**：`cull_brief` 拍攝期待模板與選片 AI 細評連動、客戶分享簡化檢視。

---

### 2. 核心選片與數位暗房：`PhotoCull` 家族

承擔全鏈路中耗時最重、裝置跨度最大的核心環節——從成百上千張連拍原片中剔除脫焦/閉眼/廢片，結合攝影師主觀拍攝期待完成精選與初修交付。

- 該家族由 **`PhotoCullRE`**（獨立低功耗雙端桌面線）與 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**（行動端 + Windows 高功耗 NVIDIA 工作站線）組成三層互補架構。
- 家族內部的分立定案、功耗邊界與全部波次路線詳見獨立專章 **[Part II · PhotoCull 選片核心家族總規劃](02-photocull-family.md)**。

---

### 3. 獨立物理光譜底片暗房：`GeRE-Film 2.0`

- **產品定位**：獨立自啟動、跨平台桌面專屬的**物理銀鹽光譜底片與相紙沖印暗房工作站**，以 **GPL-3.0-or-later** 獨立開源授權發布，底層由 Andrea Volpato 的 [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) 廠商資料手冊光譜模型驅動（負片曝光 → 顯影耦合 → 放大機印放 → 掃描）。
- **平台硬邊界（`2026-12-23` 重新定義）**：
  - **僅支援 macOS（Apple Silicon `MLX Metal` + `CoreImage RAW`）與 Windows 11 x64（`CuPy CUDA` + `NVRTC`）**，雙端內建分塊 CPU 兜底；
  - **正式取消 Android / iPadOS 行動端底片外掛計畫**，不在受限行動硬體上堆疊重型光譜仿真棧；行動端現場挑片經桌面接力後再進入桌面 `GeRE-Film` 沖印。
- **三大暗房模式與核心工程能力**：
  1. **Modern 現代模式**：單張快沖、8 款經典底片接觸印相小樣對比、A/B 留樣對照、鎖定測光與 1:1 局部放大檢視；
  2. **Classic 底片經典模式**：內建 **13 種真實底片片幅**（135 半格/全幅/XPan、120 `645` 至 `6×17`、大片幅 `4×5` 與 `8×10` 雙面片匣），於線性 ProPhoto 空間無損裁切並傳入真實底片物理毫米規格，統一入罐沖洗產出單張成品、拼接超長卷軸（含 `64,000 px` 安全護欄）與 4 條看片台整頁；
  3. **1:1 方形純白看片台（Light Table）**：無段縮放漫遊底片條、紅蠟筆圈選/打叉（`pick` / `reject`）、原地僅沖紅筆圈選格與檔案印樣整頁匯出；
  4. **10× 獨立架構**：純標準函式庫 `< 50 ms` 零阻塞冷啟、`pywebview` 獨立原生桌面視窗、常駐預熱 GPU 單例與三階段有界並行沖印罐（8GB Apple M1 穩態記憶體 `< 250 MB`）。
- **目前狀態與路線圖**：
  - **已完成（`2.0.0-beta` 出口就緒）**：獨立原生桌面視窗落地、macOS `GeRE-Film.app` 深度無損瘦身至 `347.3 MB`（壓縮檔 `127.7 MB`）、五語介面全覆蓋與 GPLv3 合規隔離（Windows 建置絕不捆綁專有 NVIDIA CUDA DLL）；
  - **下一步待驗收與發布**：
    1. Windows 11 + NVIDIA RTX 實機驗證 CUDA 管線、Edge WebView2 原生視窗與可攜式打包；
    2. macOS 實機 Finder 開啟方式與實體記憶卡零寫入人工終驗；
    3. 完成雙端驗收後依專案節奏推進公開版本與 GitHub Releases 分發（早期舊外掛歸檔於 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)）。

---

### 4. 成品輸出、公共協定與外部軟體銜接

- **多場景靈活輸出（個人 · 小微工作室 · 團隊通用）**：
  - **個人與社群快捷輸出**：行動端一鍵建立專屬相簿、8 管道二級分享與離線圖文報告，個人攝影師拍完即可在手機/平板閉環成片；
  - **工作室與後製軟體銜接**：`PhotoCullRE` 透過獨立 **Capture One Link** 提供唯讀核驗、預覽確認與可撤銷寫星連動；全系列桌面端支援非破壞性標準 `.xmp` 邊車（RAW）/ 無損中繼資料（JPEG）直通 **Adobe Lightroom Classic / Bridge**，以及 16-bit 線性 ProPhoto 成片與離線 HTML 選片報告包。
- **公開文件基礎設施（統一歸口本倉）**：
  - **[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)**（CC BY 4.0 · 本倉庫）：全生態總規劃、[公開外掛協定 `Protocol v1.1+`](../protocols/protocol-v1.1.md)、[全節點開發編年史與演進思考](04-chronicle-and-decisions.md)及[總更新日誌](../../changelog/CHANGELOG.md)的唯一唯讀總入口（原分散文件倉已合併歸檔）。

---

## 三、全生態階段節奏總表

| 階段 | 時間視窗 / 里程碑 | 生態關鍵目標 | 目前狀態 |
| :---: | :--- | :--- | :---: |
| **Phase 1** | 已完成基準（至 `2026-12-28`） | 確立 RE / GeRE 獨立並行與三層功耗硬體分層；上線 `PhotoCullGeRE` Android `v0.9.1-rc1` 公測與 Pages 宣傳頁；完成 `GeRE-Film 2.0-beta` macOS 無損瘦身與 `PhotoCullGeRE Studio W1.2` 離線收尾 | **已完成** |
| **Phase 2** | 近期交付（`2026-12-31` ～ `2027 Q1`） | 啟動 `PhotoCullGeRE` Apple Universal TestFlight 首批公測並推進 `v0.9.2` 本機嚴選 2.0；完成 `PhotoCullGeRE Studio` RTX 4090 實機基準與 `Wave W2.0` 啟動；推進 `PhotoCullRE` `≤ 140W` 低功耗特化與 Capture One 實機驗證；完成 `GeRE-Film 2.0` Windows 實機驗收 | **進行中 / 評審中** |
| **Phase 3** | 中遠期演進（`2027 Q1 – Q2`） | `PhotoCullGeRE Studio` 落地 `Wave W2.5`（16GB 顯存分時本機離線 VLM）與 `Wave W3.0`（雙螢幕 10-bit 校色監看 / 多卡 DIT / 聯機即拍即篩）；`PhotoCullGeRE` Android 落地 `Wave A3`（SDK 35 + 摺疊螢幕折痕感知）；`portrait-guidance` 補齊 Profoto 目錄與 L-858D 測光匯入 | **中遠期規劃** |
