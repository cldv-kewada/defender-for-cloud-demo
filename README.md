# Defender for Cloud Security Demo

[![GitHub last commit](https://img.shields.io/github/last-commit/cldv-kewada/defender-for-cloud-demo?color=green)](https://github.com/cldv-kewada/defender-for-cloud-demo/commits)
[![GitHub repo size](https://img.shields.io/github/repo-size/cldv-kewada/defender-for-cloud-demo?cacheSeconds=3600)](https://github.com/cldv-kewada/defender-for-cloud-demo)
[![GitHub stars](https://img.shields.io/github/stars/cldv-kewada/defender-for-cloud-demo?color=yellow)](https://github.com/cldv-kewada/defender-for-cloud-demo/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/cldv-kewada/defender-for-cloud-demo?cacheSeconds=3600)](https://github.com/cldv-kewada/defender-for-cloud-demo/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/cldv-kewada/defender-for-cloud-demo?cacheSeconds=3600)](https://github.com/cldv-kewada/defender-for-cloud-demo/pulls)

[![CodeQL](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/codeql.yml/badge.svg)](https://github.com/cldv-kewada/defender-for-cloud-demo/actions/workflows/codeql.yml)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Azure Bicep](https://img.shields.io/badge/Azure-Bicep-blue.svg)](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
[![Demo only](https://img.shields.io/badge/Demo_Only-Simulated_Data-red.svg)](#demo-data)

Defender for Cloud と GitHub のセキュリティ機能を紹介するデモ用ファイルを格納しています。

## Demo files

| Category | File | Contents |
| --- | --- | --- |
| Code scanning | `src/app.py` | Loopback-only Python health endpoint; no intentional vulnerability |
| Code scanning | `.github/workflows/codeql.yml` | CodeQL analysis workflow |
| Cloud scanning | `.github/workflows/security-devops.yml` | Microsoft Security DevOps workflow |
| Synthetic alert | `demo-data/synthetic-findings.sarif` | Clearly labeled simulated Code Scanning finding; not a scanner result |
| Synthetic alert | `.github/workflows/synthetic-alerts.yml` | Manually uploads the synthetic SARIF to GitHub Code Scanning |
| Credential template | `demo-data/credential-placeholders.env.example` | Invalid placeholders only; contains no usable credentials |
| Azure IaC | `infrastructure/main.bicep` | Storage account baseline with secure defaults; not deployed by workflows |
| Dependency updates | `.github/dependabot.yml` | Dependabot configuration for GitHub Actions |

## Demo data

This repository contains no intentionally exploitable source code and no valid credentials. The SARIF finding and credential values are synthetic placeholders; they do not represent real vulnerabilities, secrets, or Secret Scanning alerts.
