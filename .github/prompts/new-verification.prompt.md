---
agent: verification
description: "新しい検証記事を作成して関連ファイルを更新する"
---

以下のテーマで新しい検証記事を作成してください。

**検証テーマ**: ${input:検証テーマを記述してください（例: Entra Private Access の ILA 動作検証、Sentinel のカスタム分析ルール作成）}

## 実行してほしいこと

1. `verification/_template.md` をベースに検証記事を作成
2. ファイル名: `YYYYMMDD-slug.md` (今日の日付 + テーマに基づく英語スラッグ)
3. 配置先: `verification/YYYY-MM/`
4. 以下のセクションを埋める:
   - ヘッダーテーブル (日付、ステータス=進行中、カテゴリ、関連サービス、関連 VM)
   - 目的 (テーマから推測して記述)
   - 背景 (関連技術の簡潔な説明)
   - 前提条件 (ラボ環境の既存構成から該当するものをチェック)
   - 検証手順 (Phase 分けで構成)
5. `journal/YYYY-MM.md` に作成した旨を追記
6. 必要に応じて `TODO.md` に項目を追加
7. 記事末尾に関連ドキュメントテーブルを追加

## 参考情報

ラボ環境の基本構成は `.github/copilot-instructions.md` を参照。
検証記事の規約は `.github/instructions/verification.instructions.md` を参照。
