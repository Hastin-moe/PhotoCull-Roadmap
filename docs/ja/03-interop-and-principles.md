# Part III · クロスデバイス連携契約・4 大設計鉄則・全リポジトリ一覧

[概要へ戻る](../../README.ja.md) · [Part I フルエコシステム](01-full-workflow-ecosystem.md) · [Part II PhotoCull ファミリー](02-photocull-family.md) · **Part III 連携仕様と設計鉄則** · [Part IV 開発編年史と思考録](04-chronicle-and-decisions.md)

> 基準日：`2026-12-29` 改訂確定 · 独立リポジトリ・独立プロセスを維持したまま**ソース結合ゼロ**でデータを安全に連携させる仕組みと、全エコシステム共通の絶対ルールをまとめます。

---

## 1. 4 つの公開インターオペラビリティ契約

`PhotoCullRE`、`PhotoCullGeRE` / `Studio`、`GeRE-Film 2.0`、`portrait-guidance` はそれぞれ独立したコードベースとプロセスで動作しつつ、実務フロー上はシームレスに接続できます：

| 連携パス | 契約・データ形式 | 方向と安全境界 | 解決する現場課題 |
| :--- | :--- | :--- | :--- |
| **1. モバイル → デュアルデスクトップ片方向ハンドオフ** | **`Schema 2` `cull-handoff.json`**（位置非依存ストリーミング `content_id` + 手動採点時のメンバー別 `member_sha256`） | `PhotoCullGeRE` → `PhotoCullRE` *(片方向入力；**RE はモバイル向け逆方向出力を非保持**)*；<br/>`PhotoCullGeRE` → `PhotoCullGeRE Studio` *(`Wave W2.0` 同源ハンドオフ)* | 現場でスマホ/iPad に付けたピック・除外・手動スコアを、省電力または高電力デスクトップへカード照合のうえ安全に引き継ぎ、元データ不変更と別カード同名衝突防止を両立 |
| **2. GeRE ファミリー「評価モード」** | **GeRE 自社書き出しフォルダ読取専用再評価** | `PhotoCullGeRE`（および同系統 `Studio`）書き出しフォルダ → モバイル評価モード *(非 `PhotoCullRE` 依存)* | GeRE 自身の書き出し済みフォルダを通常セレクトから隔離し、モバイル「評価モード」で除外なしに別モデル・別意図で再講評 |
| **3. セレクト本体 → 独立フィルム暗室** | **OS ネイティブファイル起動 / 任意 `Protocol v1.1+` ローカル橋渡し** | `PhotoCullRE` / `PhotoCullGeRE Studio` → `GeRE-Film 2.0` | ローカル読み取り専用パスまたは一意 `batch_id` リストと受領応答のみを交換。別プロセス・別設定領域でソースやパッケージの混在を完全に遮断 |
| **4. 撮影企画 → カット別セレクト分類** | **`.plan.json` カット時間帯マニフェスト** | `portrait-guidance`（`S8` 進行ボード）→ `PhotoCull` 結果（Schema 1/2 対応） | 各カットの実撮影時間帯とタイムゾーンからセレクト結果を自動グルーピングし、合格カット不足を即座に特定 |

> クロスデバイス採点一貫性：全系統は凍結仕様 `gere-contract-v1.json` を数学的基準とし、UI 表示は 0.5 点刻み（`display_score`）へ統一しつつ、内部精度・XMP 星変換・ハンドオフ伝送値の互換性を維持します。

---

## 2. 全エコシステム共通の 4 大設計鉄則

### 1. カメラ記録カード（`DCIM`）100% ゼロ書き込み鉄則
- モバイル・タブレット・macOS・Windows を問わず、カメラカード上（パスに `DCIM` 階層、またはボリューム直下に `DCIM/` を含む）の素材に対して、**あらゆる入口（セレクト・キャッシュ・レポート・`.xmp`・フィルム試現・Capture One Link）から 1 バイトも書き込まない**ことを絶対原則とします。
- キャッシュ・ログ・書き出し成果物・ハンドオフファイルはすべてローカル隔離領域へ自動リダイレクトし、生パスとシンボリックリンク解決後パスの両方を検証します。
- 端末内ギャラリー整理時は OS 標準の確認ダイアログ経由で **30 日「最近削除した項目 / ゴミ箱」** への移動のみを許可します。

