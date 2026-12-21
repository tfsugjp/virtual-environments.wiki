# Harden repeatable Ubuntu provisioning and validation

[日本語](https://github.com/tfsugjp/virtual-environments/wiki/ubuntu-provisioning-validation_ja)

## Summary

Make Ubuntu 24.04 and 26.04 provisioning repeatable and correct the failures found during isolated deployment validation.

## Tracking

| Type | Issue |
|---|---|
| Parent | [#22](https://github.com/tfsugjp/virtual-environments/issues/22) |
| Permissions and staging | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) |
| APT | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) |
| Ansible and cleanup | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) |
| Software reports | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) |
| PowerShell | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) |

### PR stack

The layers are reviewed and merged in dependency order.

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Permissions and staging | `codex/stack-23-system-permissions` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | APT | `codex/stack-24-apt-provisioning` | `codex/stack-23-system-permissions` | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) | 1 |
| 3 | Ansible and cleanup | `codex/stack-25-ansible-validation` | `codex/stack-24-apt-provisioning` | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) | 2 |
| 4 | Software reports | `codex/stack-26-report-versions` | `codex/stack-25-ansible-validation` | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) | 3 |
| 5 | PowerShell | `codex/stack-27-powershell-rerun` | `codex/stack-26-report-versions` | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) | 4 |

## Background

Isolated builds exposed broad permission changes, non-repeatable staging and installation, hidden APT failures, missing Ansible state, and report version collisions. Full validation on the isolated copies succeeded after corrections and with system configuration deferred during the final runs.

## Design

Preserve system directory permissions. Keep the build tool cache root-owned and protected from runner writes. Synchronize missing entries into a separate runtime cache writable by the dedicated group for `gha-runner` and `agent`. Configure the installed runner to use the runtime cache and require explicit permission for service restarts. Validate existing protected trees and stage privileged downloads and installations privately. Stop before modifying an unsafe existing system directory. Preserve APT exit codes and mirror priorities, pass required Ansible environments and retain runtime directories during cleanup. Validate each reported version and preserve differences between versions sharing an extracted key. Accept an existing valid PowerShell link and report conflicting paths.

## Implementation phases

1. Separate build and runtime caches, protect privileged staging, and add isolated regression tests.
2. Correct APT handling and package selection, then test failure and rerun cases.
3. Correct shared Ansible tasks and cleanup, then test both release paths.
4. Correct report validation and comparison, then test multiple versions.
5. Make PowerShell installation repeatable and test link cases.

## Verification

Run focused regression tests, syntax checks, and available repository checks. Full provisioning and service restarts require authorization and protected system directories. Existing directories with unsafe permissions require recovery from a trusted baseline before provisioning. Verify runner access and restart behavior during an authorized maintenance window.

## Follow-up for existing hosts

The approved follow-up covers protected staging, repeatable PowerShell installation, and deployment to two existing Ubuntu hosts. Restore verified system directory modes and rebuild the six managed tool trees from trusted sources without backing up their existing contents. Keep unrelated files and logs. Use a protected directory for privileged commands and exclude the shared local binary directories from privileged searches. Wait for active jobs, stop runners, and process hosts sequentially. Restore the previous service states after validation. Keep runners stopped and retain maintenance records on failure. Reboot only when required. On Ubuntu 24.04, allow the approved PowerShell downgrade only after APT simulation confirms that no other packages change or are removed.

The earlier PR stack above has been merged. The follow-up uses the following review order.

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Design | `codex/22-provisioning-design` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | Protected staging, live hosts and PowerShell with tests | `codex/22-provisioning-fix` | `codex/22-provisioning-design` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23), [#27](https://github.com/tfsugjp/virtual-environments/issues/27) | 1 |
| 3 | Operations guide | `codex/22-provisioning-guide` | `codex/22-provisioning-fix` | [#22](https://github.com/tfsugjp/virtual-environments/issues/22) | 2 |

Verify both release playbooks and regression suites, then deploy and repeat on each host. Record the commit, service health and any unverified fresh-image checks on the issues.
