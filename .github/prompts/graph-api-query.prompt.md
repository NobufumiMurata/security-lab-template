---
agent: agent
description: "Microsoft Graph API の Python スクリプトを生成する"
---

以下の操作に対して、Microsoft Graph API を使用する Python スクリプトを生成してください。

**操作内容**: ${input:Graph API で実行したい操作を記述してください（例: 条件付きアクセスポリシーの一覧取得、特定ユーザーのサインインログ取得）}

## 要件

1. このリポジトリの既存スクリプト (`scripts/` 等) と同じパターンに従う:
   - `secrets/graph-api.json` から `tenant_id`, `client_id`, `client_secret` を読み込み
   - OAuth2 Client Credentials Flow でトークン取得
   - `requests` ライブラリで API 呼び出し
   - ページネーション: `@odata.nextLink` で全件取得
   - JSON 出力: `json.dump(data, f, indent=2, ensure_ascii=False, default=str)`

2. 出力先: `secrets/` 配下にタイムスタンプ付きファイル名で保存

3. エラーハンドリング:
   - HTTP エラー → `resp.json()` で `error` / `error_description` を表示
   - 致命的エラーは `sys.exit(1)`

4. 必要な Graph API 権限をコメントに記載

5. スクリプトの保存先は `scripts/` 配下を想定

6. `.github/instructions/scripts.instructions.md` の規約を参照すること
