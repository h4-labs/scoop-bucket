# h4-labs Scoop Bucket

Official Windows Scoop manifests for [`h4-labs`](https://github.com/h4-labs) defensive security and DFIR CLI tools.

## Install

```powershell
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/bundletrace h4-labs/agentir h4-labs/agenttap h4-labs/asar-census h4-labs/mcp-diff h4-labs/casegraph h4-labs/mcpguard
```

| Manifest | Version | License | Description |
|---|---|---|---|
| `bundletrace` | `0.13.0` | Apache-2.0 | Offline deterministic Rust (`oxc`) analyzer for JS bundles, Electron fuses/signing, ASAR, VSIX/CRX, lockfiles, OpenVEX, and HAR |
| `agentir` | `0.10.0` | MIT | Offline DFIR collector, rules backdoor scanner, and SQLite/WAL carver for 19 AI coding agents |
| `agenttap` | `0.10.1` | Apache-2.0 | Offline MCP config scanner and inline runtime security proxy (OCSF 1.3 + 21 Sigma rules) |
| `casegraph` | `0.15.0` | MIT | Local SQLite WAL dual-graph evidence workbench (24 formats, `CORR-001..021`) |
| `asar-census` | `0.4.0` | MIT | Pure-Go Electron fuse v1, Mach-O signing/entitlements, and PE Authenticode auditor |
| `mcp-diff` | `0.5.0` | MIT | Offline MCP registry, local config (Codex TOML, Zed), and `tools/list` drift auditor |
| `mcpguard` | `0.6.0` | MIT | Zero-dependency MCP security scanner (`MCPG-001..008`, SARIF 2.1.0, Go + TS middleware) |
