# Copilot Instructions

このリポジトリは **Hyper-V ホスト 1 台構成のセキュリティラボ環境** の構成管理・検証記録リポジトリです。コードリポジトリではなく、**ドキュメントと補助スクリプトの集合体**です。

---

## 1. リポジトリの目的と性質

- Microsoft Cloud (Azure / Entra ID / M365 / Defender) およびオンプレミス AD 環境のセキュリティ検証を記録する
- インフラ構成の現状を正確に管理する (IaC ではなく、**事後的なドキュメント管理**)
- 機密情報は一切コミットしない

## 2. ディレクトリ構造と用途

```
<repo-name>/
├── infrastructure/    # インフラ構成管理 (ホスト, ネットワーク, VM, AD)
├── cloud/             # Azure / Entra ID / M365 の構成記録
├── security/          # セキュリティ関連の構成・運用ドキュメント
├── verification/      # 検証記録 (月別フォルダ YYYY-MM/)
│   ├── _template.md   # 検証記録テンプレート
│   └── YYYY-MM/       # 月別フォルダ
├── runbooks/          # 運用手順書
├── scripts/           # 補助スクリプト (Python / PowerShell)
├── journal/           # 月別作業ログ (YYYY-MM.md)
├── secrets/           # 機密情報 (.gitignore 対象)
└── TODO.md            # 未記入・確認待ち事項の集約
```

## 3. 命名規則

| 対象 | 形式 | 例 |
|------|------|----|
| 検証記録 | `YYYYMMDD-slug.md` | `20260129-kerberoasting-attack-simulation.md` |
| 作業ログ | `YYYY-MM.md` | `2026-02.md` |
| 検証用添付画像 | `verification/YYYY-MM/assets/YYYYMMDD-内容.png` | `assets/20260129-kerberoasting-mdi-incident.png` |
| 検証用スクリプト | `verification/YYYY-MM/YYYYMMDD-slug-scripts/` | `20260129-kerberoasting-scripts/` |

## 4. 記法ルール

### 4-1. Markdown 全般

- 日本語で記述する
- 見出し階層は `#` → `##` → `###` を正しくネストする
- テーブルを積極的に使い、構成情報や比較を見やすくする
- コードブロックには必ず言語指定をつける (```powershell, ```bash, ```kusto, ```python 等)

### 4-2. Mermaid 図

- ネットワーク構成やアーキテクチャ図には **Mermaid** を使う
- `flowchart`, `sequenceDiagram`, `graph` 等、最適な図種を選択する
- ノードラベルは日本語と英語を適宜混在させてよい（技術用語は英語推奨）

### 4-3. 画像の配置と参照

- 検証記事に添付する画像は必ず `verification/YYYY-MM/assets/` に配置する
- ファイル名は `YYYYMMDD-内容.png` の形式にする (例: `20260216-evilginx-m365-login-proxy.png`)
- Markdown 内の画像参照は **`assets/` からの相対パス** を使う:
  - OK: `![説明](assets/20260216-evilginx-m365-login-proxy.png)`
  - NG: `![説明](image-1.png)` (ルート直下に配置しない)
  - NG: `![alt text](image.png)` (自動生成のファイル名をそのまま使わない)
- VS Code やツールが自動挿入した `image-1.png` 等は、`assets/` に移動してリネームすること

### 4-4. 未記入・確認待ちマーカー

ドキュメント内で値が未確定・後で埋める箇所には HTML コメントを使う:

```markdown
<!-- 記入 -->          — 単純な未記入箇所
<!-- 要確認 -->        — 確認が必要な値
<!-- 追記: 説明 -->    — 追加情報が必要な箇所
<!-- TODO: 説明 -->    — 作業が必要な箇所
```

**これらのマーカーを新たに追加した場合は `TODO.md` にも対応する項目を追加すること。**

### 4-5. ステータス表記

| 表記 | 意味 |
|------|------|
| 完了 | 完了済み |
| 進行中 | 作業中 |
| 失敗 | 失敗・要対応 |
| 計画中 | 未着手 |

**絵文字の文字化け防止ルール**:
- ステータス絵文字をファイルに書き込む際は、**絵文字をそのまま Unicode 文字として記述**すること
- ツールの制約で絵文字が文字化けする場合は、絵文字を省略して **テキストのみ** で記載する

## 5. 検証記事 (Verification) のルール

