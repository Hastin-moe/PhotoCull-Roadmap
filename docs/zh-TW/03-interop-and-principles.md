# Part III · 跨端互通契約、四大工程鐵律與全倉庫矩陣

[返回總覽](../../README.zh-TW.md) · [Part I 全鏈路生態](01-full-workflow-ecosystem.md) · [Part II PhotoCull 家族](02-photocull-family.md) · **Part III 跨端互通與工程鐵律** · [Part IV 開發編年史與演進思考](04-chronicle-and-decisions.md)

> 規劃口徑：`2026-12-29` 修訂定案 · 闡明各獨立專案如何在**零原始碼耦合、零強制綁定**的前提下實現資料順滑流轉，以及全生態共同堅守的工程底線。

---

## 一、四大公開跨端互通契約

即便 `PhotoCullRE`、`PhotoCullGeRE` / `Studio`、`GeRE-Film 2.0` 與 `portrait-guidance` 各自保持獨立倉庫與獨立行程，攝影師在真實作業中依然可以像使用同一套系統一樣順暢接力：

| 互通鏈路 | 協定 / 資料載體 | 方向與安全邊界 | 解決的真實痛點 |
| :--- | :--- | :--- | :--- |
| **1. 行動端 → 雙桌面層單向選片接力** | **`Schema 2` `cull-handoff.json`**（位置無關串流 `content_id` + 人工項按需逐成員 `member_sha256`） | `PhotoCullGeRE` → `PhotoCullRE`（單向接力，**RE 不保留面向行動端的反向輸出**）；<br/>`PhotoCullGeRE` → `PhotoCullGeRE Studio`（`Wave W2.0` 同源接力） | 外拍在手機/iPad 挑出的精選、淘汰與人工評分，回桌面插同一張記憶卡即可依原片身分精確認領並送入低功耗或高功耗桌面層，絕不竄改原片與舊報告，且防跨卡同名串分與換片誤寫 |
| **2. GeRE 體系「評價模式 · 已匯出目錄」** | **GeRE 自有匯出目錄唯讀重評協定** | `PhotoCullGeRE`（及同家族 `Studio`）已匯出目錄 → 行動端評價模式（不涉及 `PhotoCullRE`） | GeRE 自身已匯出成片自動於常規篩片中隱藏，統一歸集進行動端首頁一級「評價模式」，支援零淘汰切換模型或修改拍攝期待重新產生評語 |
| **3. 選片主程式 → 獨立光譜底片暗房** | **OS 原生檔案開啟 / 可選 `Protocol v1.1+` 本機鬆耦合橋接** | `PhotoCullRE` / `PhotoCullGeRE Studio` → `GeRE-Film 2.0` | 僅傳遞本機唯讀檔案路徑或唯一批次清單（含獨立 `batch_id` 與接收回執），雙行程各自管理設定空間與視窗，徹底杜絕原始碼與安裝包耦合 |
| **4. 拍攝企劃 → 選片結果依鏡歸組** | **`.plan.json` 拍攝時段清單** | `portrait-guidance`（S8 進度看板）→ `PhotoCull` 選片結果（相容 Schema 1/2） | 依每一鏡的實際拍攝時段與時區把選片結果自動依分鏡歸組，立刻辨識哪一鏡缺少合格成片以便安排補拍 |

> 跨端評分一致性設計：全系列底層沿用凍結契約 `gere-contract-v1.json` 保障跨端數學基準；人讀介面統一採用半分制展示（`display_score`），同時保持底層精確分值、XMP 星級對映與接力包傳輸欄位向後相容。

---

## 二、全生態共同堅守的四大工程鐵律

### 1. 相機記憶卡（`DCIM`）100% 零寫入鐵律
- 無論在手機、平板、macOS 或 Windows 上，只要原片位於相機記憶卡（路徑包含 `DCIM` 層級或磁碟區根目錄存在 `DCIM/`），**任何入口（篩選、預覽快取、報告匯出、XMP 寫入、底片試沖、Capture One Link 寫星檢查）皆嚴禁向記憶卡寫入 1 個位元組**。
- 所有快取、分析紀錄、匯出成品與接力包皆自動重新導向至本機隔離目錄；行動與桌面皆同時核驗原始路徑與解析後真實路徑，防止符號連結繞過。
- 涉及機內相簿清理時，一律僅於系統原生確認授權後移入系統「最近刪除 / 30 天回收桶」，絕不靜默永久抹除原片。

