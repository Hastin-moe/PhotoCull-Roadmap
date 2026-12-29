# PhotoCull Roadmap · フルワークフロー写真エコシステム ＆ PhotoCull ファミリー総合計画

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

> **読み取り専用ロードマップポータル（Read-Only Portal）**  
> 本リポジトリは公開向けの**読み取り専用・総合設計およびロードマップ案内所**です（Issues / Wiki / Projects は無効化、デフォルトブランチ保護済み、外部 PR は受け付けず、プロジェクト所有者のみが定期的に更新します）。**公開用の企画・アーキテクチャ文書のみ**を収録しており、プロプライエタリなソースコード、内部スコア閾値、実行バイナリは一切含みません。  
> 設計基準日：`2026-12-29` 改訂確定 · 最終同期：`2026-12-29`

本総合計画は、目的に応じて迷わず参照できるよう**「二部構成」**を採用しています：
1. **第 I 部 · フルワークフロー写真エコシステム**：撮影前プランニング → 現場・デスクトップでのセレクト＆現像 → 独立型物理スペクトルフィルム暗室 → 出力・仕上げ連携までの全工程を整理（個人フォトグラファー・小規模スタジオ・商用チームまで共通対応）；
2. **第 II 部 · 単独特集：PhotoCull セレクト中核ファミリー**：**完全独立の並列プロジェクト**である **`PhotoCullRE`** と **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** の 3 階層消費電力・ハードウェア境界と各波の進化計画を詳説します。

---

## 詳細ドキュメント一覧

| セクション | 主なテーマ | 日本語ドキュメント |
| :---: | :--- | :--- |
| **Part I** | **フルワークフロー写真エコシステム総合計画**（撮影前企画 → セレクト＆現像 → 物理フィルム暗室 → 公開プロトコル＆年表） | [`docs/ja/01-full-workflow-ecosystem.md`](docs/ja/01-full-workflow-ecosystem.md) |
| **Part II** | **PhotoCull 中核ファミリー単独計画**（`PhotoCullRE` vs `PhotoCullGeRE` ＆ `PhotoCullGeRE Studio` 3 階層消費電力設計とロードマップ） | [`docs/ja/02-photocull-family.md`](docs/ja/02-photocull-family.md) |
| **Part III** | **クロスデバイス連携契約・4 大設計鉄則・精選リポジトリ一覧**（`Schema 2` ハンドオフ、`Protocol v1.1+` 分離と 5 公開主リポジトリ構成） | [`docs/ja/03-interop-and-principles.md`](docs/ja/03-interop-and-principles.md) |
| **Part IV** | **全ノード開発編年史＆アーキテクチャ思考録（`M0 – M6`）**（`2026-11-10` 以降の全転換点と変更の思考過程を記録） | [`docs/ja/04-chronicle-and-decisions.md`](docs/ja/04-chronicle-and-decisions.md) |

---

## 第 I 部 · フルワークフロー写真エコシステム（Full-Workflow Ecosystem）

個人フォトグラファー、小規模スタジオ、さらに商用チームの実務リズムに合わせて周辺ツール群を 4 つの疎結合ステージに分割しています。各ツールは単体で導入・実行でき、公開ファイル形式やローカル分離プロトコル経由で必要な時だけ連携します：

```mermaid
flowchart LR
    P1["1. 撮影前プランニング・現場進行<br/>portrait-guidance<br/>(オフライン4言語Web)"]
    P2["2. 中核セレクト＆デジタル暗室<br/>PhotoCull ファミリー<br/>(モバイル / 省電力ノート / NVIDIAワークステーション)"]
    P3["3. 物理スペクトルフィルム暗室<br/>GeRE-Film 2.0<br/>(GPLv3 独立プロセス・Mac + Win 専用)"]
    P4["4. 出力<br/>SNS 共有 / オフラインレポート / 16-bit 書き出し /<br/>Capture One・Lightroom 連携"]

    P1 -- ".plan.json カット別分類" --> P2
    P2 -- "OS ネイティブ起動 / Protocol v1.1+" --> P3
    P2 -- "XMP / Link / 書き出し・レポート" --> P4
    P3 -- "単体 / 連結ロール / ライトテーブル" --> P4
```

