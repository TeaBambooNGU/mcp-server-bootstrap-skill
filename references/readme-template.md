# README Template for MCP Server Delivery

> 目标：让 Codex / Claude Code 仅凭 README 就能完成配置与连接。

## 1. Project Overview

- Server name:
- Purpose:
- Runtime:
- Supported transports:

## 2. Features

- Tool 1:
- Tool 2:
- Tool 3:

## 3. Prerequisites

- Runtime version:
- Package manager:
- Required env vars:

## 4. Quick Start

### 4.1 Install

```bash
# python or node install commands
```

### 4.2 Configure

```bash
# export env vars
```

### 4.3 Run

```bash
# stdio or http start command
```

## 5. Tool Specifications

对每个 tool 提供：

- Name
- Description
- Input schema (JSON)
- Output schema/example
- Example request/response
- Error behavior

## 6. Client Integration

### 6.1 Codex

提供可直接复制的配置片段（stdio 或 http）：

```toml
# codex MCP config example
```

### 6.2 Claude Code

提供可直接复制的命令或配置：

```bash
# claude mcp add ...
```

或

```json
{
  "mcpServers": {
    "your-server": {
      "command": "...",
      "args": ["..."]
    }
  }
}
```

## 7. Authentication & Security

- Auth mode:
- Token/API key placement:
- Least-privilege guidance:
- Secret redaction and logging policy:

## 8. Development

```bash
# lint
# test
# typecheck
```

## 9. Troubleshooting

- Server not discovered
- Tool invocation fails
- Auth failed
- Timeout / network issue

## 10. Verification Checklist

- [ ] Server starts successfully
- [ ] Tools are discoverable
- [ ] Success and failure paths tested
- [ ] Codex config validated
- [ ] Claude Code config validated
