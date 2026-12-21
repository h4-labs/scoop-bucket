# h4-labs Scoop Bucket

Official Windows Scoop manifests for [`h4-labs`](https://github.com/h4-labs) defensive security and DFIR CLI tools.

## Install

```powershell
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/agenttap h4-labs/agentir h4-labs/mcpguard
```

| Manifest | Version | License | Description |
|---|---|---|---|
| `agenttap` | `0.7.0` | Apache-2.0 | Offline MCP config scanner and inline runtime security proxy |
| `agentir` | `0.5.0` | MIT | Offline DFIR collector and SQLite/WAL carver for 16 AI coding agents |
| `mcpguard` | `0.3.1` | MIT | Zero-dependency MCP security scanner (SARIF 2.1.0, CLI) |
