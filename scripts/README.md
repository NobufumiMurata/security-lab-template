# 管理用スクリプト

ラボ環境の管理に使用するスクリプト集。

## 前提条件

- **Python 3.12+** — API 連携・データ加工スクリプト
- **PowerShell 5.1** — Hyper-V / Windows 管理スクリプト

```bash
# Python パッケージ
pip install requests urllib3
```

## スクリプト一覧

このディレクトリには **複数の検証で再利用する汎用ユーティリティ** のみを配置する。
検証固有のスクリプトは `verification/YYYY-MM/YYYYMMDD-slug-scripts/` に格納すること。

| ファイル名 | 用途 | 備考 |
|-----------|------|------|
| (ここにスクリプトを追加) | | |

## スクリプトの共通パターン

詳細は `.github/instructions/scripts.instructions.md` を参照。

- 認証情報は `secrets/` 配下の JSON から読み込む
- 出力は `secrets/` 配下に JSON で保存
- Graph API は OAuth2 Client Credentials Flow
- ページネーション対応 (`@odata.nextLink`)

## 注意事項

- スクリプトは Hyper-V ホスト上で管理者権限で実行すること
- 機密情報（パスワード、キー等）はスクリプトに含めないこと
- 機密情報は `secrets/` 配下の JSON ファイルで管理する
