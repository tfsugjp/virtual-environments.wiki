# ランナーのプロビジョニングにおける信頼境界

[English](https://github.com/tfsugjp/virtual-environments/wiki/runner-provisioning-trust-boundaries)

## 概要

報告されたセキュリティ上の問題に対応し、無関係な設定と対応ワークフローを維持しながら、ランナーイメージの構築とプロビジョニングを保護します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [#43](https://github.com/tfsugjp/virtual-environments/issues/43) |
| ADR の PR | [#44](https://github.com/tfsugjp/virtual-environments/issues/44) |
| 実装の PR | [#45](https://github.com/tfsugjp/virtual-environments/issues/45) |

### PR スタック

| 順序 | 対象 | ヘッドブランチ | ベースブランチ | 関連 Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | ADR | `codex/44-provisioning-trust-adr` | `main` | [#44](https://github.com/tfsugjp/virtual-environments/issues/44) | — |
| 2 | ソースとテスト | `codex/45-code-scanning-hardening` | `codex/44-provisioning-trust-adr` | [#45](https://github.com/tfsugjp/virtual-environments/issues/45) | #44 |

## 背景

Code Scanning はイメージ構築とプロビジョニングで広すぎる信頼設定、安全でない実行や資格情報の扱い、過剰なアクセス設定を報告しました。Ubuntu の一部は #22 の保護されたプロビジョニングと重複するため、マージ後に再確認します。

## 設計

Git の信頼対象を特定のディレクトリに限定し、検証済み SSH ホスト鍵を使用します。パッケージ署名鍵の信頼を対象リポジトリに限定します。Linux の Azure エージェント配布物を検証して非特権で展開し、秘密をプロセス引数に渡さず root 管理のサービスで実行します。Windows の管理ディレクトリ権限を検証し、信頼できる WinRM 証明書を必須にします。Azure の公開アクセスは明示的に制限したネットワーク規則の設定後に許可し、IIS 証明書の強度と用途を検証します。

## 実装段階

1. 承認済みの信頼境界と失敗時の動作を ADR に記録します。
2. 安全でない入力と再実行を含む回帰テストを追加し、保護を実装します。
3. 更新されたスキャン結果を確認し、許可された範囲で展開経路を検証します。

## 検証

関連する回帰テスト、構文検査と CI を実行します。既定ブランチの再スキャン後に Code Scanning を確認します。実行できない Windows、Azure などの検証は明記します。