- `verification/_template.md` をベースに作成する
- ファイル名は **実施日ベース**: `YYYYMMDD-slug.md`
- 月別フォルダに格納: `verification/YYYY-MM/`
- 記事に関連するスクリーンショットは `verification/YYYY-MM/assets/` に配置
- 記事に関連するスクリプトは `verification/YYYY-MM/YYYYMMDD-slug-scripts/` に配置
- 記事の末尾に「関連ドキュメント」テーブルを入れ、他のドキュメントへリンクする
- 新しい検証記事を作成したら:
  1. `journal/YYYY-MM.md` にも作成した旨を追記する
  2. 関連するドキュメント側にも記事へのリンクを追加する

## 6. 機密情報の取り扱い

### 絶対にコミットしてはいけない情報

- API キー、クライアントシークレット、パスワード
- 接続文字列 (Storage Account, SQL 等)
- 証明書ファイル (.pfx, .cer, .key, .pem)
- VM のローカル管理者パスワード

### 安全な記載方法

```markdown
# OK — 機密値はプレースホルダーで記載
| `client_secret` | `<secret>` | Key Vault 参照推奨 |

# OK — secrets/ フォルダ内に保存 (.gitignore 対象)
secrets/graph-api.json

# NG — 実際の値をドキュメントにハードコード
| `client_secret` | `abc123xyz...` | |
```

- テナント ID、ワークスペース ID、アプリ ID (client_id) 等の**識別子は記載してよい** (これらは秘密情報ではない)
- 実際の機密値は `secrets/` ディレクトリ内に JSON 等で保存する

## 7. スクリプト (`scripts/`) のルール

- Python 3.12+ を使用
- 外部 API 呼び出しには `requests` ライブラリを使用する
- 認証情報は `secrets/` 配下の JSON ファイルから読み込む
- スクリプトの出力 (JSON スナップショット等) は `secrets/` 配下に保存する

## 8. ジャーナル (`journal/`) のルール

- 月単位: `YYYY-MM.md`
- 日付見出し `## YYYY-MM-DD` の下にその日の作業をセクション別に記録
- 箇条書きで簡潔に書く (詳細は検証記事や構成ドキュメントに委ねる)
- 新しいエントリは日付降順で**ファイル末尾ではなく直近の日付の後**に挿入する

## 9. TODO 管理

- `TODO.md` にドキュメント全体の未記入・確認待ち項目を一元管理する
- スコープが大きいものは GitHub Issues にも起票する
- 対応完了時は:
  1. `TODO.md` のチェックボックスを入れる
  2. ドキュメント側の HTML コメントを実データに置き換える

## 10. Git コミットのルール

- コミットメッセージは日本語でもよいが、プレフィックスは以下を使う:
  - `docs:` — ドキュメントの追加・更新 (ほとんどのコミット)
  - `scripts:` — スクリプトの追加・更新
  - `chore:` — .gitignore やリポジトリ管理ファイルの変更
- 1 つの論理的な変更につき 1 コミット
- 複数ファイルにまたがる関連変更はまとめてコミットしてよい
- コミットメッセージ本文 (`-m` の 2 つ目以降) に変更の要点を箇条書きで書く

---

## ラボ環境の基本情報

> **以下はサンプルです。自分の環境に合わせて書き換えてください。**

| 項目 | 値 |
|------|-----|
| Hyper-V ホスト OS | Windows Server 2025 Datacenter |
| ホスト CPU | <!-- 記入 --> |
| ホスト RAM | <!-- 記入 --> |
| AD ドメイン | `<your-ad-domain>` (NetBIOS: `<YOUR-NETBIOS>`) |
| Entra ID テナント | `<your-tenant-name>` (`<your-tenant-id>`) |
| Azure サブスクリプション種類 | <!-- 記入 --> |
| VLAN 構成 | 10 (Client), 20 (Server), 30 (DC/Tier0), 40 (Attack), 99 (Management) |
| Python | 3.12+ (ホスト) |
| シェル | PowerShell 5.1 (ホスト既定) |

## VM への接続情報

VM に SSH やリモート接続する際は `secrets/vm-credentials.json` を参照すること。以下はサンプル:

| VM 名 | OS | IP | SSH ユーザー | VLAN | 備考 |
|--------|----|----|-------------|------|------|
| `<dc-vm-name>` | Windows | `<dc-ip>` | `<YOUR-NETBIOS>\Administrator` | 30 | DC / PowerShell Direct |
| `<client-vm-name>` | Windows | DHCP | `<YOUR-NETBIOS>\User01` | 10 | |
| `<linux-vm-name>` | Linux | `<linux-ip>` | `<ssh-user>` | 20 | SSH (ed25519) |
| `<kali-vm-name>` | Linux | `<kali-ip>` | `<ssh-user>` | 40 | 攻撃用 |
