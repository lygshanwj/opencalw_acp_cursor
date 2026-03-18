# OpenClaw + ACP + Cursor IDE 完整配置指南

> **环境**：Windows 10, Node.js v24.14.0 (nvm), OpenClaw 2026.3.12, acpx 0.3.0, Cursor CLI 2026.03.11  
> **日期**：2026-03-18  
> **目标**：让 OpenClaw 通过 ACP（Agent Client Protocol）调用 Cursor IDE 的 AI 能力

---

## 目录

- [一、架构概览](#一架构概览)
- [二、前置条件](#二前置条件)
- [三、安装步骤](#三安装步骤)
  - [步骤 1：安装 Cursor CLI](#步骤-1安装-cursor-cli)
  - [步骤 2：登录 Cursor CLI](#步骤-2登录-cursor-cli)
  - [步骤 3：安装 acpx](#步骤-3安装-acpx)
  - [步骤 4：配置 acpx](#步骤-4配置-acpx)
  - [步骤 5：创建 OpenClaw ACP wrapper 脚本](#步骤-5创建-openclaw-acp-wrapper-脚本)
  - [步骤 6：升级 OpenClaw 内置 acpx 插件](#步骤-6升级-openclaw-内置-acpx-插件)
  - [步骤 7：配置 OpenClaw ACP](#步骤-7配置-openclaw-acp)
  - [步骤 8：修复 WebSocket 握手超时](#步骤-8修复-websocket-握手超时)
  - [步骤 9：修复 acpx session/load 兼容性 Bug](#步骤-9修复-acpx-sessionload-兼容性-bug)
  - [步骤 10：配置权限模式](#步骤-10配置权限模式)
  - [步骤 11：更新 gateway.cmd 并重启](#步骤-11更新-gatewaycmd-并重启)
- [四、验证测试](#四验证测试)
- [五、使用方式](#五使用方式)
  - [方式 A：同步 ACP 调用（适合短任务）](#方式-a同步-acp-调用适合短任务)
  - [方式 B：异步后台派发（适合长任务）](#方式-b异步后台派发适合长任务)
- [六、踩坑记录与解决方案](#六踩坑记录与解决方案)
- [七、所有涉及文件清单](#七所有涉及文件清单)
- [八、完整配置文件内容](#八完整配置文件内容)
- [九、完整脚本文件内容](#九完整脚本文件内容)

---

## 一、架构概览

```
┌──────────────┐     WebSocket      ┌──────────────────┐     stdio/JSON-RPC     ┌───────────────┐
│  用户聊天端    │ ◄────────────────► │  OpenClaw Gateway │ ◄──────────────────── │  Cursor Agent  │
│ (飞书/webchat) │                   │  (port 18789)     │    acpx 插件            │  (ACP Server)  │
└──────────────┘                    └──────────────────┘                        └───────────────┘
                                           │
                                    ┌──────┴──────┐
                                    │  acpx CLI    │
                                    │ (ACP Client) │
                                    └─────────────┘
```

**调用链**：用户消息 → OpenClaw Agent → acpx 插件 → acpx CLI → cursor-agent acp → Cursor AI → 返回结果

**通信协议**：ACP (Agent Client Protocol)，基于 JSON-RPC over stdio

---

## 二、前置条件

| 组件 | 要求 | 确认命令 |
|------|------|----------|
| Node.js | v22+ (推荐 v24) | `node -v` |
| npm | v11+ | `npm -v` |
| OpenClaw | 已安装且 gateway 运行中 | `openclaw doctor` |
| Cursor IDE | 已安装（不需要打开） | — |
| Windows PATH | 包含`node_global` | `echo $env:PATH` |

---

## 三、安装步骤

### 步骤 1：安装 Cursor CLI

```powershell
irm 'https://cursor.com/install?win32=true' | iex
```

安装位置：`C:\Users\Administrator\AppData\Local\cursor-agent\`

验证：
```powershell
& "C:\Users\Administrator\AppData\Local\cursor-agent\cursor-agent.cmd" --version
# 预期输出: 2026.03.11-6dfa30c
```

> **⚠️ 坑 1：不要用 npm 安装 cursor-agent**  
> npm 上有一个无关的 `cursor-agent@1.0.3` 包，会干扰 OpenClaw 判断。  
> 如果已安装，务必先卸载：`npm uninstall -g cursor-agent`

---

### 步骤 2：登录 Cursor CLI

```powershell
cursor-agent login
```

按提示在浏览器中完成 Cursor 账号认证。

验证：
```powershell
cursor-agent auth status
```

---

### 步骤 3：安装 acpx

```powershell
npm install -g acpx@latest
```

验证：
```powershell
acpx --version
# 预期输出: 0.3.0
```

---

### 步骤 4：配置 acpx

创建/编辑 `C:\Users\Administrator\.acpx\config.json`：

```json
{
  "defaultAgent": "cursor",
  "defaultPermissions": "approve-all",
  "ttl": 300,
  "format": "text",
  "agents": {
    "openclaw": {
      "command": "D:/nodejs/node_global/openclaw-acp.cmd --url ws://127.0.0.1:18789 --token <你的gateway-token>",
      "env": {
        "OPENCLAW_HIDE_BANNER": "1",
        "OPENCLAW_SUPPRESS_NOTES": "1",
        "PATH": "D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    },
    "cursor": {
      "command": "cursor-agent acp",
      "env": {
        "PATH": "C:/Users/Administrator/AppData/Local/cursor-agent;D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    }
  }
}
```

获取 gateway token：
```powershell
Get-Content "E:\.openclaw\gateway.token"
```

> **⚠️ 坑 2：JSON 中的路径必须用正斜杠 `/` 或双反斜杠 `\\`**  
> 错误写法：`"d:\cursor\resources\app\bin\cursor.cmd acp"`  
> JSON 会将 `\c`、`\r`、`\a` 解释为转义字符，导致解析失败。

> **⚠️ 坑 3：cursor command 不要使用绝对路径指向 node_modules**  
> 直接写 `"cursor-agent acp"` 并通过 `env.PATH` 确保能找到二进制。

---

### 步骤 5：创建 OpenClaw ACP wrapper 脚本

创建文件 `D:\nodejs\node_global\openclaw-acp.cmd`：

```batch
@ECHO off
SET "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;%PATH%"
SET "OPENCLAW_HIDE_BANNER=1"
SET "OPENCLAW_SUPPRESS_NOTES=1"
"D:\nvm\v24.14.0\node.exe" "D:\nodejs\node_global\node_modules\openclaw\openclaw.mjs" --log-level silent acp %*
```

> **⚠️ 坑 4：必须加 `--log-level silent`**  
> OpenClaw 的插件注册消息（如 `[plugins] feishu_doc: Registered...`）会通过 stdout 输出，  
> 污染 ACP 的 JSON-RPC stdio 通道，导致 acpx 报 JSON 解析错误。  
> `OPENCLAW_HIDE_BANNER` 和 `OPENCLAW_SUPPRESS_NOTES` 也是为了抑制非 JSON 输出。

---

### 步骤 6：升级 OpenClaw 内置 acpx 插件

OpenClaw 自带的 acpx 插件版本可能过低（如 0.1.16），不支持 `cursor` agent。

```powershell
# 进入 OpenClaw 的 acpx 插件目录
cd D:\nodejs\node_global\node_modules\openclaw\extensions\acpx

# 升级到最新版
npm install acpx@0.3.0

# 禁用严格版本检查（否则版本不匹配时 OpenClaw 会拒绝加载插件）
openclaw config set plugins.entries.acpx.config.expectedVersion any
```

> **⚠️ 坑 5：内置 acpx 版本过低**  
> 旧版 acpx 只认识 `codex` 等 agent，不认识 `cursor`，会报错：  
> `config reload skipped (invalid config): acp.runtime: Unrecognized key: "cursor"`

---

### 步骤 7：配置 OpenClaw ACP

```powershell
# 启用 ACP
openclaw config set acp.enabled true
openclaw config set acp.backend acpx
openclaw config set acp.defaultAgent cursor
openclaw config set acp.maxConcurrentSessions 4

# 配置允许的 agent 列表（根据需要调整）
# 直接编辑 E:\.openclaw\openclaw.json，在 acp 下添加：
# "allowedAgents": ["cursor", "codex", "claude-code"]

# 启用 hooks（用于异步任务通知）
openclaw config set hooks.enabled true
openclaw config set hooks.token "<生成一个独立的token>"
```

> **⚠️ 坑 6：hooks.token 不能与 gateway auth token 相同**  
> 否则 gateway 启动会报错：  
> `Error: Invalid config: hooks.token must not match gateway auth token`  
> 需要生成一个独立的 token 字符串。

生成随机 token 的方法：
```powershell
-join ((48..57) + (97..122) | Get-Random -Count 32 | ForEach-Object { [char]$_ })
```

---

### 步骤 8：修复 WebSocket 握手超时

OpenClaw 网关默认 WebSocket 握手超时为 3 秒，ACP bridge 冷启动（加载插件）常常超过这个时间。

**修改文件（2 个）：**
- `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-C42NwqHk.js`
- `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-Bmg642Lj.js`

在这两个文件中搜索 `getHandshakeTimeoutMs` 函数，找到类似：

```javascript
function getHandshakeTimeoutMs() {
    if (process.env.VITEST) {
        const override = parseInt(process.env.OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS, 10);
        if (Number.isFinite(override) && override > 0) return override;
    }
    return 3000;
}
```

**修改为**（移除 `VITEST` 检查）：

```javascript
function getHandshakeTimeoutMs() {
    const override = parseInt(process.env.OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS, 10);
    if (Number.isFinite(override) && override > 0) return override;
    return 3000;
}
```

然后在 `gateway.cmd` 中设置环境变量（见步骤 11）。

> **⚠️ 坑 7：WebSocket 3 秒握手超时太短**  
> 表现为：`gateway closed before ready (1000): no close reason`  
> 原因是 `OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS` 环境变量被 `VITEST` 守卫保护，  
> 只在测试环境才生效。需要移除这个守卫。

---

### 步骤 9：修复 acpx session/load 兼容性 Bug

**这是整个集成中最关键的一个 Bug。**

**文件：** `D:\nodejs\node_global\node_modules\openclaw\extensions\acpx\node_modules\acpx\dist\session-C2Q8ktsN.js`

搜索 `shouldFallbackToNewSession` 函数（约第 2929 行）。

**修改前：**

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

**修改后：**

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

**同时清除旧的 session 缓存：**

```powershell
Remove-Item "C:\Users\Administrator\.acpx\sessions\*" -Force
```

> **⚠️ 坑 8：acpx session/load 与 cursor-agent 不兼容（核心 Bug）**  
>
> **根因分析：**  
> 1. OpenClaw 网关通过 acpx 的 `prompt` 模式（持久会话）调用 cursor-agent  
> 2. `prompt` 模式会尝试 `session/load` 恢复已有会话  
> 3. cursor-agent 在 initialize 中声称支持 `loadSession`，但实际调用时返回 `-32602 Invalid params`  
> 4. acpx 的 `shouldFallbackToNewSession()` 不处理 `-32602`，直接抛出异常  
> 5. 进程退出码 1 → OpenClaw 报 `AcpRuntimeError: acpx exited with code 1`  
>
> **为什么 `acpx cursor exec` 能用但 `prompt` 不行？**  
> `exec` 模式每次都创建新 session（`session/new`），不触发 `session/load`。  
>
> **已提交 Issue：** https://github.com/openclaw/acpx/issues/152  
>
> **修复说明：**  
> `SESSION_CONTROL_UNSUPPORTED_ACP_CODES = new Set([-32601, -32602])` 已存在于同文件第 617 行，  
> 只需在 `shouldFallbackToNewSession` 中添加对它的检查。  
> 修改后，`session/load` 返回 `-32602` 时会自动 fallback 到 `session/new`。

---

### 步骤 10：配置权限模式

```powershell
# OpenClaw 侧
openclaw config set plugins.entries.acpx.config.permissionMode approve-all
openclaw config set plugins.entries.acpx.config.nonInteractivePermissions deny
```

acpx 侧已在步骤 4 的 config.json 中设置 `"defaultPermissions": "approve-all"`。

> **⚠️ 坑 9：ACP 会话无 TTY，权限确认会崩溃**  
> 默认 `permissionMode=approve-reads`，写操作需要交互式确认，  
> 但 ACP 会话通过 stdio 通信，没有 TTY，无法弹出确认提示。  
> 报错：`Permission prompt unavailable in non-interactive mode`

---

### 步骤 11：更新 gateway.cmd 并重启

编辑 `E:\.openclaw\gateway.cmd`，确保内容如下：

```batch
@echo off
rem OpenClaw Gateway (v2026.3.12)
set "TMPDIR=C:\Users\Administrator\AppData\Local\Temp"
set "OPENCLAW_HOME=E:\"
set "OPENCLAW_GATEWAY_PORT=18789"
set "OPENCLAW_SYSTEMD_UNIT=openclaw-gateway.service"
set "OPENCLAW_WINDOWS_TASK_NAME=OpenClaw Gateway"
set "OPENCLAW_SERVICE_MARKER=openclaw"
set "OPENCLAW_SERVICE_KIND=gateway"
set "OPENCLAW_SERVICE_VERSION=2026.3.12"
set "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;C:\Users\Administrator\AppData\Local\cursor-agent;%PATH%"
set "OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS=15000"
D:\nvm\v24.14.0\node.exe D:\nodejs\node_global\node_modules\openclaw\dist\index.js gateway --port 18789
```

**关键行说明：**
- `PATH` 中包含 `cursor-agent` 目录，确保 gateway 子进程能找到 `cursor-agent.cmd`
- `OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS=15000` 将 WebSocket 握手超时从 3 秒延长到 15 秒

重启 gateway：
```powershell
openclaw gateway restart
```

---

## 四、验证测试

### 测试 1：acpx 直连 Cursor

```powershell
acpx cursor exec "Reply with: HELLO"
```

预期输出：
```
[client] initialize (running)
[client] session/new (running)
HELLO
[done] end_turn
```

### 测试 2：OpenClaw 通过 ACP 调用 Cursor

```powershell
openclaw agent --message "/acp spawn cursor" --session-id main --timeout 60
```

预期输出包含 `Spawned ACP session`。

### 测试 3：通过聊天发送任务

在飞书或 webchat 中直接对 OpenClaw 说：

```
用 Cursor 帮我在 E:\AICode\test 目录创建一个 hello.py，内容是 print("Hello World")
```

OpenClaw 会自动通过 ACP 将任务派发给 Cursor 执行。

---

## 五、使用方式

### 方式 A：同步 ACP 调用（适合短任务）

适合预计 5 分钟内完成的任务。在聊天窗口直接对 OpenClaw 说自然语言指令，OpenClaw 会同步调用 Cursor 并返回结果。

```
帮我用 Cursor 改一下 E:\project\main.py 中的 bug
```

**特点：** 实时返回结果，但等待期间该 ACP 会话被占用。

### 方式 B：异步后台派发（适合长任务）

适合预计超过 5 分钟的复杂任务（如创建完整项目）。

**原理：** 用后台 PowerShell 脚本包装 acpx 调用，OpenClaw agent 立即返回，脚本在后台等待 Cursor 完成后通过 hooks wake API 通知 OpenClaw。

#### 启动任务

PowerShell：
```powershell
Start-Process -FilePath "powershell.exe" -ArgumentList '-ExecutionPolicy Bypass -File "E:\tools\async_cursor.ps1" -TaskId "my-task-001" -Workspace "E:\AICode\myproject" -Prompt "用 Next.js 构建博客系统"' -WindowStyle Hidden
```

CMD：
```batch
E:\tools\dispatch_cursor.cmd my-task-001 E:\AICode\myproject "用 Next.js 构建博客系统"
```

#### 查询任务状态

```powershell
# 查单个任务
powershell -File E:\tools\check_task.ps1 -TaskId my-task-001

# 列出所有任务
powershell -File E:\tools\check_task.ps1 -ListAll
```

#### 异步流程

```
1. 启动后台脚本 → 写入 status: running → agent 立即返回
2. 后台脚本调用 acpx cursor exec → Cursor 独立执行
3. Cursor 完成 → 写入 status: completed + 结果内容
4. 脚本调用 POST /hooks/wake → OpenClaw gateway 唤醒 agent
5. Agent 读取结果文件 → 推送通知到聊天
```

---

## 六、踩坑记录与解决方案

| # | 问题 | 现象 | 原因 | 修复 |
|---|------|------|------|------|
| 1 | JSON 路径反斜杠 | `Bad escaped character in JSON` | Windows `\` 在 JSON 中是转义符 | 用正斜杠 `/` |
| 2 | npm 同名包干扰 | AI 认为 cursor 不支持 ACP | `cursor-agent@1.0.3` npm 包与 Cursor CLI 无关 | `npm uninstall -g cursor-agent` |
| 3 | 命令路径失效 | acpx 静默退出 | config 指向已删除的 npm 包路径 | 改用 `cursor-agent acp` + PATH |
| 4 | WebSocket 超时 | `gateway closed before ready` | 默认 3 秒握手超时，ACP bridge 冷启动更慢 | 移除 VITEST 守卫 + 环境变量 15s |
| 5 | acpx 版本过低 | `Unrecognized key: "cursor"` | 内置 acpx 0.1.16 不识别 cursor | 升级到 0.3.0 + 禁用版本检查 |
| 6 | 插件日志污染 stdio | `Failed to parse JSON message` | 插件消息写入 stdout | `--log-level silent` |
| 7 | **session/load 不兼容** | `AcpRuntimeError: code 1` | cursor-agent 不支持 session/load 但声称支持 | **修改 shouldFallbackToNewSession 源码** |
| 8 | 权限确认崩溃 | `Permission prompt unavailable` | ACP 会话无 TTY | `permissionMode: approve-all` |
| 9 | hooks token 冲突 | gateway 启动失败 | hooks.token 与 gateway auth token 相同 | 设置独立 token |

---

## 七、所有涉及文件清单

### 配置文件

| 文件路径 | 作用 | 创建/修改 |
|----------|------|-----------|
| `C:\Users\Administrator\.acpx\config.json` | acpx 全局配置（agent 定义、权限） | 创建 |
| `E:\.openclaw\openclaw.json` | OpenClaw 主配置（ACP、插件、hooks） | 修改 |
| `E:\.openclaw\gateway.cmd` | Gateway 启动脚本（PATH、环境变量） | 修改 |
| `E:\.openclaw\gateway.token` | Gateway 认证 token（只读） | — |

### 脚本文件

| 文件路径 | 作用 | 创建/修改 |
|----------|------|-----------|
| `D:\nodejs\node_global\openclaw-acp.cmd` | OpenClaw ACP bridge wrapper | 创建 |
| `E:\tools\async_cursor.ps1` | 异步任务后台执行脚本 | 创建 |
| `E:\tools\dispatch_cursor.cmd` | 异步任务便捷启动入口 | 创建 |
| `E:\tools\check_task.ps1` | 任务状态查询工具 | 创建 |

### 需要补丁的源码文件

| 文件路径 | 修改内容 |
|----------|----------|
| `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-C42NwqHk.js` | 移除 `getHandshakeTimeoutMs` 中的 VITEST 守卫 |
| `D:\nodejs\node_global\node_modules\openclaw\dist\gateway-cli-Bmg642Lj.js` | 同上 |
| `D:\nodejs\node_global\node_modules\openclaw\extensions\acpx\node_modules\acpx\dist\session-C2Q8ktsN.js` | 修复 `shouldFallbackToNewSession` 函数 |

### 运行时目录

| 路径 | 作用 |
|------|------|
| `C:\Users\Administrator\AppData\Local\cursor-agent\` | Cursor CLI 安装目录 |
| `C:\Users\Administrator\.acpx\sessions\` | acpx session 缓存（可清除） |
| `E:\tools\results\` | 异步任务结果目录 |

---

## 八、完整配置文件内容

### 1. `C:\Users\Administrator\.acpx\config.json`

```json
{
  "defaultAgent": "cursor",
  "defaultPermissions": "approve-all",
  "ttl": 300,
  "format": "text",
  "agents": {
    "openclaw": {
      "command": "D:/nodejs/node_global/openclaw-acp.cmd --url ws://127.0.0.1:18789 --token <你的gateway-token>",
      "env": {
        "OPENCLAW_HIDE_BANNER": "1",
        "OPENCLAW_SUPPRESS_NOTES": "1",
        "PATH": "D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    },
    "cursor": {
      "command": "cursor-agent acp",
      "env": {
        "PATH": "C:/Users/Administrator/AppData/Local/cursor-agent;D:/nodejs/node_global;D:/nvm;D:/nodejs"
      }
    }
  }
}
```

### 2. `E:\.openclaw\openclaw.json`（ACP + hooks 相关部分）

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
    "token": "<独立的hooks-token，不能与gateway-token相同>"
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

### 3. `E:\.openclaw\gateway.cmd`

```batch
@echo off
rem OpenClaw Gateway (v2026.3.12)
set "TMPDIR=C:\Users\Administrator\AppData\Local\Temp"
set "OPENCLAW_HOME=E:\"
set "OPENCLAW_GATEWAY_PORT=18789"
set "OPENCLAW_SYSTEMD_UNIT=openclaw-gateway.service"
set "OPENCLAW_WINDOWS_TASK_NAME=OpenClaw Gateway"
set "OPENCLAW_SERVICE_MARKER=openclaw"
set "OPENCLAW_SERVICE_KIND=gateway"
set "OPENCLAW_SERVICE_VERSION=2026.3.12"
set "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;C:\Users\Administrator\AppData\Local\cursor-agent;%PATH%"
set "OPENCLAW_TEST_HANDSHAKE_TIMEOUT_MS=15000"
D:\nvm\v24.14.0\node.exe D:\nodejs\node_global\node_modules\openclaw\dist\index.js gateway --port 18789
```

### 4. `D:\nodejs\node_global\openclaw-acp.cmd`

```batch
@ECHO off
SET "PATH=D:\nodejs\node_global;D:\nvm;D:\nodejs;%PATH%"
SET "OPENCLAW_HIDE_BANNER=1"
SET "OPENCLAW_SUPPRESS_NOTES=1"
"D:\nvm\v24.14.0\node.exe" "D:\nodejs\node_global\node_modules\openclaw\openclaw.mjs" --log-level silent acp %*
```

---

## 九、完整脚本文件内容

### 1. `E:\tools\async_cursor.ps1`（异步任务后台脚本）

```powershell
<#
.SYNOPSIS
    异步调用 Cursor (通过 acpx) 执行长任务，完成后通知 OpenClaw。
.DESCRIPTION
    此脚本由 OpenClaw agent 以后台进程方式启动。
    内部调用 acpx cursor exec 同步等待 Cursor 完成，
    完成后将结果写入 JSON 文件并通过 wake API 通知 OpenClaw。
.EXAMPLE
    Start-Process -FilePath "powershell.exe" -ArgumentList '-ExecutionPolicy Bypass -File "E:\tools\async_cursor.ps1" -TaskId "blog-001" -Prompt "构建一个博客系统"' -WindowStyle Hidden
#>

param(
    [Parameter(Mandatory=$true)]
    [string]$TaskId,

    [Parameter(Mandatory=$true)]
    [string]$Prompt,

    [string]$Workspace = "E:\AICode",
    [string]$ResultDir = "E:\tools\results",
    [string]$GatewayUrl = "http://127.0.0.1:18789/hooks",
    [string]$GatewayToken = "<你的hooks-token>",
    [int]$TimeoutSeconds = 1800
)

$ErrorActionPreference = "Continue"
$env:PATH = "C:\Users\Administrator\AppData\Local\cursor-agent;D:\nodejs\node_global;D:\nvm;D:\nodejs;$env:PATH"

$startTime = Get-Date
$resultFile = Join-Path $ResultDir "$TaskId.json"
$logFile = Join-Path $ResultDir "$TaskId.log"

if (!(Test-Path $ResultDir)) { New-Item -ItemType Directory -Path $ResultDir -Force | Out-Null }
if (!(Test-Path $Workspace)) { New-Item -ItemType Directory -Path $Workspace -Force | Out-Null }

# 写入进行中状态
@{
    taskId    = $TaskId
    status    = "running"
    workspace = $Workspace
    prompt    = $Prompt
    startTime = $startTime.ToString("yyyy-MM-ddTHH:mm:ss")
} | ConvertTo-Json -Depth 3 | Set-Content -Path $resultFile -Encoding UTF8

"[$($startTime.ToString('HH:mm:ss'))] Task started: $TaskId" | Out-File -FilePath $logFile -Encoding UTF8

$output = ""
$exitCode = 0

try {
    $fullPrompt = @"
Working directory: $Workspace
Please complete the following task in the specified working directory.

$Prompt
"@

    "[$((Get-Date).ToString('HH:mm:ss'))] Calling acpx cursor exec..." | Out-File -FilePath $logFile -Append -Encoding UTF8

    $acpxJs = "D:\nodejs\node_global\node_modules\acpx\dist\cli.js"
    $nodeExe = "D:\nvm\v24.14.0\node.exe"
    $stdoutFile = "$ResultDir\$TaskId.stdout.tmp"
    $stderrFile = "$ResultDir\$TaskId.stderr.tmp"

    $process = Start-Process -FilePath $nodeExe `
        -ArgumentList "`"$acpxJs`"", "cursor", "exec", "`"$fullPrompt`"" `
        -WorkingDirectory $Workspace `
        -NoNewWindow -Wait -PassThru `
        -RedirectStandardOutput $stdoutFile `
        -RedirectStandardError $stderrFile

    $exitCode = $process.ExitCode
    $stdout = if (Test-Path $stdoutFile) { Get-Content $stdoutFile -Raw -Encoding UTF8 } else { "" }
    $stderr = if (Test-Path $stderrFile) { Get-Content $stderrFile -Raw -Encoding UTF8 } else { "" }
    $output = $stdout
    if ($stderr) { $output += "`n[stderr]: $stderr" }
    Remove-Item $stdoutFile -Force -ErrorAction SilentlyContinue
    Remove-Item $stderrFile -Force -ErrorAction SilentlyContinue
} catch {
    $output = "Exception: $($_.Exception.Message)"
    $exitCode = 1
    "[$((Get-Date).ToString('HH:mm:ss'))] Error: $($_.Exception.Message)" | Out-File -FilePath $logFile -Append -Encoding UTF8
}

$endTime = Get-Date
$elapsed = ($endTime - $startTime).TotalSeconds
$status = if ($exitCode -eq 0) { "completed" } else { "failed" }

"[$($endTime.ToString('HH:mm:ss'))] Task $status (exit=$exitCode, elapsed=$([math]::Round($elapsed))s)" | Out-File -FilePath $logFile -Append -Encoding UTF8

# 截断过长输出
$maxLen = 5000
$truncatedOutput = $output
if ($output.Length -gt $maxLen) {
    $half = [math]::Floor($maxLen / 2)
    $truncatedOutput = $output.Substring(0, $half) + "`n`n... [truncated $($output.Length - $maxLen) chars] ...`n`n" + $output.Substring($output.Length - $half)
}

@{
    taskId    = $TaskId
    status    = $status
    exitCode  = $exitCode
    workspace = $Workspace
    prompt    = $Prompt
    output    = $truncatedOutput
    startTime = $startTime.ToString("yyyy-MM-ddTHH:mm:ss")
    endTime   = $endTime.ToString("yyyy-MM-ddTHH:mm:ss")
    elapsed   = [math]::Round($elapsed, 1)
} | ConvertTo-Json -Depth 3 | Set-Content -Path $resultFile -Encoding UTF8

"[$($endTime.ToString('HH:mm:ss'))] Result written to $resultFile" | Out-File -FilePath $logFile -Append -Encoding UTF8

# 发送 wake event 通知 OpenClaw
$wakeBody = @{
    text = "Cursor async task $status`: $TaskId ($([math]::Round($elapsed))s). Result: $resultFile"
    mode = "now"
} | ConvertTo-Json

try {
    Invoke-RestMethod -Uri "$GatewayUrl/wake" -Method POST `
        -Headers @{ "Authorization" = "Bearer $GatewayToken" } `
        -Body $wakeBody -ContentType "application/json; charset=utf-8" -TimeoutSec 10
    "[$((Get-Date).ToString('HH:mm:ss'))] Wake event sent successfully" | Out-File -FilePath $logFile -Append -Encoding UTF8
} catch {
    "[$((Get-Date).ToString('HH:mm:ss'))] Wake event failed: $($_.Exception.Message)" | Out-File -FilePath $logFile -Append -Encoding UTF8
}

"[$((Get-Date).ToString('HH:mm:ss'))] Script finished." | Out-File -FilePath $logFile -Append -Encoding UTF8
```

### 2. `E:\tools\dispatch_cursor.cmd`（便捷启动入口）

```batch
@echo off
REM 异步派发任务到 Cursor
REM 用法: dispatch_cursor.cmd <TaskId> <Workspace> <Prompt>
REM 示例: dispatch_cursor.cmd blog-001 E:\AICode\blog "构建一个博客系统"

if "%~1"=="" (
    echo Usage: dispatch_cursor.cmd ^<TaskId^> ^<Workspace^> ^<Prompt^>
    exit /b 1
)

start "" powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File "E:\tools\async_cursor.ps1" -TaskId "%~1" -Workspace "%~2" -Prompt "%~3"
echo [dispatch] Task %~1 dispatched to Cursor (background).
echo [dispatch] Result will be written to E:\tools\results\%~1.json
```

### 3. `E:\tools\check_task.ps1`（任务状态查询）

```powershell
<#
.SYNOPSIS
    查询异步 Cursor 任务状态。
.EXAMPLE
    powershell -File E:\tools\check_task.ps1 -TaskId blog-001
    powershell -File E:\tools\check_task.ps1 -ListAll
#>

param(
    [string]$TaskId,
    [switch]$ListAll,
    [string]$ResultDir = "E:\tools\results"
)

if ($ListAll) {
    $files = Get-ChildItem -Path $ResultDir -Filter "*.json" -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending
    if ($files.Count -eq 0) { Write-Host "No tasks found."; return }
    Write-Host ("{0,-25} {1,-12} {2,-10} {3}" -f "TaskId", "Status", "Elapsed", "Workspace")
    Write-Host ("{0,-25} {1,-12} {2,-10} {3}" -f "------", "------", "-------", "---------")
    foreach ($f in $files) {
        $data = Get-Content $f.FullName -Raw -Encoding UTF8 | ConvertFrom-Json
        $elapsedStr = if ($data.elapsed) { "$($data.elapsed)s" } else { "-" }
        Write-Host ("{0,-25} {1,-12} {2,-10} {3}" -f $data.taskId, $data.status, $elapsedStr, $data.workspace)
    }
    return
}

if (-not $TaskId) { Write-Host "Usage: check_task.ps1 -TaskId <id> | -ListAll"; return }

$resultFile = Join-Path $ResultDir "$TaskId.json"
if (!(Test-Path $resultFile)) { Write-Host "Task not found: $TaskId"; return }

$data = Get-Content $resultFile -Raw -Encoding UTF8 | ConvertFrom-Json
Write-Host "=== Task: $($data.taskId) ==="
Write-Host "Status:    $($data.status)"
Write-Host "Workspace: $($data.workspace)"
Write-Host "Prompt:    $($data.prompt)"
Write-Host "Start:     $($data.startTime)"

if ($data.status -eq "running") {
    Write-Host "Task is still running..."
} else {
    Write-Host "End:       $($data.endTime)"
    Write-Host "Elapsed:   $($data.elapsed)s"
    Write-Host "Exit Code: $($data.exitCode)"
    Write-Host ""
    Write-Host "=== Output ==="
    Write-Host $data.output
}
```

### 4. acpx 源码补丁（shouldFallbackToNewSession）

**文件：** `D:\nodejs\node_global\node_modules\openclaw\extensions\acpx\node_modules\acpx\dist\session-C2Q8ktsN.js`

**补丁 diff：**

```diff
 //#region src/session-runtime/connect-load.ts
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

**关联常量（同文件，约第 617 行）：**

```javascript
const SESSION_CONTROL_UNSUPPORTED_ACP_CODES = new Set([-32601, -32602]);
```

> **⚠️ 注意：** 此补丁修改的是 `node_modules` 中的编译文件。`npm install` 或 `npm update` 会覆盖。  
> 更新后需重新应用。已向上游提交 Issue：https://github.com/openclaw/acpx/issues/152

---

## 附：更新维护检查清单

升级 OpenClaw 或 acpx 后，需重新检查以下项目：

- [ ] `gateway-cli-*.js` 中的 `getHandshakeTimeoutMs` VITEST 守卫是否被还原
- [ ] `session-C2Q8ktsN.js`（文件名可能变化）中的 `shouldFallbackToNewSession` 补丁是否丢失
- [ ] `openclaw\extensions\acpx\node_modules\acpx` 版本是否被降级
- [ ] `gateway.cmd` 中的 PATH 和环境变量是否完整
- [ ] `~/.acpx/config.json` 中的路径是否仍然有效
