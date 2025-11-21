# pre-commit 戦略

## 目次
- [pre-commit 戦略](#pre-commit-戦略)
  - [目次](#目次)
  - [1. 概要](#1-概要)
  - [2. 処理順序（図）](#2-処理順序図)
  - [3. 主なフック（要約）](#3-主なフック要約)
  - [4. 主要スクリプト](#4-主要スクリプト)
  - [5. すばやい使い方（PowerShell）](#5-すばやい使い方powershell)
  - [6. 関連ファイル](#6-関連ファイル)


## 1. 概要

このリポジトリは `.pre-commit-config.yaml` を使い、開発依存のツールを `poetry run` 経由で実行します。
- 軽量チェックは commit ステージ、重いチェック（mypy/pylint/pytest）は push ステージで実行します。

## 2. 処理順序（図）

```mermaid
flowchart TB
  A[pre-commit trigger]
  A --> B[公式フック<br/>末尾空白削除<br/>EOF 修正<br/>YAML チェック]
  A --> C[ローカルフック<br/>実行：poetry run python scripts/hooks/run_check_with_status.py]
  C --> D[コミット段階のチェック<br/>black<br/>isort<br/>flake8]
  C --> E[プッシュ段階のチェック<br/>mypy<br/>pylint<br/>pytest]
  D --> F[最終サマリ<br/>scripts/hooks/final_status_summary.py]
  E --> F
  F --> G[コミット結果: 成功 / 失敗]
```

## 3. 主なフック（要約）

- official: `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`
- local (via `run_check_with_status.py`): `black`, `isort`, `flake8` (commit)
- push-only: `mypy`, `pylint`, `pytest`（push ステージ）
- 最終表示: `final-status`（結果を `.git/.precommit_status.json` に保存して集計）

## 4. 主要スクリプト

- `scripts/hooks/run_check_with_status.py` — 各ツールを実行し、結果を `.git/.precommit_status.json` に保存。black/isort は自動整形を行うとコミットは失敗扱い。
- `scripts/hooks/final_status_summary.py` — 集計と最終結果表示。自動整形でワーキングツリーに変更が残ると FAIL。

## 5. すばやい使い方（PowerShell）

```powershell
pip install pre-commit
# or
poetry add --dev pre-commit

pre-commit install
pre-commit install --hook-type pre-push

# 全ファイル実行
pre-commit run --all-files
```

問題が出たら `git add` して再コミット、またはローカルで `poetry run mypy` 等を実行して原因を確認してください。

## 6. 関連ファイル

- `./.pre-commit-config.yaml`
- `./scripts/hooks/run_check_with_status.py`
- `./scripts/hooks/final_status_summary.py`
- `./pyproject.toml`（dev-deps にツールを記載）
