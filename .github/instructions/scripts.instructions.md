---
applyTo: "scripts/**/*.py"
---

# Python スクリプト開発規約

このリポジトリの `scripts/` 配下の Python スクリプトは以下の共通パターンに従うこと。

## 実行環境

- Python 3.12+ (Hyper-V ホストにインストール済み)
- PowerShell 5.1 はホスト既定シェルだが、複雑なスクリプトでは構文エラーが起きやすいため Python を優先する
- 必須パッケージ: `requests` (HTTP API 呼び出し)
- 任意パッケージ: `deepdiff` (スナップショット差分比較)

## ファイル構成

```
scripts/          # スクリプト本体
secrets/          # 資格情報 JSON + 出力スナップショット (.gitignore 対象)
```

## OAuth2 認証パターン (Microsoft Graph API / ARM API)

資格情報は `secrets/graph-api.json` から読み込む:

```python
SCRIPT_DIR = Path(__file__).resolve().parent
SECRETS_FILE = SCRIPT_DIR.parent / "secrets" / "graph-api.json"

def load_credentials(path: Path) -> dict:
    if not path.exists():
        print(f"ERROR: {path} が見つかりません。")
        sys.exit(1)
    with open(path, encoding="utf-8") as f:
        creds = json.load(f)
    for key in ("tenant_id", "client_id", "client_secret"):
        if not creds.get(key):
            print(f"ERROR: '{key}' が空です。")
            sys.exit(1)
    return creds
```

トークン取得:

```python
TOKEN_URL = "https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token"

def get_access_token(creds: dict) -> str:
    resp = requests.post(TOKEN_URL.format(tenant_id=creds["tenant_id"]), data={
        "grant_type": "client_credentials",
        "client_id": creds["client_id"],
        "client_secret": creds["client_secret"],
        "scope": "https://graph.microsoft.com/.default",
    }, timeout=30)
    if resp.status_code != 200:
        print(f"ERROR: トークン取得失敗 (HTTP {resp.status_code})")
        try:
            err = resp.json()
            print(f"  {err.get('error', '')}: {err.get('error_description', '')}")
        except Exception:
            print(f"  {resp.text[:500]}")
        sys.exit(1)
    return resp.json()["access_token"]
```

## Graph API 呼び出しパターン

単一リクエスト:

```python
GRAPH_BASE = "https://graph.microsoft.com/v1.0"

def graph_get(token: str, endpoint: str, params: dict = None, base: str = GRAPH_BASE) -> dict | None:
    headers = {"Authorization": f"Bearer {token}", "ConsistencyLevel": "eventual"}
    resp = requests.get(f"{base}{endpoint}", headers=headers, params=params, timeout=30)
    if resp.status_code != 200:
        print(f"  WARN: {endpoint} → HTTP {resp.status_code}")
        return None
    return resp.json()
```

ページネーション付き全件取得:

```python
def graph_get_all(token: str, endpoint: str, params: dict = None) -> list:
    items = []
    url = f"{GRAPH_BASE}{endpoint}"
    headers = {"Authorization": f"Bearer {token}", "ConsistencyLevel": "eventual"}
    while url:
        resp = requests.get(url, headers=headers, params=params, timeout=30)
        if resp.status_code != 200:
            print(f"  WARN: {url} → HTTP {resp.status_code}")
            break
        data = resp.json()
        items.extend(data.get("value", []))
        url = data.get("@odata.nextLink")
        params = None  # nextLink には既にパラメータが含まれる
    return items
```

## JSON 出力パターン

```python
def save_json(data: Any, path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with open(path, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=2, ensure_ascii=False, default=str)
    print(f"  Saved: {path}")
```

## PowerShell Direct 呼び出しパターン (Windows VM)

```python
def run_ps_direct(vm_name: str, username: str, password: str, script: str, timeout: int = 300) -> str:
    ps_cmd = f"""
$secPass = ConvertTo-SecureString '{password}' -AsPlainText -Force
$cred = New-Object PSCredential('{username}', $secPass)
Invoke-Command -VMName '{vm_name}' -Credential $cred -ScriptBlock {{ {script} }}
"""
    result = subprocess.run(
        ["powershell", "-NoProfile", "-Command", ps_cmd],
        capture_output=True, text=True, timeout=timeout
    )
    if result.returncode != 0:
        print(f"  ERROR: {result.stderr[:500]}")
    return result.stdout
```

## コマンドライン引数

`argparse` を使用し、最低限の引数を定義する:

```python
parser = argparse.ArgumentParser(description="スクリプトの説明")
parser.add_argument("-o", "--output", type=Path, help="出力先パス")
parser.add_argument("-q", "--query", type=str, help="KQL クエリ")
args = parser.parse_args()
```

## エラーハンドリング

- HTTP エラー: レスポンスの `error` / `error_description` を表示
- 致命的エラー: `sys.exit(1)` で終了
- 非致命的エラー: 警告を出して処理を継続
