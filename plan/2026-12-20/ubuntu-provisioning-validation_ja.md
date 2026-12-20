# Ubuntu のプロビジョニングと検証の再実行を改善する

[English](https://github.com/tfsugjp/virtual-environments/wiki/ubuntu-provisioning-validation)

## 概要

Ubuntu 24.04 と 26.04 のプロビジョニングを再実行可能にし、隔離環境でのデプロイ検証で見つかった問題を修正します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [#22](https://github.com/tfsugjp/virtual-environments/issues/22) |
| 権限と配置 | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) |
| APT | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) |
| Ansible とクリーンアップ | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) |
| ソフトウェアレポート | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) |
| PowerShell | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) |

### PR stack

各層は main を基点とし、以下の順序でレビューできます。

| 順序 | 層 | Head branch | Base branch | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 権限と配置 | `codex/23-system-permissions` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | APT | `codex/24-apt-provisioning` | `main` | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) | — |
| 3 | Ansible とクリーンアップ | `codex/25-ansible-validation` | `main` | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) | — |
| 4 | ソフトウェアレポート | `codex/26-report-versions` | `main` | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) | — |
| 5 | PowerShell | `codex/27-powershell-rerun` | `main` | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) | — |

## 背景

隔離環境のビルドで、広範囲の権限変更、再実行できない配置とインストール、隠れた APT の失敗、Ansible の状態欠落、レポートの版キー重複が見つかりました。隔離コピーで修正し、最終実行ではシステム設定を保留して検証に成功しました。

## 設計

システムディレクトリの権限を保持します。既存の `gha-runner` と `agent` に専用グループでツールキャッシュの書き込みを許可し、所有者を root として全ユーザーへの書き込み権限を除きます。再実行時の配置を安全に扱い、APT の終了コードとミラー優先順位を保持します。必要な Ansible の環境変数を渡し、クリーンアップ時に実行環境のディレクトリを保持します。各版を検証し、抽出キーが同じ版の差分を保持します。正しい PowerShell リンクを許容し、競合するパスを報告します。

## 実装段階

1. 権限と配置を修正し、隔離した回帰テストを追加します。
2. APT とパッケージ選択を修正し、失敗と再実行を検証します。
3. 共通 Ansible タスクとクリーンアップを修正し、両リリースの経路を検証します。
4. レポートの検証と比較を修正し、複数の版をテストします。
5. PowerShell インストールを再実行可能にし、リンクの各状態を検証します。

## 検証

対象の回帰テスト、構文検査、利用可能なリポジトリ検査を実行します。完全なイメージ構築と手動のアクセス確認には別途承認が必要です。既存の検証ホストへの変更や再起動は行いません。
