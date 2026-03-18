# OpenClaw + ACP + Cursor IDE

## Introduction

This project provides step-by-step guides for integrating **OpenClaw** with **Cursor IDE** via the **Agent Client Protocol (ACP)**. Once configured, you can invoke Cursor's AI capabilities directly from chat clients such as Feishu or webchat using natural language—no need to switch between tools. The setup uses **acpx** as the ACP client, bridging OpenClaw's gateway with the Cursor agent.

**What you get**:

- Send coding tasks in plain language from your chat client
- OpenClaw routes requests to Cursor via ACP (JSON-RPC over stdio)
- Supports both short synchronous tasks and long-running tasks via background dispatch

**Architecture**:

```
Chat Client (Feishu/web) ←→ OpenClaw Gateway ←→ acpx plugin ←→ acpx CLI ←→ Cursor Agent (ACP)
```

**Requirements**: Windows 10, Node.js v22+, OpenClaw, Cursor IDE, acpx

---

## English

### Documentation

| Document | Language | Description |
|----------|-----------|-------------|
| [openclaw-acp-cursor-installation-guide-en.md](openclaw-acp-cursor-installation-guide-en.md) | English | Full installation guide (11 steps, verification, usage, troubleshooting) |
| [openclaw-acp-cursor-guide.md](openclaw-acp-cursor-guide.md) | 中文 | 完整配置指南（安装、验证、使用、踩坑记录） |
| [openclaw-cursor-acp-pitfalls.md](openclaw-cursor-acp-pitfalls.md) | 中文 | 踩坑记录与修复方案（9 个常见问题详解） |

### Quick Start

1. Install Cursor CLI: `irm 'https://cursor.com/install?win32=true' | iex`
2. Install acpx: `npm install -g acpx@latest`
3. Follow the [English installation guide](openclaw-acp-cursor-installation-guide-en.md) for full setup (config files, patches, gateway, etc.)

### Usage Modes

- **Synchronous**: Short tasks (~5 min) — send natural language in chat, OpenClaw calls Cursor and returns results in real time
- **Asynchronous**: Long tasks — background script dispatches to Cursor, notifies OpenClaw via hooks when done

---

## 中文

### 项目简介

本项目提供 **OpenClaw** 与 **Cursor IDE** 通过 **ACP（Agent Client Protocol）** 集成的配置指南与踩坑记录。配置完成后，可在飞书、webchat 等聊天端用自然语言调用 Cursor 的 AI 能力。

**架构**：

```
聊天端（飞书/web） ←→ OpenClaw Gateway ←→ acpx 插件 ←→ acpx CLI ←→ Cursor Agent (ACP)
```

**环境要求**：Windows 10、Node.js v22+、OpenClaw、Cursor IDE、acpx

### 文档列表

| 文档 | 语言 | 说明 |
|------|------|------|
| [openclaw-acp-cursor-installation-guide-en.md](openclaw-acp-cursor-installation-guide-en.md) | English | 完整安装手册（11 步、验证、使用、故障排除） |
| [openclaw-acp-cursor-guide.md](openclaw-acp-cursor-guide.md) | 中文 | 完整配置指南（安装、验证、使用、踩坑记录） |
| [openclaw-cursor-acp-pitfalls.md](openclaw-cursor-acp-pitfalls.md) | 中文 | 踩坑记录与修复方案（9 个常见问题详解） |

### 快速开始

1. 安装 Cursor CLI：`irm 'https://cursor.com/install?win32=true' | iex`
2. 安装 acpx：`npm install -g acpx@latest`
3. 按 [英文安装指南](openclaw-acp-cursor-installation-guide-en.md) 或 [中文配置指南](openclaw-acp-cursor-guide.md) 完成完整配置（配置文件、补丁、gateway 等）

### 使用方式

- **同步**：短任务（约 5 分钟内）— 在聊天中发送自然语言，OpenClaw 同步调用 Cursor 并返回结果
- **异步**：长任务 — 后台脚本派发给 Cursor，完成后通过 hooks 通知 OpenClaw
