# Security Lab Template

Microsoft Cloud (Azure / Entra ID / M365 / Defender) およびオンプレミス AD を対象としたセキュリティ検証ラボの **ドキュメント管理テンプレート** です。

GitHub Copilot のカスタムエージェント・プロンプト・指示ファイルを含み、AI アシスタントと協働してラボ検証を効率的に記録・管理できます。

---

## 特徴

- **検証記事テンプレート** — 再現性のある検証記録を統一フォーマットで管理
- **GitHub Copilot カスタマイズ** — エージェント / プロンプト / 指示ファイルで AI を検証ワークフローに最適化
- **KQL / Graph API 開発規約** — Sentinel・Defender のクエリとスクリプトに一貫したスタイルを適用
- **機密情報の安全な管理** — `.gitignore` + `secrets/` パターンでパスワード・APIキーを確実に除外

## ディレクトリ構造

```
security-lab-template/
├── .github/
│   ├── copilot-instructions.md       # Copilot 全体ルール
│   ├── agents/                        # カスタムエージェント定義
│   │   ├── azure-audit.agent.md       #   Azure/Entra 構成監査
│   │   ├── labops.agent.md            #   ラボ環境操作
│   │   └── verification.agent.md      #   検証記事作成・実行
│   ├── instructions/                  # ファイル種別ごとの規約
│   │   ├── kusto.instructions.md      #   KQL 開発規約
│   │   ├── scripts.instructions.md    #   Python スクリプト規約
│   │   └── verification.instructions.md #  検証記事規約
│   └── prompts/                       # 再利用可能なプロンプト
│       ├── commit-push.prompt.md      #   コミット＆プッシュ
│       ├── graph-api-query.prompt.md  #   Graph API スクリプト生成
│       ├── kql-hunting.prompt.md      #   KQL クエリ生成
│       └── new-verification.prompt.md #   新規検証記事作成
├── infrastructure/                    # インフラ構成管理
├── cloud/                             # クラウド構成記録
├── security/                          # セキュリティドキュメント
├── verification/
│   └── _template.md                   # 検証記事テンプレート
├── journal/                           # 月別作業ログ
├── runbooks/                          # 運用手順書
├── scripts/
│   └── README.md                      # スクリプト規約
├── secrets/                           # 機密情報 (.gitignore 対象)
└── TODO.md                            # 未完了タスク管理
```

## セットアップ

### 1. テンプレートからリポジトリを作成

GitHub で **Use this template** をクリックするか、ローカルにクローンしてください。

### 2. 環境固有の値を設定

以下のプレースホルダーを自分の環境に合わせて書き換えてください:

| プレースホルダー | 説明 | 設定ファイル |
|---|---|---|
| `<your-ad-domain>` | AD ドメイン名 (例: `contoso.com`) | copilot-instructions.md, agents/, prompts/ |
| `<YOUR-NETBIOS>` | NetBIOS ドメイン名 (例: `CONTOSO`) | copilot-instructions.md, agents/ |
| `<your-tenant-id>` | Entra ID テナント ID | copilot-instructions.md, agents/, prompts/ |
| `<your-tenant-name>` | Entra ID テナント表示名 | copilot-instructions.md, agents/ |
| `<your-sentinel-workspace-id>` | Sentinel ワークスペース ID | agents/ |
| VM 名・IP アドレス | ラボ VM の情報 | copilot-instructions.md, agents/ |

### 3. 機密情報ファイルの準備

`secrets/` ディレクトリに認証情報の JSON ファイルを配置します:

```bash
# Graph API 認証 (例)
cp secrets/graph-api.json.example secrets/graph-api.json
# 実際の値を記入
```

### 4. VS Code 拡張機能

推奨:
- [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)

## GitHub Copilot カスタマイズの使い方

### エージェント (`@workspace` → エージェント名を選択)

| エージェント | 用途 |
|---|---|
| `verification` | 検証テーマを伝えると、計画→実行→記事作成まで一貫サポート |
| `labops` | VM 起動・停止、AD 操作、ネットワーク設定の支援 |
| `azure-audit` | Azure / Entra ID の構成スナップショット取得・差分分析 |

### プロンプト (コマンドパレット → `>Chat: Run Prompt`)

| プロンプト | 用途 |
|---|---|
| `new-verification` | 新しい検証記事を作成 |
| `kql-hunting` | 検知シナリオから KQL クエリを生成 |
| `graph-api-query` | Graph API の Python スクリプトを生成 |
| `commit-push` | 変更をコミット＆プッシュ |

## 検証記事の書き方

1. `verification/_template.md` をコピー
2. ファイル名: `verification/YYYY-MM/YYYYMMDD-slug.md`
3. テンプレートに沿って記入
4. 画像は `verification/YYYY-MM/assets/` に配置
5. `journal/YYYY-MM.md` に作業ログを追記

詳細は `.github/instructions/verification.instructions.md` を参照。

## ライセンス

MIT License
