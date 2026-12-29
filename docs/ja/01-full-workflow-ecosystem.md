# Part I · フルワークフロー写真エコシステム総合計画

[概要へ戻る](../../README.ja.md) · **Part I フルエコシステム** · [Part II PhotoCull ファミリー](02-photocull-family.md) · [Part III 連携仕様と設計鉄則](03-interop-and-principles.md) · [Part IV 開発編年史と思考録](04-chronicle-and-decisions.md)

> 基準日：`2026-12-29` 改訂確定 · 対象範囲：撮影前プランニング、現場高速セレクト、デスクトップ現像、物理スペクトルフィルム処理、多様な出力までの全周辺ツール群（個人フォトグラファー・小規模スタジオ・商用チーム共通対応）。

---

## 1. 設計ビジョン：巨大単一アプリではなく、役割特化の疎結合ツール群へ

実際の写真制作は、個人の日常撮影・小規模スタジオから商用チームまで、多様な規模と計算資源を横断します。撮影前はデスクトップでスタジオ配置図・光比・カット割を整理し、撮影現場ではスマホやタブレットからカメラカードに一切書き込まずに高速チェックを行い、デスクトップでは `≤ 140W` の携帯ノート PC で静かに仕上げる場合も、`> 140W` の RTX ワークステーションで大量の高画素素材や 60MP 16-bit フィルムシミュレーションを回す場合もあり、最後は SNS 共有・オフラインレポート・16-bit 書き出し・外部ソフト連携へ柔軟に出力できます。

そのため本エコシステムでは、**すべてを 1 つの肥大化したアプリに押し込むのではなく**、単体完結する 4 つの独立ステージに分離し、**公開ファイル仕様とローカル分離プロトコル**で緩やかに連携させます：

```mermaid
flowchart TD
    subgraph S1["ステージ 1 · 撮影前プランニング ＆ 現場進行"]
        PG["portrait-guidance<br/>モデル / ムードボード / ポーズ集 / カット割 / 配置図 / 3Dプレビュー / 光比 / 進行ボード"]
    end

    subgraph S2["ステージ 2 · 中核セレクト ＆ デジタル暗室 (PhotoCull ファミリー)"]
        MOB["PhotoCullGeRE (3W–15W モバイル)<br/>iPadOS / iPhone Pro + Android"]
        RE["PhotoCullRE (≤140W 省電力デュアルOS)<br/>Windows + macOS ノートPC"]
        STU["PhotoCullGeRE Studio (>140W NVIDIA)<br/>Windows 11 · RTX 4080 / 5070 Ti+"]
    end

    subgraph S3["ステージ 3 · 独立物理スペクトルフィルム暗室 (GPLv3 分離)"]
        FILM["GeRE-Film 2.0 (macOS + Windows 専用)<br/>Modern 暗室 · Classic 13 フォーマット · 1:1 ライトテーブル"]
    end

    subgraph S4["ステージ 4 · 出力 ＆ 外部仕上げ連携"]
        EXT["SNS 共有 & アルバム / オフラインレポート / 16-bit TIFF 書き出し /<br/>Capture One (Link) · Lightroom Classic (XMP)"]
    end

    PG -- "S8 から .plan.json 書き出し<br/>カット撮影時間帯ごとに自動分類" --> RE & STU
    MOB -- "Schema 2 cull-handoff.json<br/>モバイルから 2 系統デスクトップへ片方向連携" --> RE & STU
    RE & STU -. "OS ネイティブ起動 / 任意 Protocol v1.1+<br/>(独立プロセス・ソース結合ゼロ)" .-> FILM
    MOB --> EXT
    RE & STU --> EXT
    FILM --> EXT
```

---

## 2. 各周辺プロジェクトの役割とロードマップ

### 1. 撮影前企画・現場進行：`portrait-guidance`