| ワークフロー工程 | プロジェクト名 | プラットフォーム・形態 | 現在ステータス | 役割と近未来計画 |
| :--- | :--- | :--- | :---: | :--- |
| **① 撮影前企画** | **[ポートレート企画ガイド](https://github.com/Hastin-moe/portrait-guidance)** (`portrait-guidance`) | クロスプラットフォーム標準ライブラリ完結オフライン Web（中/英/日/韓） | 公開 `0.4.0` 完了 | モデル管理、ムードボード、ポーズ集、カット割、光束角・15° 相対角付きスタジオ配置図、3D カメラプレビュー、タイムライン、光比試算、PDF 香盤表出力；`.plan.json` 書き出しでセレクト結果をカット別に自動整理。計画：**T15 Profoto 機材カタログ**、**T16 Sekonic L-858D 測光インポート** |
| **② 中核セレクト＆現像** | **PhotoCull ファミリー**（下記第 II 部参照） | スマホ/タブレット + 省電力デュアル OS ノート + 高電力 Win NVIDIA ワークステーション | 3 階層並列進行中 | 現場でのカード直挿し高速セレクトからデスクトップでの高画素精査・現像・書き出しまでを担当し、消費電力とハードウェアに応じた 3 階層で構成 |
| **③ 物理スペクトルフィルム** | **`GeRE-Film 2.0`** *(公開準備中)* | **macOS (Apple Silicon Metal) + Windows 11 (CUDA) 専用**、独立ネイティブウィンドウ *(モバイル廃止)* | `2.0.0-beta` 出力準備完了 | `spektrafilm` 駆動の独立オープンソース物理銀塩フィルム暗室（**GPL-3.0-or-later**）。`<50 ms` 高速起動、Modern モード、Classic 13 実フォーマット、1:1 ライトテーブル搭載。商用アプリとは 100% 分離。Windows 実機検証後にリリース判断 |
| **④ 公開仕様＆年表** | **[PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本ハブ統括)* | 公開ロードマップ・[プロトコル v1.1+](docs/protocols/protocol-v1.1.md)・[総合履歴](changelog/CHANGELOG.md) | 継続運用中 | 総合計画・連携契約・`M0 – M6` 開発思考録を一元集約（統合済み旧文書リポジトリは非公開アーカイブ化） |

> 詳細は [`docs/ja/01-full-workflow-ecosystem.md`](docs/ja/01-full-workflow-ecosystem.md) をご覧ください。

---

## 第 II 部 · 単独特集：PhotoCull 中核ファミリー（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

### アーキテクチャ分離の明文化

**`PhotoCullRE`（RE デスクトップ系）** と **`PhotoCullGeRE` / `PhotoCullGeRE Studio`（GeRE ファミリー）** は同一の初期プロトタイプ構想と共通データ契約から出発しましたが、現在は**コードベースも製品系統も統合しない完全独立の並列プロジェクト**として確定しています。クロスデバイス連携は**モバイル層（`PhotoCullGeRE`）から 2 つの異なるデスクトップ消費電力層への片方向フロー**へ一本化し、`PhotoCullRE` はモバイル向けの逆方向出力を保持しません：

```mermaid
flowchart TD
    M["モバイル携帯層 · 3W–15W<br/>PhotoCullGeRE<br/>iPadOS / iPhone Pro + Android<br/>(共有安全 Rust コア・OTG ゼロ書き込み)"]
    L["省電力デュアルOSデスクトップ層 · ≤ 140W<br/>PhotoCullRE (独立並列プロジェクト)<br/>Windows + macOS 薄型ノート PC<br/>(低メモリピーク・静音省電力・Capture One Link)"]
    H["高電力 NVIDIA ワークステーション層 · > 140W<br/>PhotoCullGeRE Studio<br/>Windows 11 専用・RTX 4080 / 5070 Ti+<br/>(≥ 16GB VRAM・TensorRT + ローカル VLM + 60MP CUDA)"]

    M -- "Schema 2 ハンドオフ (cull-handoff.json)<br/>片方向連携・RE はモバイル出力非保持" --> L
    M -- "Schema 2 ハンドオフ + 同源 Rust コア<br/>(Wave W2.0 同源連携)" --> H
```

### 3 階層プロダクト比較とロードマップ要約

| 軸 | **`PhotoCullGeRE`**（モバイル） | **`PhotoCullRE`**（独立・省電力デスクトップ） | **`PhotoCullGeRE Studio`**（高電力デスクトップ） |
| :--- | :--- | :--- | :--- |
| **対象 OS** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`, `16 KB` アライメント) | **Windows + macOS 両対応** | **Windows 11 (`x86_64`) 専用** *(macOS 対応終了)* |
| **消費電力・ハード基準** | **`3W – 15W`** モバイル SoC（`≥ 8GB RAM` / iPad `≥ 6GB`） | **システム全体 `≤ 140W`** のノート PC / USB-C PD クリエイターノート（**外部 GPU 不要**） | **システム全体 `> 140W`（`350W–1000W+`）**；**`RTX 4080` / `RTX 5070 Ti` 以上**（`≥ 16 GB VRAM`） |
| **中核の強み** | 現場での USB-C `DCIM` ゼロ書込高速セレクト、4 社公式 VLM 講評、5 段階枚数モード、`1:1` 瞳ピント確認 | 省メモリ・静音・バッテリー駆動での持ち運びセレクト、ストリーミング分割書き出し、WebGL2 現像、**Capture One Link** | NVIDIA フルスタック GPU 支援による超高速精査：`nvJPEG` + `TensorRT-RTX` 多流解析 + `16GB+` オフラインローカル VLM + 60MP 16-bit 融合 CUDA マスター |
| **現在の検証状態** | **公開ベータ稼働中**：Android `v0.9.1-rc1` 公開済み；iPad/iPhone `v0.9.0-rc1` は `2026-12-31` TestFlight 予定 | **プロトタイプ検証中**：B4 プレビュー/分割書き出し・Capture One Link オフライン回帰合格；実 Win・実 GPU・実カタログは実機検証待ち | **節目完了 / クロスレビュー中**：`W1.2` オフライン全緑＆ GPLv3 AST 隔離完了（RTX 4090 実機確認待ち）；`W2.0/W2.5` NVIDIA 仕様をクロスレビュー中 |
| **次期フェーズ計画** | ① iOS/iPadOS `v0.9.2`：9 段階完全自動機種ルーティング + 10 項目クロス同期 + Apple Vision ローカル厳選 2.0；<br/>② Android `Wave A3`：SDK 35 + 折りたたみヒンジ対応 | **`RE-LP-1 〜 RE-LP-7` 省電力特化**：Windows 版の巨大 CUDA 依存撤去、設定ディレクトリ完全分離、AC/バッテリー＆EcoQoS 制御、実 RSS メモリゲート、一次セレクト時フル RAW 軟解禁止、待機時 iGPU 0 fps | ① **`Wave W2.0`**：CUDA 12.8 整理 + Windows 同源 Rust コア + `nvImageCodec` + `TensorRT-RTX` 4 モデル連携（`SigLIP-2` 含む）+ モバイル連携同期；<br/>② **`Wave W2.5`**：16GB VRAM 時分割制御 + オフラインローカル VLM；<br/>③ **`Wave W3.0`**：デュアル 10-bit モニター、複数リーダー DIT、テザー即時セレクト |

> 詳細は [`docs/ja/02-photocull-family.md`](docs/ja/02-photocull-family.md) をご覧ください。

---

## 第 III 部 · 全ノード開発編年史＆中核思考録（`M0 – M6`）

現在のアーキテクチャは机上の空論ではなく、`2026-11-10` 以降の実撮影と実機検証の中で何度も仮説を覆し境界を磨き上げた結果です。以下は全 8 ノードの歩みと**各変更の背後にある設計思考**です：

| ノード＆日付 | 主な変化 | 当時の思考と意思決定の背景 |
| :---: | :--- | :--- |
| **`M0`**<br/>`11-10 〜 11-22` | `Photo-cull-RE` 原点（`v1.2 – Pre-A`）、商用化と GPLv3 フィルム外掛分離（`1.0-beta`） | まずローカルで明確な失敗カットを除外し AI/手動で高評価を付けることで無駄な課金とピンボケ過大評価を防止；GPLv3 の早期プロセス分離と原データ不変更原則を確立 |
| **`M1`**<br/>`11-23 〜 11-29` | Apple Silicon `S0–S3` 異種最適化、純銀塩フィルム、`DCIM` 零書込、CIE `L*` 18% 灰暗室 | ハイエンド開発機基準の固定並列は 8GB M1 で破綻するため動的最適化へ転換；純銀塩粒子で高 ISO カラーノイズを払拭；無偏色グレーで色判断の歪みを遮断 |
| **`M2`**<br/>`12-02` | Windows 11 + NVIDIA CUDA 移植基盤、P/E コア制御、Edge WebView2 宿主 | macOS 統一メモリ設計をそのまま移植せず、専用 VRAM とハイブリッドコアをネイティブ活用しつつ非 NVIDIA 機向け CPU フォールバックを維持 |
| **`M3`**<br/>`12-06` | 9 種単一融合 NVRTC CUDA カーネル、960px 並列 YuNet、Classic 13 実フォーマット、3 回の監査 | 60MP 処理の VRAM 往復を単一融合カーネルで排除しクロスプラットフォーム色精度を一致；実ミリ寸法＋リニア空間トリミングで本物の物理フィルム感を再現 |
| **`M4`**<br/>`12-07 〜 12-09` | `GeRE-Film 2.0` 完全独立起動（`49.3 ms`・`200.8×` 高速化）、3 段現像タンク、1:1 ライトテーブル | セレクト本体への寄生は起動遅延と結合肥大を招くため完全独立アプリ化し、体験と GPLv3 境界を同時最適化 |
| **`M4.5`**<br/>`12-20 〜 12-23` | モバイル版フィルム廃止、`GeRE-Film.app` `68%` 軽量化、`Schema 2` 契約確立 *(一時的統合検討)* | モバイルの熱制約下では重スペクトル計算が不合理；統合案は 5 日後に独立並列へ方針転換したものの、この検討から凍結契約・`content_id`・101 段階 0.5 点表示が誕生 |
| **`M5`**<br/>`12-23 〜 12-27` | 純安全 Rust コア 3 層分離（ゼロ `mmap`/帯域抑制/`16 KB`）、モバイル `v0.9.0-rc1` 実機完遂 | 単一 Rust コアで JVM GC・8GB ピーク・3 端完全一致を一挙解決；iPad には引き伸ばしでなく専用 LightTable Studio を新設；実機 iCloud 停滞や 256GB 圧迫から軽量取得・4 段保護・`24/48/72h` 自動清掃を実装 |
| **`M6`**<br/>`12-28 〜 12-29` | RE/GeRE 独立並列＆`140W` 3 階層化（macOS Studio 終了）、Android `v0.9.1-rc1` 公開、iPhone `v0.9.2` ローカル厳選 2.0 確定、モバイル片方向フロー＆5 リポジトリ精選 | OS ではなく `140W` 消費電力で分けることで薄型ノートの省電力と `RTX 4080/5070 Ti+` の全開を両立；RE のモバイル出力廃止で循環結合を断絶；自動機種ルーティング＋ネイティブ ANE へ刷新し、14 リポジトリを 5 主リポジトリへ収束 |

> 詳細な各ノード記録と 10 大アーキテクチャ意思決定表（`ADR-01 – ADR-10`）は [`docs/ja/04-chronicle-and-decisions.md`](docs/ja/04-chronicle-and-decisions.md)、時系列ログは [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md) を参照してください。

---

## 精選された公開 GitHub リポジトリ一覧（重複ゼロ・死活ゼロ）

複数リポジトリ間の記述ズレとリンク切れを根絶するため、公開窓口を以下の現役リポジトリへ集約しました（統合・退役した旧リポジトリは非公開アーカイブへ移行）：

| リポジトリ | 役割 | 公開範囲 | ライセンス / 状態 |
| :--- | :--- | :---: | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本リポジトリ)* | 全エコシステム＆PhotoCull ファミリー 5 言語読み取り専用ロードマップ・[公開仕様](docs/protocols/protocol-v1.1.md)・[編年史](changelog/CHANGELOG.md) | Public (読取専用) | 文書 CC BY 4.0 · **稼働中** |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | `PhotoCullGeRE` モバイル公開ベータ、[Pages 紹介サイト](https://hastin-moe.github.io/PhotoCull-GeRE/)、プライバシーポリシー、署名済み Android APK | Public | 商用 / 文書 CC BY 4.0 · **公開ベータ** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | `PhotoCullRE` 独立並列・省電力デュアル OS（`≤140W`）デスクトップのコンセプト・設計・検証展示 | Public | 商用（文書のみ公開）· **稼働中** |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | `PhotoCullGeRE Studio` Windows 11 専用（`>140W`・`RTX 4080 / 5070 Ti+`）公開文書＆ベンチマーク | Public | 商用 · **稼働中** |
| **`GeRE-Film`** *(両端検証後に公開予定)* | `GeRE-Film 2.0` 独立型物理スペクトルフィルム暗室（Mac Metal + Win CUDA、GPLv3 厳格分離） | 公開予定 | **GPL-3.0-or-later** · `2.0.0-beta` 準備完了 |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 独立オフライン 4 言語ポートレート撮影企画・配置図・光比ツール | Public | 連携ツール · `0.4.0` |

> **アーカイブ・非公開注記**：統合・退役した旧リポジトリ（`GeRE-Studio`、`GeRE-Changelog` 等）および商用ソースリポジトリは非公開/アーカイブ化しました。公開維持される読み取り専用履歴アーカイブは [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（GPLv3 コンプライアンス保持）および [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（初期原型参照）のみです。詳細は [`docs/ja/03-interop-and-principles.md`](docs/ja/03-interop-and-principles.md)、[`仓库说明.md`](仓库说明.md)、[`LICENSE.md`](LICENSE.md) をご覧ください。
