# CC-Switch MCP 服务器和 Skills 安装状态检测报告

**检测时间**: 2026-02-03
**检测环境**: Windows
**项目路径**: E:\\cc-switch

---

## MCP 服务器配置状态

| 服务器 | 状态 | 启动方式 | 环境变量要求 |
|--------|------|----------|--------------|
| sequential-thinking | 已配置 | npx -y @modelcontextprotocol/server-sequential-thinking | 无 |
| github | 已配置 | npx -y @modelcontextprotocol/server-github | GITHUB_TOKEN |
| filesystem | 已配置 | npx -y @modelcontextprotocol/server-filesystem | 路径: E:\\cc-switch |
| playwright | 已配置 | npx -y @playwright/mcp@latest | 无 |
| context7 | 已配置 | npx -y @context7/mcp | 无 |
| brave-search | 已配置 | npx -y @anthropic/mcp-server-brave-search | BRAVE_API_KEY |

**配置文件位置**: `E:\cc-switch\cc-switch-mcp-config.json`

---

## Skills 安装状态

| Skill | 状态 | 文件路径 | 描述 |
|-------|------|----------|------|
| code-review | 已安装 | `~/.claude/skills/code-review/SKILL.md` | 代码审查清单 |
| testing | 已安装 | `~/.claude/skills/testing/SKILL.md` | 测试规范和最佳实践 |
| commit | 已安装 | `~/.claude/skills/commit/SKILL.md` | 创建规范的 Git 提交信息 |

### Skill 文件内容摘要

#### code-review
- 功能性检查（需求实现、边界条件、错误处理）
- 代码质量（命名、函数职责、重复代码、复杂度）
- 安全性（SQL 注入、XSS、敏感信息）
- 性能（性能问题、资源释放）
- 测试（覆盖率、测试用例）

#### testing
- 测试命名规范：`should <expected behavior> when <condition>`
- 测试结构 AAA：Arrange -> Act -> Assert
- 覆盖率要求：核心业务 >90%，工具函数 >80%
- Mock 原则：只 mock 外部依赖

#### commit
- Git 提交格式：`<type>(<scope>): <subject>`
- Type 类型：feat, fix, docs, style, refactor, test, chore
- Subject 不超过 50 字符

---

## Commands 安装状态

| Command | 状态 | 文件路径 | 描述 |
|---------|------|----------|------|
| pr | 已安装 | `~/.claude/commands/pr.md` | 创建 Pull Request |
| refactor | 已安装 | `~/.claude/commands/refactor.md` | 代码重构助手 |
| translate-en | 已安装 | `~/.claude/commands/translate-en.md` | 翻译成英文后思考 |

---

## GitHub 连接状态

| 项目 | 状态 |
|------|------|
| 账户 | fcranzhou |
| 登录状态 | 已登录 |
| Token 权限 | gist, read:org, repo, workflow |
| 协议 | HTTPS |

---

## 已知问题与注意事项

### 1. `/mcp` 命令无法使用
**现象**: 运行 `/mcp` 时出现错误 `Failed to reconnect to MCP_DOCKER.`

**说明**: MCP 服务器的自动连接功能存在问题。

**解决方案**:
- 检查 `cc-switch-mcp-config.json` 配置是否正确
- 确保环境变量（`GITHUB_TOKEN`, `BRAVE_API_KEY`）已正确设置
- 某些 MCP 命令可能需要手动启动对应的服务器

### 2. `/fix` 命令显示 "Unknown skill: fix"
**现象**: 运行 `/fix` 时出现 `Unknown skill: fix`

**说明**: `fix` 技能文件不存在。

**解决方案**:
- 创建 `~/.claude/skills/fix/SKILL.md` 文件

---

## 总结

| 类别 | 已配置 | 未配置/有问题 |
|------|--------|---------------|
| MCP 服务器 | 6 个 | 0 个 |
| Skills | 3 个 | fix skill 缺失 |
| Commands | 3 个 | 0 个 |
| GitHub 连接 | 正常 | - |

**整体状态**: 配置基本完成，只有 `/fix` skill 需要创建。
