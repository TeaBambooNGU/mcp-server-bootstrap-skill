# 运行时实施规范与自检清单（Python vs Node.js MCP Server）

## Canonical Baseline（固定参考基线）

MCP 创建全流程统一参考：[https://modelcontextprotocol.info/llms-full.txt](https://modelcontextprotocol.info/llms-full.txt)。

- 需求澄清、协议设计、工具暴露、客户端接入、调试与验收均应对齐该文档
- 若与其他示例冲突，以该文档为准并在交付中注明差异

## Python 路线（推荐原型期）

优点：

- 上手快、样板少
- 装饰器风格定义工具清晰
- 适合快速验证工具设计

建议最小交付：

1. 使用固定 SDK：`modelcontextprotocol/python-sdk`（官方 Python MCP SDK，FastMCP 风格）
2. 实现 tools + schema
3. 补齐运行命令、环境变量、客户端配置
4. 添加最少 smoke test

### Python FastMCP Tool Schema Guardrails（`@mcp.tool()`）

`@mcp.tool()` 面向 AI 暴露接口契约，参数格式说明与可入参范围必须可被 schema 推导。

自动推导依据：

- 函数名 -> tool 名称
- 函数 docstring（首段）-> description
- 参数名 + 类型注解 -> `inputSchema.properties`
- 默认值 -> required/optional
- 返回类型注解 -> structured output schema（可推导时）

实施守则：

1. 所有参数和返回值都写完整类型注解。
2. 可选范围优先用 `Literal` / `Enum` / Pydantic `Field(...)` 表达，不只依赖运行时 if 校验。
3. 必填参数不设默认值；默认值只用于可选参数。
4. docstring 第一行必须写业务用途（面向 AI），并补充固定行为与限制。
5. 复杂输入输出优先用 Pydantic，避免松散 `dict[str, Any]`。
6. 保留统一错误码语义（如 `INVALID_PARAMS`、`AUTH_FAILED`、`UPSTREAM_ERROR`）。
7. 验收时必须通过 `list_tools` 检查 schema 的 required/enum/description 是否符合设计。


## Node.js/TypeScript 路线（推荐工程化）

优点：

- 类型系统友好
- npm 生态丰富
- 对前端/全栈团队集成自然

建议最小交付：

1. 使用固定 SDK：`modelcontextprotocol/typescript-sdk`（官方 TypeScript MCP SDK）
2. 实现 tools + zod schema
3. 明确 build/start/typecheck 命令
4. 添加最少 smoke test

## 统一交付要求（两路线都必须满足）

- Tool 清单与输入输出示例完整
- 错误语义明确（参数/鉴权/上游）
- README 可直接指导 Codex 与 Claude Code 接入
- 缺失上下文必须先问清楚再实现
- 若偏离固定 SDK，必须先说明取舍与风险

## 固定 SDK 仓库链接

- Python: [https://github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
- TypeScript: [https://github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)
