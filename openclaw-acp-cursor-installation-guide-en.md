# OpenClaw + ACP + Cursor IDE — Installation Guide

> **Environment**: Windows 10, Node.js v24.14.0 (nvm), OpenClaw 2026.3.12, acpx 0.3.0, Cursor CLI 2026.03.11  
> **Date**: 2026-03-18  
> **Goal**: Enable OpenClaw to invoke Cursor IDE's AI capabilities via ACP (Agent Client Protocol)

---

## Table of Contents

- [1. Architecture Overview](#1-architecture-overview)
- [2. Prerequisites](#2-prerequisites)
- [3. Installation Steps](#3-installation-steps)
- [4. Verification & Testing](#4-verification--testing)
- [5. Usage Modes](#5-usage-modes)
- [6. Troubleshooting & Pitfalls](#6-troubleshooting--pitfalls)
- [7. File Inventory](#7-file-inventory)
- [8. Complete Configuration Reference](#8-complete-configuration-reference)
- [9. Maintenance Checklist](#9-maintenance-checklist)

---

## 1. Architecture Overview

```
┌──────────────┐     WebSocket      ┌──────────────────┐     stdio/JSON-RPC     ┌───────────────┐
│  Chat Client │ ◄────────────────► │  OpenClaw Gateway │ ◄──────────────────── │  Cursor Agent │
│ (Feishu/web) │                    │  (port 18789)     │    acpx plugin         │  (ACP Server) │
└──────────────┘                    └──────────────────┘                        └───────────────┘
                                           │
                                    ┌──────┴──────┐
                                    │  acpx CLI   │
                                    │ (ACP Client)│
                                    └─────────────┘
```

**Call chain**: User message → OpenClaw Agent → acpx plugin → acpx CLI → cursor-agent acp → Cursor AI → Response

**Protocol**: ACP (Agent Client Protocol), based on JSON-RPC over stdio

---

## 2. Prerequisites

| Component | Requirement | Verify Command |
|-----------|-------------|----------------|
| Node.js | v22+ (recommended v24) | `node -v` |
| npm | v11+ | `npm -v` |
| OpenClaw | Installed with gateway running | `openclaw doctor` |
| Cursor IDE | Installed (does not need to be open) | — |
| Windows PATH | Includes `node_global` | `echo $env:PATH` |

---

## 3. Installation Steps

### Step 1: Install Cursor CLI

```powershell
irm 'https://cursor.com/install?win32=true' | iex
```

**Install location**: `C:\Users\<YourUser>\AppData\Local\cursor-agent\`

**Verify**:
```powershell
& "C:\Users\<YourUser>\AppData\Local\cursor-agent\cursor-agent.cmd" --version
# Expected: 2026.03.11-6dfa30c (or similar)
```

> **⚠️ Pitfall 1: Do NOT install cursor-agent via npm**  
> There is an unrelated `cursor-agent@1.0.3` package on npm that interferes with OpenClaw.  
> If already installed, uninstall: `npm uninstall -g cursor-agent`

---

### Step 2: Log in to Cursor CLI

```powershell
cursor-agent login
```

Complete Cursor account authentication in the browser when prompted.

**Verify**:
```powershell
cursor-agent auth status
```

---

### Step 3: Install acpx

```powershell
npm install -g acpx@latest
```

**Verify**:
```powershell
acpx --version
# Expected: 0.3.0 (or later)
```

---

### Step 4: Configure acpx

Create or edit `C:\Users\<YourUser>\.acpx\config.json`:

```json
{
  "defaultAgent": "cursor",
  "defaultPermissions": "approve-all",
  "ttl": 300,
  "format": "text",
  "agents": {
    "openclaw": {
      "command": "D:/nodejs/node_global/openclaw-acp.cmd --url ws://127.0.0.1:18789 --token <your-gateway-token>",
      "env": {
        "OPENCLAW_HIDE_BANNER": "1",
        "OPENCLAW_SUPPRESS_NOTES": "1",
        "PATH": "D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    },
    "cursor": {
      "command": "cursor-agent acp",
      "env": {
        "PATH": "C:/Users/<YourUser>/AppData/Local/cursor-agent;D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    }
  }
}
```

**Get gateway token**:
```powershell
Get-Content "E:\.openclaw\gateway.token"
```

> **⚠️ Pitfall 2: Use forward slashes `/` or double backslashes `\\` in JSON paths**  
> Wrong: `"d:\cursor\resources\app\bin\cursor.cmd acp"` — JSON interprets `\c`, `\r`, `\a` as escape sequences.

> **⚠️ Pitfall 3: Do not use absolute paths to node_modules for cursor command**  
> Use `"cursor-agent acp"` and ensure the binary is found via `env.PATH`.

---

### Step 5: Create OpenClaw ACP Wrapper Script

Create `D:\nodejs\node_global\openclaw-acp.cmd`:

```batch
@ECHO off
SET "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;%PATH%"
SET "OPENCLAW_HIDE_BANNER=1"
SET "OPENCLAW_SUPPRESS_NOTES=1"
"D:\nvm\v24.14.0\node.exe" "D:\nodejs\node_global\node_modules\openclaw\openclaw.mjs" --log-level silent acp %*
```

> **⚠️ Pitfall 4: Must include `--log-level silent`**  
> OpenClaw plugin messages (e.g. `[plugins] feishu_doc: Registered...`) go to stdout and corrupt the ACP JSON-RPC stdio channel, causing acpx JSON parse errors.  
> `OPENCLAW_HIDE_BANNER` and `OPENCLAW_SUPPRESS_NOTES` also suppress non-JSON output.

---

### Step 6: Upgrade OpenClaw Built-in acpx Plugin

OpenClaw's bundled acpx may be outdated (e.g. 0.1.16) and may not support the `cursor` agent.

```powershell
# Navigate to OpenClaw's acpx plugin directory
cd D:\nodejs\node_global\node_modules\openclaw\extensions\acpx

# Upgrade to latest
npm install acpx@0.3.0

# Disable strict version check (otherwise OpenClaw may reject the plugin on version mismatch)
openclaw config set plugins.entries.acpx.config.expectedVersion any
```

> **⚠️ Pitfall 5: Built-in acpx version too old**  
> Older acpx only recognizes `codex` and similar agents, not `cursor`. Error:  
> `config reload skipped (invalid config): acp.runtime: Unrecognized key: "cursor"`

---

### Step 7: Configure OpenClaw ACP

```powershell
# Enable ACP
openclaw config set acp.enabled true
openclaw config set acp.backend acpx
openclaw config set acp.defaultAgent cursor
openclaw config set acp.maxConcurrentSessions 4

# Configure allowed agents (edit E:\.openclaw\openclaw.json if needed)
# Add under acp: "allowedAgents": ["cursor", "codex", "claude-code"]

# Enable hooks (for async task notifications)
openclaw config set hooks.enabled true
openclaw config set hooks.token "<generate-a-separate-token>"
```

> **⚠️ Pitfall 6: hooks.token must NOT match gateway auth token**  
> Otherwise gateway startup fails:  
> `Error: Invalid config: hooks.token must not match gateway auth token`  
> Generate a separate token string.

**Generate random token**:
```powershell
-join ((48..57) + (97..122) | Get-Random -Count 32 | ForEach-Object { [char]$_ })
```

---

### Step 8: Fix WebSocket Handshake Timeout

OpenClaw gateway defaults to a 3-second WebSocket handshake timeout. ACP bridge cold start (loading plugins) often exceeds this.

**Edit these files**:
- `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-C42NwqHk.js`
- `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-Bmg642Lj.js`

Search for `getHandshakeTimeoutMs` and find:

```javascript
function getHandshakeTimeoutMs() {
    if (process.env.VITEST) {
        const override = parseInt(process.env.OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS, 10);
        if (Number.isFinite(override) && override > 0) return override;
    }
    return 3000;
}
```

**Change to** (remove VITEST guard):

```javascript
function getHandshakeTimeoutMs() {
    const override = parseInt(process.env.OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS, 10);
    if (Number.isFinite(override) && override > 0) return override;
    return 3000;
}
```

Then set the environment variable in `gateway.cmd` (see Step 11).

> **⚠️ Pitfall 7: WebSocket 3s handshake timeout too short**  
> Symptom: `gateway closed before ready (1000): no close reason`  
> Cause: `OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS` was guarded by `VITEST`, only effective in test env. Remove the guard.

---

### Step 9: Fix acpx session/load Compatibility Bug

**This is the most critical bug in the integration.**

**File**: `D:\nodejs\node_global\node_modules\openclaw\extensions\acpx\node_modules\acpx\dist\session-C2Q8ktsN.js`

Search for `shouldFallbackToNewSession` (around line 2929).

**Before**:

```javascript
function shouldFallbackToNewSession(error, record) {
	if (error instanceof TimeoutError || error instanceof InterruptedError) return false;
	if (isAcpResourceNotFoundError(error)) return true;
	if (!sessionHasAgentMessages(record)) {
		if (isAcpQueryClosedBeforeResponseError(error)) return true;
		if (extractAcpError(error)?.code === -32603) return true;
	}
	return false;
}
```

**After**:

```javascript
function shouldFallbackToNewSession(error, record) {
	if (error instanceof TimeoutError || error instanceof InterruptedError) return false;
	if (isAcpResourceNotFoundError(error)) return true;
	const acpErr = extractAcpError(error);
	if (acpErr && SESSION_CONTROL_UNSUPPORTED_ACP_CODES.has(acpErr.code)) return true;
	if (!sessionHasAgentMessages(record)) {
		if (isAcpQueryClosedBeforeResponseError(error)) return true;
		if (acpErr?.code === -32603) return true;
	}
	return false;
}
```

**Clear old session cache**:

```powershell
Remove-Item "C:\Users\<YourUser>\.acpx\sessions\*" -Force
```

> **⚠️ Pitfall 8: acpx session/load incompatible with cursor-agent (core bug)**  
>
> **Root cause**:  
> 1. OpenClaw gateway calls cursor-agent via acpx `prompt` mode (persistent session)  
> 2. `prompt` mode tries `session/load` to restore existing session  
> 3. cursor-agent claims to support `loadSession` in initialize, but returns `-32602 Invalid params` when called  
> 4. acpx's `shouldFallbackToNewSession()` does not handle `-32602`, throws exception  
> 5. Exit code 1 → OpenClaw reports `AcpRuntimeError: acpx exited with code 1`  
>
> **Why does `acpx cursor exec` work but `prompt` not?**  
> `exec` mode always creates a new session (`session/new`), never triggers `session/load`.  
>
> **Upstream Issue**: https://github.com/openclaw/acpx/issues/152

---

### Step 10: Configure Permission Mode

```powershell
# OpenClaw side
openclaw config set plugins.entries.acpx.config.permissionMode approve-all
openclaw config set plugins.entries.acpx.config.nonInteractivePermissions deny
```

acpx side is already set in Step 4 config.json: `"defaultPermissions": "approve-all"`.

> **⚠️ Pitfall 9: ACP session has no TTY, permission confirmation crashes**  
> Default `permissionMode=approve-reads` requires interactive confirmation for writes,  
> but ACP sessions communicate via stdio with no TTY. Error:  
> `Permission prompt unavailable in non-interactive mode`

---

### Step 11: Update gateway.cmd and Restart

Edit `E:\.openclaw\gateway.cmd`:

```batch
@echo off
rem OpenClaw Gateway (v2026.3.12)
set "TMPDIR=C:\Users\<YourUser>\AppData\Local\Temp"
set "OPENCLAW_HOME=E:\"
set "OPENCLAW_GATEWAY_PORT=18789"
set "OPENCLAW_SYSTEMD_UNIT=openclaw-gateway.service"
set "OPENCLAW_WINDOWS_TASK_NAME=OpenClaw Gateway"
set "OPENCLAW_SERVICE_MARKER=openclaw"
set "OPENCLAW_SERVICE_KIND=gateway"
set "OPENCLAW_SERVICE_VERSION=2026.3.12"
set "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;C:\Users\<YourUser>\AppData\Local\cursor-agent;%PATH%"
set "OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS=15000"
D:\nvm\v24.14.0\node.exe D:\nodejs\node_global\node_modules\openclaw\dist\index.js gateway --port 18789
```

**Key lines**:
- `PATH` must include `cursor-agent` directory so gateway subprocess can find `cursor-agent.cmd`
- `OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS=15000` extends WebSocket handshake from 3s to 15s

**Restart gateway**:
```powershell
openclaw gateway restart
```

---

## 4. Verification & Testing

### Test 1: acpx Direct to Cursor

```powershell
acpx cursor exec "Reply with: HELLO"
```

Expected:
```
[client] initialize (running)
[client] session/new (running)
HELLO
[done] end_turn
```

### Test 2: OpenClaw via ACP to Cursor

```powershell
openclaw agent --message "/acp spawn cursor" --session-id main --timeout 60
```

Expected output includes `Spawned ACP session`.

### Test 3: Send Task via Chat

In Feishu or webchat, send:

```
Use Cursor to create hello.py in E:\AICode\test with content: print("Hello World")
```

OpenClaw will dispatch the task to Cursor via ACP.

---

## 5. Usage Modes

### Mode A: Synchronous ACP (Short Tasks)

For tasks expected to complete within ~5 minutes. Send natural language instructions in chat; OpenClaw calls Cursor synchronously and returns results.

```
Use Cursor to fix the bug in E:\project\main.py
```

**Characteristics**: Real-time results, but the ACP session is occupied during wait.

### Mode B: Asynchronous Background Dispatch (Long Tasks)

For complex tasks expected to exceed ~5 minutes (e.g. creating a full project).

**Principle**: A background PowerShell script wraps acpx; OpenClaw agent returns immediately; the script waits for Cursor to finish, then notifies OpenClaw via hooks wake API.

#### Start Task

PowerShell:
```powershell
Start-Process -FilePath "powershell.exe" -ArgumentList '-ExecutionPolicy Bypass -File "E:\tools\async_cursor.ps1" -TaskId "my-task-001" -Workspace "E:\AICode\myproject" -Prompt "Build a blog system with Next.js"' -WindowStyle Hidden
```

CMD:
```batch
E:\tools\dispatch_cursor.cmd my-task-001 E:\AICode\myproject "Build a blog system with Next.js"
```

#### Query Task Status

```powershell
# Single task
powershell -File E:\tools\check_task.ps1 -TaskId my-task-001

# List all tasks
powershell -File E:\tools\check_task.ps1 -ListAll
```

#### Async Flow

```
1. Start background script → write status: running → agent returns immediately
2. Script calls acpx cursor exec → Cursor runs independently
3. Cursor completes → write status: completed + result content
4. Script calls POST /hooks/wake → OpenClaw gateway wakes agent
5. Agent reads result file → pushes notification to chat
```

---

## 6. Troubleshooting & Pitfalls

| # | Issue | Symptom | Cause | Fix |
|---|-------|---------|-------|-----|
| 1 | JSON path backslash | `Bad escaped character in JSON` | Windows `\` is escape in JSON | Use forward slash `/` |
| 2 | npm same-name package | AI thinks cursor doesn't support ACP | `cursor-agent@1.0.3` npm package unrelated | `npm uninstall -g cursor-agent` |
| 3 | Command path invalid | acpx exits silently | config points to removed npm path | Use `cursor-agent acp` + PATH |
| 4 | WebSocket timeout | `gateway closed before ready` | Default 3s handshake, ACP bridge cold start slower | Remove VITEST guard + env 15s |
| 5 | acpx version too old | `Unrecognized key: "cursor"` | Built-in acpx 0.1.16 doesn't know cursor | Upgrade to 0.3.0 + disable version check |
| 6 | Plugin log pollutes stdio | `Failed to parse JSON message` | Plugin messages to stdout | `--log-level silent` |
| 7 | **session/load incompatible** | `AcpRuntimeError: code 1` | cursor-agent doesn't support session/load but claims so | **Patch shouldFallbackToNewSession** |
| 8 | Permission confirmation crash | `Permission prompt unavailable` | ACP session has no TTY | `permissionMode: approve-all` |
| 9 | hooks token conflict | Gateway startup fails | hooks.token same as gateway auth token | Use separate token |

---

## 7. File Inventory

### Configuration Files

| Path | Purpose | Action |
|------|---------|--------|
| `C:\Users\<YourUser>\.acpx\config.json` | acpx global config (agents, permissions) | Create |
| `E:\.openclaw\openclaw.json` | OpenClaw main config (ACP, plugins, hooks) | Edit |
| `E:\.openclaw\gateway.cmd` | Gateway startup script (PATH, env) | Edit |
| `E:\.openclaw\gateway.token` | Gateway auth token (read-only) | — |

### Script Files

| Path | Purpose | Action |
|------|---------|--------|
| `D:\nodejs\node_global\openclaw-acp.cmd` | OpenClaw ACP bridge wrapper | Create |
| `E:\tools\async_cursor.ps1` | Async task background script | Create |
| `E:\tools\dispatch_cursor.cmd` | Async task launcher | Create |
| `E:\tools\check_task.ps1` | Task status query tool | Create |

### Patched Source Files

| Path | Change |
|------|--------|
| `...\openclaw\dist\gateway-cli-C42NwqHk.js` | Remove VITEST guard in `getHandshakeTimeoutMs` |
| `...\openclaw\dist\gateway-cli-Bmg642Lj.js` | Same |
| `...\acpx\dist\session-C2Q8ktsN.js` | Fix `shouldFallbackToNewSession` |

### Runtime Directories

| Path | Purpose |
|------|---------|
| `C:\Users\<YourUser>\AppData\Local\cursor-agent\` | Cursor CLI install dir |
| `C:\Users\<YourUser>\.acpx\sessions\` | acpx session cache (can clear) |
| `E:\tools\results\` | Async task results |

---

## 8. Complete Configuration Reference

### 8.1 `C:\Users\<YourUser>\.acpx\config.json`

```json
{
  "defaultAgent": "cursor",
  "defaultPermissions": "approve-all",
  "ttl": 300,
  "format": "text",
  "agents": {
    "openclaw": {
      "command": "D:/nodejs/node_global/openclaw-acp.cmd --url ws://127.0.0.1:18789 --token <your-gateway-token>",
      "env": {
        "OPENCLAW_HIDE_BANNER": "1",
        "OPENCLAW_SUPPRESS_NOTES": "1",
        "PATH": "D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    },
    "cursor": {
      "command": "cursor-agent acp",
      "env": {
        "PATH": "C:/Users/<YourUser>/AppData/Local/cursor-agent;D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    }
  }
}
```

### 8.2 `E:\.openclaw\openclaw.json` (ACP + hooks section)

```json
{
  "acp": {
    "enabled": true,
    "backend": "acpx",
    "defaultAgent": "cursor",
    "allowedAgents": ["cursor", "codex", "claude-code"],
    "maxConcurrentSessions": 4
  },
  "hooks": {
    "enabled": true,
    "token": "<separate-hooks-token-must-differ-from-gateway-token>"
  },
  "plugins": {
    "entries": {
      "acpx": {
        "enabled": true,
        "config": {
          "expectedVersion": "any",
          "permissionMode": "approve-all",
          "nonInteractivePermissions": "deny"
        }
      }
    }
  }
}
```

### 8.3 acpx Source Patch (shouldFallbackToNewSession)

**File**: `...\openclaw\extensions\acpx\node_modules\acpx\dist\session-C2Q8ktsN.js`

```diff
 function shouldFallbackToNewSession(error, record) {
 	if (error instanceof TimeoutError || error instanceof InterruptedError) return false;
 	if (isAcpResourceNotFoundError(error)) return true;
+	const acpErr = extractAcpError(error);
+	if (acpErr && SESSION_CONTROL_UNSUPPORTED_ACP_CODES.has(acpErr.code)) return true;
 	if (!sessionHasAgentMessages(record)) {
 		if (isAcpQueryClosedBeforeResponseError(error)) return true;
-		if (extractAcpError(error)?.code === -32603) return true;
+		if (acpErr?.code === -32603) return true;
 	}
 	return false;
 }
```

**Note**: Replace `<YourUser>`, `D:\nodejs`, `D:\nvm`, `E:\` with your actual paths. For full script contents (`async_cursor.ps1`, `dispatch_cursor.cmd`, `check_task.ps1`), see the Chinese guide `openclaw-acp-cursor-guide.md`.

---

## 9. Maintenance Checklist

After upgrading OpenClaw or acpx, verify:

- [ ] `gateway-cli-*.js` — `getHandshakeTimeoutMs` VITEST guard not restored
- [ ] `session-C2Q8ktsN.js` (filename may change) — `shouldFallbackToNewSession` patch still applied
- [ ] `openclaw\extensions\acpx\node_modules\acpx` — version not downgraded
- [ ] `gateway.cmd` — PATH and env vars complete
- [ ] `~/.acpx/config.json` — paths still valid

> **Note**: Patches modify compiled files in `node_modules`. `npm install` or `npm update` will overwrite them. Re-apply after updates.
