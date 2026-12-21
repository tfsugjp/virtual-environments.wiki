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

各層を依存順にレビューしてマージします。

| 順序 | 層 | Head branch | Base branch | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 権限と配置 | `codex/stack-23-system-permissions` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | APT | `codex/stack-24-apt-provisioning` | `codex/stack-23-system-permissions` | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) | 1 |
| 3 | Ansible とクリーンアップ | `codex/stack-25-ansible-validation` | `codex/stack-24-apt-provisioning` | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) | 2 |
| 4 | ソフトウェアレポート | `codex/stack-26-report-versions` | `codex/stack-25-ansible-validation` | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) | 3 |
| 5 | PowerShell | `codex/stack-27-powershell-rerun` | `codex/stack-26-report-versions` | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) | 4 |

## 背景

隔離環境のビルドで、広範囲の権限変更、再実行できない配置とインストール、隠れた APT の失敗、Ansible の状態欠落、レポートの版キー重複が見つかりました。隔離コピーで修正し、最終実行ではシステム設定を保留して検証に成功しました。

## 設計

システムディレクトリの権限を保持します。ビルド用キャッシュは root 所有として runner からの書き込みを防ぎます。不足する項目を実行用キャッシュへ同期し、専用グループで `gha-runner` と `agent` に書き込みを許可します。既存 runner に実行用キャッシュを設定し、サービスの再起動には明示的な許可を求めます。既存の保護対象を検証し、特権で使うダウンロードとインストールを専用の一時領域に配置します。安全でない既存システムディレクトリでは変更前に停止します。APT の終了コードとミラー優先順位を保持します。必要な Ansible の環境変数を渡し、クリーンアップ時に実行環境のディレクトリを保持します。各版を検証し、抽出キーが同じ版の差分を保持します。正しい PowerShell リンクを許容し、競合するパスを報告します。

## 実装段階

1. ビルド用と実行用のキャッシュを分離し、特権配置を保護して回帰テストを追加します。
2. APT とパッケージ選択を修正し、失敗と再実行を検証します。
3. 共通 Ansible タスクとクリーンアップを修正し、両リリースの経路を検証します。
4. レポートの検証と比較を修正し、複数の版をテストします。
5. PowerShell インストールを再実行可能にし、リンクの各状態を検証します。

## 検証

対象の回帰テスト、構文検査、利用可能なリポジトリ検査を実行します。完全なプロビジョニングとサービスの再起動には承認と保護されたシステムディレクトリが必要です。権限が安全でない既存ディレクトリは信頼できる基準から復元する必要があります。承認された保守時間に runner のアクセスと再起動を確認します。

## 既存ホストへの追加対応

承認された追加対応では、保護された配置、PowerShell の再実行、既存の Ubuntu ホスト 2 台への展開を扱います。検証済みのシステムディレクトリ権限を復元し、管理対象の 6 ツリーを既存内容のバックアップなしで信頼できる配布元から再構築します。無関係なファイルとログは保持します。特権コマンドを保護領域に配置し、共有ローカルバイナリのディレクトリを特権探索先から除外します。実行中のジョブを待ち、ランナーを停止して順次処理します。検証後に元のサービス状態へ戻します。失敗時はランナーを停止したまま保守記録を保持します。必要な場合のみ再起動します。Ubuntu 24.04 の承認済み PowerShell 降格は、APT の事前検査で他のパッケージの変更や削除がない場合に限ります。

上記の PR はマージ済みです。追加対応は次の順序でレビューします。

| 順序 | 層 | Head branch | Base branch | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 設計 | `codex/22-provisioning-design` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | 保護された配置、稼働中ホスト、PowerShell とテスト | `codex/22-provisioning-fix` | `codex/22-provisioning-design` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23)、[#27](https://github.com/tfsugjp/virtual-environments/issues/27) | 1 |
| 3 | 運用ガイド | `codex/22-provisioning-guide` | `codex/22-provisioning-fix` | [#22](https://github.com/tfsugjp/virtual-environments/issues/22) | 2 |

両リリースのプレイブックと回帰テストを検証し、各ホストへ展開して再実行します。コミット、サービス状態、新規イメージで未検証の条件を Issue に記録します。
