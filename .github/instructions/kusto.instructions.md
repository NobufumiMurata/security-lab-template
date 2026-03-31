---
applyTo: "**/*.kql"
---

# KQL クエリ開発規約

このリポジトリで KQL (Kusto Query Language) を書く際の規約。主に Microsoft Sentinel と Defender Advanced Hunting で使用する。

## 実行環境

### Sentinel (Log Analytics)
- Azure Portal > Microsoft Sentinel > ログ
- テーブル: SecurityAlert, SecurityIncident, SigninLogs, AADNonInteractiveUserSignInLogs, AuditLogs, CommonSecurityLog, Syslog, DeviceEvents, OfficeActivity, NetworkAccessTraffic, BehaviorAnalytics 等

### Defender Advanced Hunting (Graph Security API)
- `scripts/run_advanced_hunting.py` で実行可能
- エンドポイント: `https://graph.microsoft.com/v1.0/security/runHuntingQuery`
- リクエスト: `POST` + `{"Query": "<KQL>"}`
- テーブル: EmailEvents, EmailUrlInfo, UrlClickEvents, EmailPostDeliveryEvents, DeviceProcessEvents, DeviceNetworkEvents, IdentityLogonEvents, IdentityQueryEvents, CloudAppEvents 等

## ラボ環境の固有値

> 以下を自分の環境に合わせて書き換えてください。

| 項目 | 値 |
|------|-----|
| Entra ID テナント ID | `<your-tenant-id>` |
| AD ドメイン | `<your-ad-domain>` |
| NetBIOS | `<YOUR-NETBIOS>` |
| メールドメイン | `@<your-ad-domain>` |
| DC | `<dc-vm-name>` (`<dc-ip>`) |

## パフォーマンス規約

1. **時刻フィルタを最初に**: `where TimeGenerated >` または `where Timestamp >` をクエリの最初の `where` に置く
2. **カラム絞り込み**: `project` で必要なカラムのみ取得（`summarize` の前に `where` で絞る）
3. **has vs contains**: 完全一致検索には `has` を使う (`contains` は部分文字列検索で低速)
4. **=~ vs ==**: 大文字小文字を区別しない場合は `=~`、する場合は `==`
5. **let 文**: 再利用する値やサブクエリは `let` で定義

## 時刻フィルタの書き方

```kusto
// 相対時刻 (推奨: 探索・アラートルール)
where TimeGenerated > ago(24h)
where TimeGenerated > ago(7d)

// 絶対時刻 (推奨: 特定インシデントの調査)
where Timestamp > datetime(2026-03-06T00:00:00Z) and Timestamp < datetime(2026-03-07T00:00:00Z)

// 期間指定
where TimeGenerated between (ago(7d) .. ago(1d))
```

## よく使うクエリパターン

### サインインログ調査

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where UserPrincipalName =~ "user@<your-ad-domain>"
| project TimeGenerated, UserPrincipalName, AppDisplayName, 
    ResultType, ResultDescription, IPAddress, Location,
    ConditionalAccessStatus, DeviceDetail
| order by TimeGenerated desc
```

### セキュリティアラート集計

```kusto
SecurityAlert
| where TimeGenerated > ago(7d)
| summarize Count=count() by AlertName, AlertSeverity, ProviderName
| order by Count desc
```

### メールイベント調査 (Advanced Hunting)

```kusto
EmailEvents
| where Timestamp > ago(24h)
| where RecipientEmailAddress has "<your-ad-domain>"
| project Timestamp, SenderFromAddress, RecipientEmailAddress,
    Subject, DeliveryAction, DeliveryLocation
| order by Timestamp desc
```
