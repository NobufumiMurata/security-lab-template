---
applyTo: "verification/**/*.md"
---

# 検証記事の作成・編集規約

`verification/` 配下の Markdown ファイルは検証記録です。以下の規約に従って作成・編集すること。

## ファイル配置

- パス: `verification/YYYY-MM/YYYYMMDD-slug.md`
- 画像: `verification/YYYY-MM/assets/YYYYMMDD-内容.png`
- 関連スクリプト: `verification/YYYY-MM/YYYYMMDD-slug-scripts/`

## テンプレート構造

`verification/_template.md` に基づき、以下の構造を守ること:

```markdown
# 検証: タイトル

| 項目 | 値 |
|------|-----|
| 日付 | YYYY-MM-DD |
| ステータス | 完了 / 進行中 / 失敗 / 計画中 |
| カテゴリ | Azure / Entra ID / M365 / Security / Hyper-V / その他 |
| 関連サービス | 例: Microsoft Defender for Endpoint |
| 関連 VM | 例: DC01, Client01 |

## 目的
## 前提条件
## 検証手順
### 1. 手順タイトル
### 2. 手順タイトル
## 結果
### 期待結果
### 実際の結果
### スクリーンショット
## 考察・所見
## 課題・次のアクション
## 参考資料
```

## 画像参照

- 画像は必ず `verification/YYYY-MM/assets/` に配置
- ファイル名: `YYYYMMDD-内容.png`
- Markdown 参照は **`assets/` からの相対パス**:
  - OK: `![説明](assets/20260306-scoping-filter-result.png)`
  - NG: `![説明](image-1.png)` — ルート直下に配置しない
  - NG: `![alt text](image.png)` — 自動生成名をそのまま使わない

## コードブロック

必ず言語タグを付ける:

- PowerShell: ` ```powershell `
- Python: ` ```python `
- KQL / Kusto: ` ```kusto `
- JSON: ` ```json `
- Bash / Shell: ` ```bash `
- HTTP: ` ```http `

## 未記入・確認待ちマーカー

以下の HTML コメントを使用し、追加した場合は `TODO.md` にも対応項目を追加すること:

```markdown
<!-- 記入 -->          — 未記入箇所
<!-- 要確認 -->        — 確認が必要な値
<!-- 追記: 説明 -->    — 追加情報が必要
<!-- TODO: 説明 -->    — 作業が必要
```

## 記事作成後の連携タスク

1. `journal/YYYY-MM.md` の該当日付セクションに記録を追加
2. 関連する既存ドキュメントに記事へのリンクを追加
3. `TODO.md` の関連項目を更新