### 2. GPLv3 厳格分離鉄則
- 商用ソフトウェア（`PhotoCullRE`、`PhotoCullGeRE`、`PhotoCullGeRE Studio`、`portrait-guidance`）と GPLv3 オープンソース群（`GeRE-Film`、`GeRE-Film-Legacy`、`spektrafilm`）は **100% 独立リポジトリ・独立プロセス・独立インストーラ**を維持し、1 行の直接 `import` も同一パッケージ同梱も行いません。
- GPLv3 デスクトップ配布物には必ず `LICENSE` と上流ライセンス表示を同梱し、Windows パッケージへの NVIDIA 専有 CUDA DLL 同梱を厳禁します。

### 3. ローカルファースト＆仲介ゼロの公式 API 直結
- ローカル光学セレクト、連写グルーピング、現像レンダリング、スペクトルフィルム計算は 100% オフライン実行、テレメトリ送信ゼロを原則とします。
- 任意のクラウド AI 講評を有効化した場合のみ縮小プレビューをユーザー自身の公式 API キーで直接送信（モバイルは **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** の 4 社公式限定、デスクトップはこれに加えてオフラインローカル VLM を計画）し、仲介上乗せや強制アカウント登録を排します。

### 4. CIE `L*` 無偏色ダークルーム＆実機ハードウェア適応
- レビュー画面は CIE `L*` 中性グレー（純黒 `#111111` と 18% 反射率校正グレー `#777777`）を貫き、ホワイトバランス判断を歪める色味を排除します。
- 単一ハイエンド開発機前提の固定値設計を行わず、`8GB` スマホ/ノート・`16GB` iPad から `RTX 4080 / 5070 Ti / 4090 / 5090` ワークステーションまで実メモリ・VRAM・コア数・電源・熱状態に応じて動的に最適化します。

---

## 3. 精選エコシステム・リポジトリマトリクス（重複ゼロ・リンク切れゼロ）

初期のリポジトリ分散と記述ズレを解消するため、公開窓口を以下の現役リポジトリへ集約し、統合・退役した旧リポジトリは非公開アーカイブへ移行しました：

### 中核公開リポジトリ

| リポジトリ | 領域 | 公開範囲 | ライセンス | 役割 |
| :--- | :---: | :---: | :--- | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(本リポジトリ)* | 総合計画・編年史 | Public (読取専用) | 文書 CC BY 4.0 | 5 言語読み取り専用の総合ロードマップ・[プロトコル v1.1+](../protocols/protocol-v1.1.md)・[総合履歴](../../changelog/CHANGELOG.md)ハブ |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | モバイル携帯層 | Public | 商用 / 文書 CC BY 4.0 | `PhotoCullGeRE` モバイル公開ベータ、GitHub Pages、プライバシーポリシー、署名済み APK |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 省電力デスクトップ | Public | 商用（公開文書のみ） | `PhotoCullRE` デュアル OS（`≤140W`）省電力コンセプト・アーキテクチャ・検証展示 |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | 高電力デスクトップ | Public | 商用 | `PhotoCullGeRE Studio` Windows 11 専用（`>140W`・`RTX 4080 / 5070 Ti+`）公開文書＆ベンチマーク |
| **`GeRE-Film`** *(両端検証後に公開予定)* | 物理スペクトルフィルム | 公開予定 | **GPL-3.0-or-later** | `GeRE-Film 2.0` 独立型デスクトップ物理スペクトルフィルム暗室（Mac Metal + Win CUDA、GPLv3 厳格分離） |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 撮影前企画 | Public | 連携ツール | オフライン 4 言語ポートレート撮影企画ツール（`0.4.0`） |

### 非公開アーカイブと公開維持アーカイブ

- **統合・退役済み非公開アーカイブ（公開リンク非掲載）**：`GeRE-Studio`（旧 macOS 基盤、macOS Studio 終了）、`GeRE-Changelog`（本リポジトリへ統合済み）、`GeRE-Studio-Core`（旧 Mac ソース）および各商用コアソースリポジトリ。
- **公開維持の読み取り専用アーカイブ**：[`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（旧 1.0 プラグイン、GPLv3 コンプライアンス保持のため公開維持）および [`Hastin-moe/Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（初期 `Pre-A` 原型沿革）。
