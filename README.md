# PROMPT ATELIER

ATELIER 04 の新しいアプリ。画像生成AI（Midjourney / niji journey / PixAI / GPT）に渡すプロンプトを、日本語の選択肢から組み立てるための設計スタジオ。画像生成やAI APIは使わず、日英辞書とテンプレートで文章を生成します。

- 企画・設計：GPT（仕様は Notion「ATELIER 04｜PROMPT ATELIER 管理ページ」）
- 実装：Muse
- 構成：GitHub Pages（静的サイト）＋ Supabase（認証・DB・Storage、STEP 3 で導入予定）

## 現在の状態（試用版）

- 表紙（原本PNG）＋トップ（01〜05の索引）
- 01 CREATE：カテゴリ選択から日英プロンプトを生成。AI別パラメータ、比率、ネガティブ、LOCK、RANDOM、CLEAR、複数人（A/B）、自由入力（未翻訳は青字で明示）
- 02 EDIT：参考画像への役割付与、部位ごとの変更／維持、QUICK EDITプリセット、修正の強さ、指示文の日英生成
- 04 ARCHIVE：端末内（localStorage）に保存、COPY / REUSE / 削除（STEP 3 で Supabase 同期へ移行）
- 03 CHARACTER / 05 SETTINGS：STEP 3〜4 で実装

## ファイル

- `index.html` — 本体（単一ファイル）
- `assets/cover.png` — 表紙の原本（アプリアイコンの原画を兼ねる）
- `assets/icon-512.png` / `icon-192.png` / `apple-touch-icon.png` / `favicon-32.png` — 原本から生成したアイコン
