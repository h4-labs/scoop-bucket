# h4-labs Scoop Bucket

Official Windows Scoop manifests for [`h4-labs`](https://github.com/h4-labs) defensive security and DFIR CLI tools.

## Install

```powershell
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/bundletrace h4-labs/agentir h4-labs/agenttap h4-labs/asar-census h4-labs/mcp-diff h4-labs/casegraph h4-labs/mcpguard
```

| Manifest | Version | License | Description |
|---|---|---|---|
| `bundletrace` | `0.6.0` | Apache-2.0 | Offline deterministic Rust (`oxc`) analyzer for JS bundles, ASAR, VSIX/CRX, and HAR |
| `agentir` | `0.9.0` | MIT | Offline DFIR collector and SQLite/WAL carver for 19 AI coding agents |
| `agenttap` | `0.8.0` | Apache-2.0 | Offline MCP config scanner and inline runtime security proxy |
| `casegraph` | `0.10.0` | MIT | Local SQLite WAL dual-graph evidence workbench |
| `asar-census` | `0.3.0` | MIT | Pure-Go Electron fuse wire and `app.asar` security auditor |
| `mcp-diff` | `0.4.0` | MIT | Offline MCP registry, local config, and `tools/list` drift auditor |
| `mcpguard` | `0.5.0` | MIT | Zero-dependency MCP security scanner (SARIF 2.1.0, CLI) |
