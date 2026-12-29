# Part II · PhotoCull 中核ファミリー単独計画（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

[概要へ戻る](../../README.ja.md) · [Part I フルエコシステム](01-full-workflow-ecosystem.md) · **Part II PhotoCull ファミリー** · [Part III 連携仕様と設計鉄則](03-interop-and-principles.md) · [Part IV 開発編年史と思考録](04-chronicle-and-decisions.md)

> 基準日：`2026-12-29` 改訂確定 · 本章では撮影前企画やフィルム暗室を切り離し、**PhotoCull セレクト中核ファミリー**の独立並列境界・モバイルから 2 系統デスクトップへの片方向フロー・3 階層消費電力設計・各系統のロードマップを詳述します。

---

## 1. 中核アーキテクチャ確定事項：独立並列 × `140W` 消費電力境界 × モバイル片方向連携

1. **完全独立の並列プロジェクトと片方向フロー原則**：
   - **`PhotoCullRE`** と **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** は共通の初期セレクト構想と公開データ契約を継承しつつ、**コードベース・製品系統ともに統合しない完全独立の並列プロジェクト**として確定しました；
   - **片方向クロスデバイス連携の確定（`2026-12-29`）**：クロスデバイス連携は**モバイル層（`PhotoCullGeRE`）から 2 系統のデスクトップ消費電力層（`≤ 140W` `PhotoCullRE` と `> 140W` `PhotoCullGeRE Studio`）への片方向フロー**へ一本化しました。次回開発以降、**`PhotoCullRE` はモバイル向けの逆方向出力や書き出し互換契約を保持しません**；
   - 旧 macOS 版 `GeRE-Studio` は**読み取り専用アーカイブ**へ移行し、**`PhotoCullGeRE Studio` の macOS 対応は正式終了**。macOS デスクトップ体験は独立の省電力デュアル OS プロジェクト **`PhotoCullRE`** が専任で担います。
2. **3 階層消費電力・ハードウェア境界マトリクス**：

