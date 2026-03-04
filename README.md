# mcp-server-bootstrap

一个面向 Codex/Claude Code 的 **MCP Server 启动与交付技能（Skill）**，用于把“想做一个 MCP Server”快速落地为可交付实现。

## 包含内容

- `SKILL.md`：核心工作流与执行规范
- `references/intake-checklist.md`：需求澄清清单
- `references/readme-template.md`：README 交付模板
- `references/runtime-playbook.md`：运行时实施规范与自检清单
- `agents/openai.yaml`：代理侧配置示例

## 适用场景

- 新建或重构 MCP Server（Python / Node.js）
- 设计 tool 清单、输入输出 schema、错误语义与安全策略
- 输出可直接接入 Codex / Claude Code 的完整 README 与配置片段

## 快速使用

1. 将本仓库放入你的 skills 目录，例如：

```bash
mkdir -p "$HOME/.codex/skills"
cp -R mcp-server-bootstrap "$HOME/.codex/skills/"
```

2. 在会话中引用该 skill：

```text
[$mcp-server-bootstrap](~/.codex/skills/mcp-server-bootstrap/SKILL.md)
```

3. 按 `SKILL.md` 的 Intake → 设计确认 → 实现 → 验证 → 交付流程执行。

## 参考基线

本 skill 默认对齐 MCP 官方流程汇总：
- [modelcontextprotocol.info/llms-full.txt](https://modelcontextprotocol.info/llms-full.txt)

并固定推荐官方 SDK：
- Python: [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk)
- TypeScript: [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)

## 许可证

MIT License
