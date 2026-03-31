---
agent: agent
description: "検知シナリオから KQL Hunting クエリを生成する"
---

以下の検知シナリオに対して、Microsoft Sentinel または Defender Advanced Hunting で使用できる KQL クエリを生成してください。

**検知シナリオ**: ${input:検知したいシナリオを記述してください（例: 不審な PowerShell 実行、ブルートフォース攻撃、フィッシングメールのクリック）}

## 要件

1. ラボ環境の固有値を使用:
   - テナント ID: `<your-tenant-id>`
   - AD ドメイン: `<your-ad-domain>`
   - メールドメイン: `@<your-ad-domain>`

2. クエリの出力形式:
   - Sentinel 用 (Log Analytics テーブル) と Advanced Hunting 用 (Defender テーブル) の両方を生成
   - 該当するテーブルがない場合は片方のみ

3. パフォーマンス規約に従う:
   - `where TimeGenerated >` / `where Timestamp >` を最初のフィルタにする
   - `has` を優先 (`contains` は必要な場合のみ)
   - `project` でカラムを絞り込む

4. `scripts/run_advanced_hunting.py` で実行可能な形式も提示:
   ```bash
   python scripts/run_advanced_hunting.py --query "生成したKQL"
   ```

5. KQL のコードブロックには ` ```kusto ` タグを使用すること
