# MCP Server Intake Checklist

在开始编码前，逐项确认：

## A. 基本信息

- Server 名称：
- 运行时：`python` / `nodejs`
- 传输方式：`stdio` / `http` / 两者
- 目标客户端：`Codex` / `Claude Code` / 其他

## B. Tools 规格

对每个 tool 填写：

- `name`:
- `purpose`:
- `input schema`:
- `output format`:
- `readOnly`:
- `error cases`:
- `example call`:

## C. 非功能约束

- 认证：无 / API key / OAuth
- 限流：
- 超时与重试：
- 日志与审计：
- 敏感信息处理：

## D. 工程约束

- 包管理器：
- 最低运行时版本：
- 测试要求：
- 目录规范：
- 发布方式（本地/容器/云）：

## E. 交付要求

- README 是否要求中英双语：
- 是否需要示例配置：
- 是否需要 MCP Inspector 验证步骤：
- 验收口径（“完成”的定义）：

## 缺失处理规则

若任何关键字段缺失：

1. 明确指出缺什么
2. 给 1~2 个推荐默认值
3. 等用户确认后再继续实现
