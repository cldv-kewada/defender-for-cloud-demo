# Defender for Cloud Security Demo

Microsoft Defender for Cloud と GitHub のセキュリティ機能を連携して確認するための、安全なデモ用リポジトリです。GitHub Actions でコードと Azure IaC をスキャンし、設定後は Defender for Cloud の DevOps Security で結果を確認できます。

> このリポジトリは学習・デモ用です。意図的に悪用可能なコードや有効な認証情報は含めていません。Azure リソースのデプロイも自動実行しません。

## デモする内容

| 機能 | このリポジトリでの確認方法 |
| --- | --- |
| CodeQL | Python サンプルコードを GitHub Actions で解析 |
| Microsoft Security DevOps (MSDO) | Bicep の IaC をスキャンし、SARIF を GitHub Security に送信 |
| 合成アラート | 手動実行で明示的に選択した場合のみ、シミュレーション用 SARIF を Code Scanning に送信 |
| Defender for Cloud DevOps Security | GitHub コネクタ接続後、MSDO のスキャン結果を Azure portal で確認 |
| GHAS と Defender for Cloud の連携 | GHAS のコード検出結果と、接続済みの実ワークロードのランタイムリスクを関連付け |
| Secret scanning / push protection | リポジトリ設定で有効化して、誤コミット防止を確認（検出用の偽シークレットは含めません） |
| Dependabot | GitHub Actions の依存アクションを定期確認 |
| Azure のセキュリティ構成 | `infrastructure/main.bicep` に公開アクセス無効化などの安全な既定値を記載 |

スキャン対象は安全な構成です。実際の脆弱性や秘密情報は含めません。表示テスト用の合成アラートは、実スキャンの結果と混同しないよう明確に `SIMULATED` と表示します。

## GitHub Actions

CodeQL は `main` への push、Pull Request、週次スケジュール、または手動実行で動きます。Microsoft Security DevOps は `main` への push または手動実行で動きます。

- **CodeQL** (`.github/workflows/codeql.yml`): Python コードを解析します。
- **Microsoft Security DevOps** (`.github/workflows/security-devops.yml`): IaC などを解析し、結果を SARIF として Security タブにアップロードします。
- **合成アラート** (`.github/workflows/synthetic-alerts.yml`): Actions から手動実行し、`Publish the synthetic alert` を `true` にした場合のみ、`demo-data/synthetic-findings.sarif` を GitHub Code Scanning に送信します。ファイル内の結果はシミュレーション用で、実際のスキャナー検出ではありません。

GitHub Security タブへの SARIF アップロードには、GitHub Advanced Security が利用できることと `security-events: write` 権限が必要です。Defender for Cloud への結果連携には、Azure 側の GitHub コネクタと GitHub Actions の OIDC フェデレーション設定も必要です。未接続でもワークフローのスキャン自体は実行できます。

Defender for Cloud 側で合成 Code Scanning アラートを確認するには、GitHub コネクタと GHAS 連携が有効で、GitHub 側にアップロードしたアラートが Defender に同期される必要があります。同期の可否と表示先はテナント、ライセンス、コネクタ設定に依存します。合成アラートは稼働ワークロードに結び付かないため、ランタイムリスクや実リソースの Defender アラートを生成するものではありません。Secret scanning のアラートも生成しません。

Secret scanning、push protection、Dependabot alerts は GitHub repository の **Settings > Security > Code security and analysis** で利用可能な機能を有効にしてください。プランや repository の公開状態によって利用可否が異なります。

## Defender for Cloud への接続

1. Azure portal で対象サブスクリプションの Defender for Cloud と DevOps Security の要件を確認します。
2. Defender for Cloud に GitHub organization または repository のコネクタを追加します。接続には Azure と GitHub の適切な管理権限が必要です。
3. GitHub リポジトリの Actions 設定で、`GITHUB_TOKEN` のワークフロー権限を確認します。ワークフローでは OIDC 用の `id-token: write` を要求します。
4. ワークフローを実行し、Azure portal の **Defender for Cloud > DevOps Security** で結果を確認します。
5. GHAS と Defender for Cloud のコードからランタイムへの連携を試す場合は、GitHub Advanced Security ライセンス、Defender CSPM、対応するコネクタと実際に稼働するワークロードが必要です。接続だけで実環境のランタイム検出が生成されるわけではありません。

Azure リソースの作成・デプロイはこのリポジトリのワークフローでは行いません。`infrastructure/main.bicep` を使う場合も、デプロイ先、権限、費用、後片付けを確認してから別途実行してください。

## ローカルでサンプルを確認

Python 3 があれば、サンプルのヘルスチェックをループバックインターフェースで起動できます。

```powershell
python src\app.py
```

別のターミナルから `http://127.0.0.1:8000/health` を開くと、固定のヘルス情報が返ります。外部ネットワークには公開されません。

## 参考資料

- [Defender for Cloud と GitHub Advanced Security の連携概要](https://learn.microsoft.com/azure/defender-for-cloud/github-advanced-security-overview)
- [Microsoft Security DevOps GitHub Action の構成](https://learn.microsoft.com/azure/defender-for-cloud/github-action)
- [GitHub Advanced Security 連携の導入手順](https://learn.microsoft.com/azure/defender-for-cloud/github-advanced-security-deploy)
