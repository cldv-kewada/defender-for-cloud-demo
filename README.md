# Defender for Cloud Security Demo

[![GitHub last commit](https://img.shields.io/github/last-commit/cldv-kewada/defender-for-cloud-demo?color=green)](https://github.com/cldv-kewada/defender-for-cloud-demo/commits)
[![GitHub repo size](https://img.shields.io/github/repo-size/cldv-kewada/defender-for-cloud-demo)](https://github.com/cldv-kewada/defender-for-cloud-demo)
[![GitHub stars](https://img.shields.io/github/stars/cldv-kewada/defender-for-cloud-demo?color=yellow)](https://github.com/cldv-kewada/defender-for-cloud-demo/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/cldv-kewada/defender-for-cloud-demo)](https://github.com/cldv-kewada/defender-for-cloud-demo/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/cldv-kewada/defender-for-cloud-demo)](https://github.com/cldv-kewada/defender-for-cloud-demo/pulls)

[![CodeQL](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/codeql.yml/badge.svg)](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/codeql.yml)
[![Microsoft Security DevOps](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/security-devops.yml/badge.svg)](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/security-devops.yml)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Java](https://img.shields.io/badge/Java-11-orange.svg)](https://openjdk.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Demo only](https://img.shields.io/badge/Demo_Only-Do_Not_Use_in_Production-red.svg)](#注意事項)

Microsoft Defender for Cloud と GitHub のセキュリティ機能を紹介するためのデモリポジトリです。

> **注意:** 意図的に脆弱なコード、古い依存関係、安全でない設定、資格情報を模したデータが含まれます。本番環境での利用、デプロイ、実行はしないでください。資格情報らしき値の有効性は確認していないため、実際の認証情報として扱わないでください。

## コードスキャン用サンプル

| 対象 | ファイル |
| --- | --- |
| Python: データベース、ファイル、API、シリアライズなど | `src/app.py`、`src/db_config.py`、`src/file_handler.py`、`src/api_client.py`、`src/serializer.py` |
| Python: 認証、ログ、検証、ユーティリティなど | `src/auth/ldap_auth.py`、`src/logging_util.py`、`src/validators.py`、`src/utils.py`、`src/token_gen.py`、`src/crypto_utils.py` |
| Python: Web 機能 | `src/web/views.py`、`src/web/redirect.py`、`src/web/admin.py`、`src/web/cors_config.py` |
| JavaScript: Web サーバー | `src/web/server.js` |
| Java: XML パーサー | `src/main/java/com/demo/security/XmlParser.java` |

## 資格情報・合成データ

| 対象 | ファイル |
| --- | --- |
| 資格情報関連の設定サンプル | `config/aws_config.py`、`config/azure_config.py`、`config/gcp_config.py`、`config/github_config.py`、`config/slack_config.py` |
| 接続文字列・アプリケーション設定サンプル | `config/db_connection.py`、`config/email_config.py`、`config/jwt_config.py`、`config/payment_config.py`、`.env` |
| 鍵ファイルのサンプル | `config/keys/private.pem` |
| 明示的に無効なプレースホルダー | `demo-data/credential-placeholders.env.example` |
| Code Scanning 表示用の合成アラート | `demo-data/synthetic-findings.sarif` |

合成 SARIF は `SIMULATED` と明示した表示用データであり、実際のスキャナーによる検出結果や Secret Scanning アラートではありません。

## 依存関係・IaC・コンテナー

| 対象 | ファイル | 内容 |
| --- | --- | --- |
| Python | `requirements.txt` | デモ用依存関係 |
| Node.js | `package.json` | デモ用依存関係 |
| Java | `pom.xml` | Maven 依存関係 |
| .NET | `packages.config` | NuGet 依存関係 |
| Go | `go.mod` | Go モジュール依存関係 |
| Terraform | `infrastructure/main.tf` | 安全でない設定を含む IaC サンプル |
| Bicep | `infrastructure/main.bicep` | 安全側の設定を指定したストレージアカウント例 |
| コンテナー | `Dockerfile` | 安全でない設定を含むコンテナー定義 |

## GitHub Actions と関連ファイル

| ファイル | 内容 |
| --- | --- |
| `.github/workflows/codeql.yml` | Python を対象とする CodeQL 解析 |
| `.github/workflows/security-devops.yml` | Microsoft Security DevOps による解析と SARIF のアップロード |
| `.github/workflows/synthetic-alerts.yml` | 明示的に選択した場合のみ、手動で合成 SARIF をアップロード |
| `.github/dependabot.yml` | GitHub Actions の依存アクション更新設定 |
| `target/classes/com/demo/security/XmlParser.class` | Java サンプルのコンパイル済みクラス |
| `config/test`、`target/classes/com/demo/security/test` | リポジトリ内のテスト用ファイル |
| `.gitignore`、`LICENSE`、`SECURITY.md` | Git の除外設定、ライセンス、セキュリティポリシー |

## 注意事項

GitHub や Defender for Cloud での検出結果・表示は、利用可能な機能、ライセンス、スキャン設定、コネクタ設定に依存します。合成 SARIF の Defender for Cloud への同期は保証されません。