### 2. GPLv3 嚴格隔離鐵律
- 所有專有軟體（`PhotoCullRE`、`PhotoCullGeRE`、`PhotoCullGeRE Studio`、`portrait-guidance`）與 GPLv3 開源專案（`GeRE-Film`、`GeRE-Film-Legacy`、`spektrafilm`）保持 **100% 獨立倉庫、獨立行程、獨立安裝包**，嚴禁跨專案直接 `import` 一行原始碼，嚴禁打包進同一個應用程式套件。
- 分發 GPLv3 桌面應用時，隨包附帶完整 `LICENSE` 與上游光譜授權聲明；Windows 端打包嚴格禁止捆綁專有 NVIDIA CUDA DLL。

### 3. 本機優先與零中間商官方直連
- 全部本機光學初篩、連拍分組、調色渲染與光譜模擬皆 100% 於本機離線完成，預設零聯網遙測。
- 開啟雲端 AI 圖編細評時，僅傳送縮小後的預覽圖至使用者自備官方 API Key 的源頭廠商介面（行動端鎖定 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 四家官方直連；桌面端同步四源並支援本機離線 VLM），絕無第三方中轉抽成或帳號強制登入。

### 4. CIE `L*` 零偏色暗房與真實硬體自適應
- 審片與看片台介面堅持 CIE `L*` 中性灰階（純黑 `#111111` 與標準 18% 反射率校準灰 `#777777`），不疊加干擾白平衡判斷的彩色底紋。
- 各端拒絕「按單台頂配開發機寫死並行」：從 `8GB` 手機/輕薄筆電、`16GB` iPad Pro 到 `RTX 4080 / 5070 Ti / 4090 / 5090` 工作站，皆依據真實記憶體、顯存、核心數、功耗狀態與熱力等級動態自適應排程。

---

## 三、精簡後的全生態倉庫矩陣（方案 A · 零冗餘零死鏈）

為根治早期多倉分散、口徑漂移與失效外鏈，全生態對外收斂為以下零重疊的公開主倉，原合併及退役的舊倉已統一轉為私有並歸檔：

### 核心公開主倉

| 倉庫 | 所屬板塊 | 可見性 | 授權條款 | 角色說明 |
| :--- | :---: | :---: | :--- | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本倉)* | 總規劃與編年史 | Public (唯讀) | 文件 CC BY 4.0 | 唯一五語唯讀總規劃、[公開協定 v1.1+](../protocols/protocol-v1.1.md)與[全節點編年史](../../changelog/CHANGELOG.md)中心 |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | 隨身行動層 | Public | 專有 / 文件 CC BY 4.0 | `PhotoCullGeRE` 行動端公測入口、GitHub Pages 宣傳頁、隱私權政策與 Android 簽章 APK |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 低功耗桌面 | Public | 專有（僅公開文件） | `PhotoCullRE` 雙端（`≤140W`）低功耗桌面概念設計、架構與工程驗證展示 |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | 高功耗桌面 | Public | 專有授權 | `PhotoCullGeRE Studio` 僅 Windows 11（`>140W` · `RTX 4080 / 5070 Ti+`）公開文件與基準倉 |
| **`GeRE-Film`** *(待雙端驗收後公開)* | 物理光譜底片 | 即將公開 | **GPL-3.0-or-later** | `GeRE-Film 2.0` 獨立自啟動桌面物理光譜底片暗房（Mac Metal + Win CUDA，與專有軟體嚴格隔離） |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 前期企劃 | Public | 獨立配套 | 前期人像拍攝企劃指導離線四語工具（`0.4.0`） |

### 私有封存與公開留存歸檔說明

- **已合併 / 退役轉私有歸檔倉（不再對外展示連結）**：`GeRE-Studio`（舊 macOS 桌面基準，已取消 Mac Studio 支援）、`GeRE-Changelog`（內容已全部併入本倉）、`GeRE-Studio-Core`（舊 Mac 私有原始碼）及各現役專有核心原始碼倉。
- **公開唯讀歷史歸檔倉**：僅保留 [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（早期 1.0 外掛版，依 GPLv3 合規要求保持公開唯讀留存）與 [`Hastin-moe/Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（早期 `Pre-A` 原型沿革）。
