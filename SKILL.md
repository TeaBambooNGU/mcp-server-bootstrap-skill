---
name: mcp-server-bootstrap
description: 规划并落地可交付的 MCP Server（Python 或 Node.js）。当用户要新建/重构 MCP Server、定义 tools 清单与能力边界、补齐缺失上下文、输出可直接接入 Codex/Claude Code 的完整 README 时使用。先明确 server 名称、运行时、transport、认证、工具 schema 与验收标准，再实现与交付。
---

# MCP Server Bootstrap

## Overview

将“想做一个 MCP Server”转成可执行交付：先补齐需求上下文，再按选定运行时（Python/Node.js）实现服务与工具，最后输出可直接接入客户端的完整 README 与配置片段。

## Canonical Baseline（固定参考基线）

MCP 创建全流程默认参考 [modelcontextprotocol.info/llms-full.txt](https://modelcontextprotocol.info/llms-full.txt)。

- 需求澄清、协议设计、工具暴露、客户端接入、调试与验收都应对齐该文档
- 若本技能中的示例与官方流程冲突，以该文档为准并在交付中显式说明差异

## SDK Selection（名称固定）

除非用户明确要求其他实现，否则 SDK 选择固定为：

- Python：`modelcontextprotocol/python-sdk`（官方 Python MCP SDK，FastMCP 风格）  
  Repo: [github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
- Node.js/TypeScript：`modelcontextprotocol/typescript-sdk`（官方 TypeScript MCP SDK）  
  Repo: [github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)

## Workflow

### 1) Intake Gate（缺失上下文先补齐）

先收集并确认以下信息；若缺少任意项，明确向用户提问，不要静默假设：

- Server 基本信息
  - MCP server 名称（显示名/包名）
  - 目标运行时：`python` 或 `nodejs`
  - 目标部署方式：本地 `stdio`、远程 `http`，或两者
- Tool 设计
  - tools 列表（名称、用途、输入 schema、输出格式）
  - 每个 tool 的副作用级别（只读 / 写操作）
  - 错误码与失败语义（参数错误、鉴权失败、上游失败）
- 认证与安全
  - 是否需要 API key / OAuth / 无认证
  - 速率限制、审计日志、敏感信息处理要求
- 工程与交付
  - 包管理器（`uv`/`pip` 或 `npm`/`pnpm`）
  - 测试范围（最少 smoke test）
  - 交付物：源码、README、示例配置、运行命令

若用户尚未想清楚，提供“最小可用默认方案”并明确标注为默认值，等待确认后再编码。

### 2) 设计确认（先计划再实现）

先给出简洁实现计划并获得确认。计划至少包含：

1. 目录结构与关键文件
2. 工具接口定义（名称 + schema）
3. 传输层与认证策略
4. 验证方式（本地启动 + 调用 + 错误分支）
5. README 结构与客户端接入片段

### 3) 实现服务骨架

根据用户选择的运行时创建项目骨架：

- Python 路线：使用 `modelcontextprotocol/python-sdk`（FastMCP 风格）
- Node.js 路线：使用 `modelcontextprotocol/typescript-sdk`
- 若用户要求偏离上述 SDK，先说明取舍与风险，再执行替代方案

实现时保持：

- Tool 名称语义清晰，输入 schema 严格
- 错误信息可定位（参数、认证、上游）
- 关键行为可观测（必要日志）

### 4) 实现 tools 与业务逻辑

对每个 tool 执行以下步骤：

1. 定义输入 schema（字段、必填、约束、示例）
2. 实现执行逻辑（包含异常处理）
3. 标注 read-only / mutating 行为
4. 给出最小调用示例

若业务逻辑依赖外部 API/数据库/文件：

- 明确环境变量与权限要求
- 在 README 中提供最小可运行 mock/替代方案

### 4.1) FastMCP Tool Schema Guardrails（`@mcp.tool()`）

`@mcp.tool()` 暴露的是给 AI 调用的接口契约，必须把“参数格式说明 + 可入参范围”写进可推导的 schema。

自动推导依据（Python FastMCP）：

- 函数名 -> tool 名称
- 函数 docstring（首段）-> tool description
- 参数名 + 类型注解 -> `inputSchema.properties`
- 默认值 -> required/optional
- 返回类型注解 -> structured output schema（如可推导）

落地守则（必须执行）：

1. 所有 tool 参数与返回值都写完整类型注解；禁止无注解参数。
2. 参数可选范围必须优先用 `Literal` / `Enum` / Pydantic `Field(...)` 表达；不要只靠运行时 if 校验。
3. 默认值只用于“可选参数”；必填参数不提供默认值。
4. docstring 第一行必须是一句“业务用途说明”（面向 AI），后续补充固定行为与限制。
5. 复杂输入/输出优先用 Pydantic 模型（字段 description + 约束），避免松散 `dict[str, Any]`。
6. 仍需保留运行时校验与统一错误码（如 `INVALID_PARAMS`、`AUTH_FAILED`、`UPSTREAM_ERROR`）。
7. 在本地验证阶段必须检查 `list_tools` 的 schema，确认 required/enum/description 与预期一致。


### 5) 本地验证

至少完成：

- 服务可启动（stdio 或 http）
- 每个 tool 至少 1 条成功用例
- 至少 1 条失败用例（如参数错误/认证失败）
- 可被 MCP Inspector 或客户端发现并调用

### 6) 交付 README（必须完整）

README 必须达到“Codex / Claude Code 可直接接入”的标准，至少包含：

1. 项目简介与能力边界
2. 前置依赖（运行时版本、安装命令）
3. 快速开始（安装、配置、启动）
4. Tool 清单（名称、输入、输出、示例）
5. 认证与安全说明
6. 客户端接入示例（至少包含 Codex、Claude Code）
7. 常见故障排查
8. 开发与测试命令

按 `references/readme-template.md` 组织内容；若用户已有模板，按用户模板优先。

### 7) 交付验收

交付前逐项核对：

- 名称、运行时、tools 与用户确认一致
- 缺失上下文问题已被显式处理
- README 可独立指导第三方完成接入
- 命令可复制执行，示例配置字段完整

## Runtime Selection Guidance

当用户未指定运行时时，先给出对比并建议：

- Python（`modelcontextprotocol/python-sdk`）：更快搭建原型，样板少
- Node.js/TypeScript（`modelcontextprotocol/typescript-sdk`）：更适合 npm 生态与 TS 类型体系

然后让用户二选一，不要替用户做不可逆决策。

## References

- MCP 全流程基线（官方汇总）：[https://modelcontextprotocol.info/llms-full.txt](https://modelcontextprotocol.info/llms-full.txt)
- Python SDK（固定）：[https://github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
- TypeScript SDK（固定）：[https://github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)
- Intake 清单：`references/intake-checklist.md`
- README 交付模板：`references/readme-template.md`
- 运行时实施规范与自检清单：`references/runtime-playbook.md`
