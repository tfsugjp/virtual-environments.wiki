# Runner provisioning trust boundaries

[日本語](https://github.com/tfsugjp/virtual-environments/wiki/runner-provisioning-trust-boundaries_ja)

## Summary

Harden runner image builds and provisioning against the reported security findings while preserving unrelated configuration and supported workflows.

## Tracking

| Type | Issue |
|---|---|
| Parent | [#43](https://github.com/tfsugjp/virtual-environments/issues/43) |
| ADR / PR layer | [#44](https://github.com/tfsugjp/virtual-environments/issues/44) |
| Implementation / PR layer | [#45](https://github.com/tfsugjp/virtual-environments/issues/45) |

### PR stack

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | ADR | `codex/44-provisioning-trust-adr` | `main` | [#44](https://github.com/tfsugjp/virtual-environments/issues/44) | — |
| 2 | Source and tests | `codex/45-code-scanning-hardening` | `codex/44-provisioning-trust-adr` | [#45](https://github.com/tfsugjp/virtual-environments/issues/45) | #44 |

## Background

Code Scanning reported broad trust, unsafe execution and credential handling, and permissive access settings across image builds and provisioning. Some Ubuntu findings overlap with the protected provisioning work in #22 and must be checked again after that work merges.

## Design

Use specific trusted Git directories and verified SSH host keys. Restrict package signing trust to the intended repository. Verify Linux Azure agent archives before unprivileged extraction and run agents through root-managed service units without passing secrets in process arguments. Verify Windows management directory permissions and require trusted WinRM certificates. Permit public Azure access only after configuring explicitly scoped network rules. Validate IIS certificate strength and usage.

## Implementation phases

1. Record the approved trust boundaries and failure behavior in the ADR.
2. Implement the controls and regression tests, including checks for unsafe inputs and repeated provisioning.
3. Review the updated scanning results and validate supported deployment paths where authorized.

## Verification

Run the relevant regression suites, syntax checks and CI. Review Code Scanning after the default branch is rescanned. Record any Windows, Azure or other runtime checks that cannot be performed in the available environment.