- **役割**：スタジオ・ロケーション双方のポートレート撮影に向けたオフライン企画ワークベンチ。モデル情報と入り時間、参照ポイント付きムードボード、再利用可能なポーズライブラリ、シーン継承型カット表、光束角・15° 刻み相対角を備えた俯瞰配置図、20mm 3D カメラプレビュー、自動バッファ付きタイムライン、光比試算・実測対照（`EX`）、現場進行ボード、印刷用 PDF 香盤表を 1 つの構造化データで一元管理します。
- **技術特性**：
  - Python 標準ライブラリ＋ビルド不要ネイティブ ES モジュールのみで構成、100% オフライン・外部 CDN ゼロ；
  - **中 / 英 / 日 / 韓** 4 言語対応、自動保存・80 ステップのアンドゥ/リドゥ・版スナップショット対応；
  - プライバシー配慮：モデル連絡先・ギャラ・事務所契約情報は標準で書き出し対象外とし、身分証番号入力欄も設けません。
- **セレクト工程との接続**：現場進行ボード（`S8`）が各カットの実撮影時間帯とタイムゾーンを `.plan.json` に書き出し、付属の標準ライブラリ CLI ツールで `PhotoCull` のセレクト結果（Schema 1/2 ＆ RAW+JPEG ペア対応）をカット別に自動グルーピングし、撮り直しが必要なカットを即座に可視化します。
- **現在状態と計画**：
  - **完了（`0.4.0`・[`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance)）**：S0–S9 および `EX` 光比フロー完成、`.plan.json` 分類ツール実装済み。
  - **次期計画**：
    1. **T15 · Profoto 機材カタログ**：Godox / Aputure / Broncolor に続くストロボ＆モディファイア追加；
    2. **T16 · Sekonic L-858D 測光インポート**：実機エクスポート書式に基づく測光データ取り込み。
  - **将来予約**：AI 講評向け `cull_brief` テンプレート連携、クライアント共有用簡易ビュー。

---

### 2. 中核セレクト＆デジタル暗室：`PhotoCull` ファミリー

全工程の中で最も処理量とデバイス幅が大きいコア領域——膨大な連写からピンボケ・目つぶり・重複カットをふるい落とし、撮影意図に沿った厳選と初期現像・納品を担います。

- **`PhotoCullRE`**（独立・省電力デュアル OS デスクトップ）と **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**（モバイル＋Windows 高電力 NVIDIA ワークステーション）の 3 階層で構成されます。
- ファミリー内部の分離定案・消費電力境界・全波ロードマップは独立章 **[Part II · PhotoCull 中核ファミリー単独計画](02-photocull-family.md)** に詳述しています。

---

### 3. 独立物理スペクトルフィルム暗室：`GeRE-Film 2.0`

- **役割**：デスクトップ専用の完全独立・自動起動型**物理銀塩スペクトルフィルム＆印画紙暗室**。**GPL-3.0-or-later** で独立公開し、Andrea Volpato 氏の [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) データシート駆動モデル（ネガ露光 → 現像カップリング → 引き伸ばし印画 → スキャン）を採用します。
- **プラットフォーム明確境界（`2026-12-23` 再定義）**：
  - **macOS（Apple Silicon `MLX Metal` + `CoreImage RAW`）と Windows 11 x64（`CuPy CUDA` + `NVRTC`）専用**（双方でタイル分割 CPU フォールバック完備）；
  - **Android / iPadOS 向けモバイル版フィルムプラグイン計画は正式廃止**。現場セレクトをデスクトップへ引き継いだ後にデスクトップ暗室で現像する構成に統一します。
- **3 つの暗室モードと 10× 独立アーキテクチャ**：
  1. **Modern モード**：1 枚単位の高速現像、8 銘柄コンタクトシート比較、長押し A/B 比較、露出ロック、1:1 等倍ビューア；
  2. **Classic フィルムロールモード**：**13 種の実フォーマット**（135 ハーフ/フル/XPan、120 `645`〜`6×17`、大判 `4×5`・`8×10` 両面ホルダー）をリニア ProPhoto 空間で無劣化トリミングし実ミリ寸法で粒子スケールを計算。単体仕上がり・連結ロール（`64,000 px` 安全上限付き）・4 列ライトテーブル一括出力に対応；
  3. **1:1 スクエアライトテーブル**：滑らかな拡大・移動、赤鉛筆ピック/リジェクト、選択コマのみの現像とアーカイブシート書き出し；
  4. **10× 独立設計**：`< 50 ms` 標準ライブラリ冷起動、`pywebview` 独立ネイティブウィンドウ、常駐 GPU カーネル、3 段有界パイプラインにより 8GB Apple M1 でも定常メモリ `< 250 MB` を維持。
- **現在状態と計画**：
  - **完了（`2.0.0-beta` 出力準備完了）**：独立ネイティブウィンドウ実装、macOS `GeRE-Film.app` を `347.3 MB`（zip `127.7 MB`）まで無劣化軽量化、5 言語 UI と GPLv3 完全隔離（Windows ビルドへの NVIDIA 専有 DLL 同梱を厳禁）を検証済み。
  - **次ステップ**：Windows 11 + NVIDIA RTX 実機検証・macOS 実機カード零書込最終確認を経て、GitHub Releases 展開へ移行（旧プラグイン版は [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) に保管）。

---

### 4. 出力・公開仕様・外部ソフト連携

- **個人・小規模スタジオ・チーム共通の柔軟な出力**：
  - **個人・SNS クイック出力**：モバイルのワンタップ専用アルバム作成・8 経路共有・オフライン HTML/CSV レポートにより、スマホ/タブレットだけで撮影から出力まで完結可能；
  - **スタジオ＆外部現像ソフト連携**：`PhotoCullRE` は独立 **Capture One Link** 経由で読み取り専用検証・プレビュー確認・アンドゥ対応星評価書き込みを提供；デスクトップ各線は非破壊 `.xmp` サイドカー（RAW）および無変更検証付き JPEG XMP で **Adobe Lightroom Classic / Bridge** へ接続しつつ、16-bit リニア ProPhoto 書き出しとオフライン HTML レポートに対応。
- **公開基盤ドキュメント（本リポジトリへ統合）**：
  - **[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)**（CC BY 4.0・本リポジトリ）：総合ロードマップ、[公開プラグイン仕様 `Protocol v1.1+`](../protocols/protocol-v1.1.md)、[開発編年史と思考録](04-chronicle-and-decisions.md)、および[総合変更履歴](../../changelog/CHANGELOG.md)の唯一の読み取り専用ハブ（旧分散文書リポジトリは統合・非公開アーカイブ化）。

---

## 3. エコシステム全体フェーズ表

| フェーズ | 時期 / マイルストーン | 主要目標 | 状態 |
| :---: | :--- | :--- | :---: |
| **Phase 1** | 完了済みベースライン（`2026-12-28` まで） | RE / GeRE 独立並列および 3 階層消費電力境界を確立；`PhotoCullGeRE` Android `v0.9.1-rc1`・Pages 公開；`GeRE-Film 2.0-beta` macOS 軽量化と `PhotoCullGeRE Studio W1.2` オフライン収束完了 | **完了** |
| **Phase 2** | 直近デリバリー（`2026-12-31` 〜 `2027 Q1`） | `PhotoCullGeRE` Apple Universal TestFlight 開始＆ `v0.9.2` ローカル厳選 2.0 実装；`PhotoCullGeRE Studio` RTX 4090 実機基準取得＆ `Wave W2.0` 着手；`PhotoCullRE` `≤ 140W` 省電力特化＆ Capture One 実機検証；`GeRE-Film 2.0` Windows 実機受入 | **進行中 / レビュー中** |
| **Phase 3** | 中長期展開（`2027 Q1 – Q2`） | `PhotoCullGeRE Studio` `Wave W2.5`（16GB VRAM 時分割ローカル VLM）＆ `Wave W3.0`（デュアル 10-bit 監看 / 複数カード DIT / テザー即時セレクト）；Android `Wave A3`（SDK 35 + 折りたたみ対応）；`portrait-guidance` Profoto・L-858D 対応 | **計画中** |
