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

The layers are independently based on main and can be reviewed in the order shown.

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Permissions and staging | `codex/23-system-permissions` | `main` | [#23](https://github.com/tfsugjp/virtual-environments/issues/23) | — |
| 2 | APT | `codex/24-apt-provisioning` | `main` | [#24](https://github.com/tfsugjp/virtual-environments/issues/24) | — |
| 3 | Ansible and cleanup | `codex/25-ansible-validation` | `main` | [#25](https://github.com/tfsugjp/virtual-environments/issues/25) | — |
| 4 | Software reports | `codex/26-report-versions` | `main` | [#26](https://github.com/tfsugjp/virtual-environments/issues/26) | — |
| 5 | PowerShell | `codex/27-powershell-rerun` | `main` | [#27](https://github.com/tfsugjp/virtual-environments/issues/27) | — |

## Background

Isolated builds exposed broad permission changes, non-repeatable staging and installation, hidden APT failures, missing Ansible state, and report version collisions. Full validation on the isolated copies succeeded after corrections and with system configuration deferred during the final runs.

## Design

Preserve system directory permissions. Grant tool-cache writes through a dedicated group for the existing `gha-runner` and `agent` accounts, with root ownership and no world write access. Handle staged files safely on repeated runs. Preserve APT exit codes and mirror priorities, pass required Ansible environments and retain runtime directories during cleanup. Validate each reported version and preserve differences between versions sharing an extracted key. Accept an existing valid PowerShell link and report conflicting paths.

## Implementation phases

1. Implement permission and staging changes with isolated regression tests.
2. Correct APT handling and package selection, then test failure and rerun cases.
3. Correct shared Ansible tasks and cleanup, then test both release paths.
4. Correct report validation and comparison, then test multiple versions.
5. Make PowerShell installation repeatable and test link cases.

## Verification

Run focused regression tests, syntax checks, and available repository checks. Full image provisioning and manual access checks require separate authorization. Do not modify or restart the existing validation hosts.