| 階層 | 製品名 | 対象 OS | 消費電力枠・ハードウェア基準 | 計算基盤 | 設計思想 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **モバイル携帯層** | **`PhotoCullGeRE`** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`) | **`3W – 15W`** モバイル SoC（iPhone/Android `≥ 8GB RAM`、iPad `≥ 6GB RAM`、iPhone は USB 3 `10Gbps` Pro 機種ローカル保護モード限定） | 共有安全 Rust 光学コア + モバイル HW デコード / Apple Vision ANE + 4 社公式クラウド VLM | 現場直挿し高速セレクト、`DCIM` 100% ゼロ書込、片手/タブレット暗室レビュー＆デスクトップ連携 |
| **省電力デュアルOSデスクトップ層** *(独立並列)* | **`PhotoCullRE`** | **Windows + macOS 両対応** | **システム全体 `≤ 140W`** のモバイルノート（MacBook Air/Pro、Windows 内蔵 GPU 薄型ノート、`65W–140W` USB-C PD クリエイターノート、**dGPU 不要**） | 省電力 OS メディア基盤（ImageIO / Vision ANE / WIC / 軽量 CPU SIMD）+ ストリーミング分割書き出し + オンデマンド WebGL2 | 極小メモリピーク、バッテリー静音駆動、携帯ノート完結のセレクト・現像・Capture One Link |
| **高電力 NVIDIA デスクトップ層** | **`PhotoCullGeRE Studio`** | **Windows 11 (`x86_64`) 専用** | **システム全体 `> 140W`**（代表値 `350W – 1000W+` ワークステーション）；**`RTX 4080` / `RTX 5070 Ti` 以上（`≥ 16 GB VRAM`）** | `CUDA 12.8/12.9` + 同源 Rust コア + `nvImageCodec` + `TensorRT-RTX` 多流モデル + `16GB+` ローカル `FP8` VLM + 60MP 融合 NVRTC | 大量高画素の商用・スポーツ・イベント向け NVIDIA フルスタック AI セレクト＆16-bit マスター暗室 |

---

## 2. モバイル層：`PhotoCullGeRE` ロードマップ

### 1. 検証済みベースライン（Android `v0.9.1-rc1` 公開済み · Apple `v0.9.0-rc1` `2026-12-31` TestFlight 予定）

- **共有安全 Rust 光学コア**：単一ハンドル・ゼロ `mmap` で主要カメラ RAW（`.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF`）埋め込みプレビューを高速抽出し縦位置 EXIF を正確に解決；次世代 Android 向け `16 KB` ページアライメントと帯域メモリ抑制を実装済み。
- **CIE `L*` 無偏色ダークルーム UI**：
  - **Android**：Darkroom × Photomator 融合 2 画面設計、5 段階シーン枚数モード（9 枚グリッド / 旅行記録 `10–21` 動的算出 / 本編 `30` / カスタム / 全件審査）、5 段階ウィンドウ適応エンジン（狭幅・縦・スマホ横・大画面折りたたみ・タブレット）、OPPO/vivo OTG 案内、Google Pixel `DCIM/Camera/RAW/` クロスフォルダペアリング；
  - **iPadOS ＆ iPhone**：1 画面 2 ペイン「暗室処方台」、3 モード LightTable Studio（グリッド / 枠なしルーペ / 連写 2 画面同期ピント比較）、リアルタイム `1:1` 瞳光学スライス、端配置サムスクラブバー、iPhone Pro ローカル NVMe 片手モード。
- **品質優先 AI 講評と完全 Exif ガード**：**Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** の 4 社公式 HTTPS 直接接続（鍵はハードウェア暗号化、仲介なし）、撮影意図の事前入力、二通貨コスト試算＋匿名週間 API 台帳、2 段階ゼロデコード Exif ガード、さらに GeRE ファミリー自身の書き出し済みフォルダを除外なしで再講評できる **「評価モード」** を搭載。
- **ライフサイクル管理**：`24 / 48 / 72h` 自動クリーンアップ、4 段階ストレージ保護、RAW 再読込ゼロの複数セッション結合、カード別分割 `Schema 2` ハンドオフ書き出し。

### 2. 次期フェーズ計画

| 波 | 対象 | 主要計画内容 | 状態 |
| :---: | :---: | :--- | :---: |
| **`v0.9.2`（iOS/iPadOS 全面同期＆ローカル厳選 2.0）** | iPhone Pro + iPadOS | ① **9 段階完全自動 Apple Silicon ルーティング**：手動メモリ切替を廃止し、実機ハードウェアに応じて並列数・キャッシュ・4 重動的制御（低電力/熱/Jetsam/USB 帯域）を自動最適化；<br/>② **10 項目クロス同期**：Android `v0.9.1` の 5 段階枚数選択・B+C フロー＆前回レシピ即実行・横画面適応・ポートレート分野・SDR/HDR 切替を同期；<br/>③ **ローカル厳選エンジン 2.0**：Apple Neural Engine ネイティブ `Vision + CoreImage` を活用し、目つぶり・背景ピント抜けを根治、物理アンカー多軸採点・意味グラフクラスタリング・5 言語オフライン光学所見を実装 *(実機ネイティブ検証済み)* | **仕様確定・実装待ち** |
| **`Wave A3`（Android 次世代対応）** | Android スマホ / 折りたたみ / タブレット | ① `compileSdk / targetSdk = 35` へ引き上げ、Android 15/16/17 Edge-to-Edge・大画面自由リサイズにネイティブ準拠；<br/>② Jetpack `WindowManager` による物理ヒンジ回避と Samsung DeX 連続リレイアウト；<br/>③ 海外写真向け共有拡張（Google Photos / Lightroom Mobile / Quick Share） | **計画中** |

---

## 3. 省電力デュアル OS デスクトップ層：`PhotoCullRE`（独立並列プロジェクト）

### 1. 現在のベースライン（プロトタイプ検証段階）

- 公開展示リポジトリ：[`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)（初期 Pre-A アーカイブ：[`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)）。
- オフライン回帰にて単一ポート構成、ストリーミング分割 16-bit TIFF 書き出し（ピークメモリ大幅削減）、上限付きキャッシュ＆ドラッグフレーム統合、モバイル `Schema 2` `cull-handoff.json` 取り込み、macOS **Capture One Link** の読み取り専用検証・進捗・中断回復を確認済み（ネイティブ Windows、実 GPU ウィンドウ、実 Capture One カタログ書き込みは実機検証待ち）。

### 2. `≤ 140W` モバイルノート向け 7 大特化目標（`RE-LP-1 〜 RE-LP-7`）

| 番号 | 最適化テーマ | `≤ 140W` デバイスにおける価値 | 状態 |
| :---: | :--- | :--- | :---: |
| **`RE-LP-1`** | **Windows 版の重量級 CUDA・旧フィルム依存を撤去** | 数 GB の NVIDIA CUDA や未使用科学計算パッケージを外し、dGPU なし薄型ノート向けに軽量配布化（CPU AVX2 / 軽量クロスベンダー iGPU 経路） | **要件引き継ぎ済み** |
| **`RE-LP-2`** | **設定ディレクトリとロックの完全分離** | Windows・macOS の設定空間を統一分離し、同一 PC 上の `PhotoCullGeRE Studio` との競合をゼロ化 | **要件引き継ぎ済み** |
| **`RE-LP-3`** | **電源（AC / バッテリー）・熱・EcoQoS 連携スケジューリング** | バッテリー駆動・省電力モード・発熱状態を検知し Windows `EcoQoS` / macOS `QoS` で自動制御、ファンレス機でも発熱と騒音を抑制 | **要件引き継ぎ済み** |
| **`RE-LP-4`** | **実物理メモリ閉ループ制御（`8GB / 16GB` 上限）** | OS の実物理メモリ使用量に連動して並列トークンを制御し、Capture One 併用時のスワップ発生を防止 | **要件引き継ぎ済み** |
| **`RE-LP-5`** | **一次セレクト時のフル RAW ソフトウェアデコード廃止** | ゼロ `mmap` 埋め込みプレビュー抽出と HW DCT 縮小に徹して 1 枚あたり CPU 消費電力を激減、フル RAW 解像は単枚現像・書き出し時のみに限定 | **要件引き継ぎ済み** |
| **`RE-LP-6`** | **iGPU アイドル 0 fps オンデマンド WebGL2 描画** | Dirty-Flag 単フレーム描画を徹底し、静止閲覧時は CPU/iGPU をほぼ完全休止 | **要件引き継ぎ済み** |
| **`RE-LP-7`** | **省電力ベンチマーク＆非 dGPU Windows 実機完了** | 「1 枚あたり CPU ミリ秒・待機電力・iGPU 環境エンドツーエンド」の定量受入基準を確立 | **計画中** |

---

## 4. 高電力 NVIDIA デスクトップ層：`PhotoCullGeRE Studio` ロードマップ

### 1. なぜ `RTX 4080` / `RTX 5070 Ti`（`≥ 16 GB VRAM`）と `CUDA 12.8/12.9` を基準とするか

`16 GB` 高帯域専用 VRAM（Ada `sm_89` / Blackwell `sm_120`）と `300W+` 連続冷却枠は、**「多流光学・意味推論＋7B クラスローカル VLM＋60MP 16-bit リニア ProPhoto 暗室バッファ」**をシステムメモリ退避による速度低下なしで切り替える物理的分水嶺です。さらに `RTX 4090 (24GB)` / `RTX 5090 (32GB)` では並列ストリームや `14B–32B` モデルへ拡張可能。ツールチェーンは **`CUDA 12.8 / 12.9` 互換トラック**に統一し、2 世代のネイティブ互換と安定性を両立します。

### 2. `16 GB` VRAM 時分割排他ステートマシン（設計案）

各工程の重なりによる `16 GB` 超過を防ぐため、中央の `VRAMStateController` が工程間の明示的解放と空き VRAM ゲートを強制します：

```mermaid
stateDiagram-v2
    [*] --> IDLE: 起動常駐 (OS デスクトップ + WebView2)
    IDLE --> STAGE1_TENSOR_CULL: 全件高速テンソル一次セレクト (nvImageCodec + TensorRT-RTX)
    STAGE1_TENSOR_CULL --> STAGE1_DRAIN: バッチバッファと推論ストリーム解放
    STAGE1_DRAIN --> STAGE2_LOCAL_VLM: 空き VRAM 確認 -> オフラインローカル VLM 起動
    STAGE1_DRAIN --> IDLE: 4 社クラウド API または光学+意味スコア確定
    STAGE2_LOCAL_VLM --> STAGE2_DRAIN: 講評完了 / 現像遷移 -> VLM アンロード
    STAGE2_DRAIN --> IDLE
    IDLE --> STAGE3_DARKROOM_60MP: 60MP 16-bit リニア ProPhoto 融合 NVRTC 現像・書き出し
    STAGE3_DARKROOM_60MP --> IDLE
```

### 3. フェーズ別ロードマップ（`W1.2 → W2.0 → W2.5 → W3.0`）

| 波 | マイルストーン目標 | 主な技術内容 | 状態 |
| :---: | :--- | :--- | :---: |
| **`Milestone W1.2`** | **Day 3 ベンチ収束＆コンプライアンス基盤** | 2 口径ベンチマーク（マイクロカーネル vs フルセレクト管線）、9 種の融合 NVRTC CUDA 書き出しカーネル、全コード AST 静的 GPLv3 ゼロ検証、非 NVIDIA 機 CPU フォールバック、RTX 4080/5070 Ti+ 階層判定、`PhotoCullGeRE Studio` 名称統一 | **オフライン全緑・RTX 4090 実機確認待ち** |
| **`Wave W2.0`** | **モバイル同期＋NVIDIA フル GPU セレクト管線** | ① Windows 依存を `CUDA 12.8/12.9` へ整理；<br/>② モバイル同源の安全 Rust コア（`gere_core.dll`）導入で厳格モード完全一致＆高速 RAW 抽出；<br/>③ `nvImageCodec`（GPU ハイブリッド）ゼロコピーから単一融合 CUDA 前処理カーネルへ直結（RAW 二重回転根治）；<br/>④ `TensorRT for RTX` 4 モデル連携（顔検出 + 瞼開度/虹彩鮮鋭度 + 前景顕著性 + `SigLIP-2` 多言語意味一致＆重複排除）；<br/>⑤ モバイル版 `Schema 2` 片方向受信ハブ・5 段階枚数・0.5 点表示・Exif ガード・評価モードを同期 | **技術仕様 v1.0 クロスレビュー中** |
| **`Wave W2.5`** | **オフラインローカル VLM サイドカー（ゼロ課金・NDA 完全オフライン）** | ① インストーラに巨大重みを同梱せず、設定画面から VRAM に応じたモデルを検証付き導入（16GB: 7B 量子化、24–32GB: 14B/32B）；<br/>② MIT ライセンスネイティブ CUDA サイドカーを Win32 Job Object に紐づけ、異常終了時も 1 秒以内に 100% VRAM 回収；<br/>③ `VRAMStateController` による自動降格案内付きで、万枚規模イベントを従量課金ゼロで全件講評 | **技術仕様 v1.0 クロスレビュー中** |
| **`Wave W3.0`** | **高電力スタジオ専用フラッグシップ機能** | ① **デュアル 10-bit ハードウェア校正クライアントモニター**＆ ICC ソフトプルーフ；<br/>② **複数カードリーダー同時 DIT インジェスト**（コピー・チェックサム・指紋・一次セレクト・二重バックアップ・動画ハードリンク仕分け同時実行）；<br/>③ **テザー撮影ホットフォルダ即時セレクト**（シャッター後 1 秒未満で `1:1` 瞳スライス＆目つぶり警告）；<br/>④ **マルチカメラ時刻同期**、横断人物検索、熱ダレなし夜間無人バッチキュー | **計画中** |
