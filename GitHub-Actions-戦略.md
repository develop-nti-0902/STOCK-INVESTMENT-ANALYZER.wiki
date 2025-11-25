# GitHub Actions 戦略

## 目次
- [GitHub Actions 戦略](#github-actions-戦略)
  - [目次](#目次)
  - [1. 概要](#1-概要)
  - [2. 処理順序（図）](#2-処理順序図)
  - [3. 主なジョブ（要約）](#3-主なジョブ要約)
    - [3.1 Lint ジョブ](#31-lint-ジョブ)
    - [3.2 Test ジョブ](#32-test-ジョブ)
    - [3.3 Type-check ジョブ](#33-type-check-ジョブ)
  - [4. 主要スクリプト](#4-主要スクリプト)
  - [5. すばやい使い方（PowerShell）](#5-すばやい使い方powershell)
  - [6. 関連ファイル](#6-関連ファイル)


## 1. 概要

このドキュメントは、GitHub Actions による CI 戦略を整理したものです。目的は以下の通りです。
- 早期にスタイル違反・型エラー・テスト失敗を検出する
- 開発者のローカルワークフロー（`pre-commit` / `poetry`）と CI を整合させる
- CI 実行時間とリソースを合理的に管理する


## 2. 処理順序（図）

```mermaid
flowchart TB
  A["GitHub Trigger<br/>push / pull_request"]
  A --> B["軽量チェック<br/>lint: black/isort/flake8"]
  A --> C["重めチェック<br/>test: pytest / type-check: mypy"]
  B --> D[保存: lint 結果]
  C --> E[保存: テストレポート / coverage]
  D --> F[PR ステータス表示]
  E --> F
  F --> G[マージ許可 / ブランチ保護]
```


## 3. 主なジョブ（要約）

- official: 軽量なフォーマットチェックや YAML 構文チェックを優先して実行
- ローカルと同様のコマンドで reproducible に実行（`poetry` 経由でツールを揃える）

### 3.1 Lint ジョブ

- 目的: スタイルや軽微な問題を早期検出
- 実行内容: `black --check` / `isort --check-only` / `flake8` / `pylint`
- 補足: 自動整形を CI 上で許容する場合は `black` を整形モードで実行し、差分をコミットするフローを別途用意する

### 3.2 Test ジョブ

- 目的: 単体テスト・統合テストで機能の正当性を担保
- 実行内容: `pytest --cov`（`--junitxml` でテストレポート出力）
- サービス: PostgreSQL を `services:` で起動し、必要に応じて初期化スクリプトを実行
- 例: `scripts/databaseSetup/setup_db.sh` を呼ぶ（CI 専用の DB ユーザー/パスワードは Secrets で渡す）

### 3.3 Type-check ジョブ

- 目的: `mypy` による静的型検査を別ジョブで実行し、Lint と分離して解析結果を明瞭にする


## 4. 主要スクリプト

- ワークフロー設定: `.github/workflows/ci.yml`
- DB 初期化: `scripts/databaseSetup/setup_db.sh`（Windows 用は `setup_db.bat`）
- ローカルフック: `scripts/hooks/run_check_with_status.py`, `scripts/hooks/final_status_summary.py`


## 5. すばやい使い方（PowerShell）

ローカルで CI に近いチェックを行う短い手順:

```powershell
poetry install
pre-commit install
pre-commit run --all-files
poetry run pytest -q
poetry run mypy app tests
```

CI 上で DB を使うテストを行う場合は、`.github/workflows/ci.yml` に記載された Secrets（例: `CI_POSTGRES_PASSWORD`）を設定してください。


## 6. 関連ファイル

- `.github/workflows/ci.yml` — 実際のワークフロー定義
- `scripts/databaseSetup/setup_db.sh` / `setup_db.bat` — テスト DB 初期化
- `scripts/hooks/run_check_with_status.py`, `scripts/hooks/final_status_summary.py` — pre-commit 連携スクリプト
