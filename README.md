# Claude 产品中的 MCP 支持指南

> MCP (Model Context Protocol) 是 Anthropic 推出的开放标准协议，用于 AI 与外部工具和数据源的集成。本文档梳理了 MCP 在 Claude 三大产品形态中的支持情况。

## 概览

| 特性 | Claude Chat (claude.ai / Desktop) | Claude Cowork | Claude Code (CLI) |
|------|:---:|:---:|:---:|
| MCP 支持 | ✅ | ✅ | ✅ |
| Remote MCP (连接器) | ✅ | ✅ | ✅ |
| Local MCP (stdio) | ✅ (Desktop) | ✅ | ✅ |
| 自定义 MCP | ✅ | ✅ | ✅ |
| 配置方式 | GUI / JSON 配置文件 | 继承 Desktop 配置 | CLI 命令 / JSON 配置 |

## 1. Claude Chat

### Web 端 (claude.ai)

在 claude.ai 网页端，通过 **Connectors（连接器）** 使用 Remote MCP 服务器：

- 进入 **Settings → Connectors → Manage connectors**
- 添加 Remote MCP 服务器 URL（如 `https://mcp.notion.com/mcp`）
- 内置连接器包括：Gmail、Google Drive、GitHub、Google Calendar 等

### Desktop 端

Claude Desktop 应用支持所有三种 MCP 类型：

**Remote MCP（连接器）：** 与 Web 端相同，在 Connectors 中管理。

**Extensions（扩展）：** Anthropic 打包的本地 MCP 服务器，在 **Settings → Extensions** 中一键安装。

**自定义 MCP（JSON 配置）：** 编辑配置文件添加自定义 MCP 服务器：

```
macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
Windows: %APPDATA%\Claude\claude_desktop_config.json
```

配置示例：

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"],
      "env": {
        "API_KEY": "your-key-here"
      }
    }
  }
}
```

## 2. Claude Cowork

Cowork 是 Claude Desktop 应用中的任务自动化模式，目前为 Research Preview 状态，需要付费订阅（Pro / Max / Team / Enterprise）。

### MCP 使用方式

**关键点：Cowork 与 Chat 共享同一套 MCP 配置。** 在 Claude Desktop 中添加的 MCP 服务器，Chat、Cowork 和 Code Tab 三个标签页都能使用。

- Remote MCP 连接器：在 Connectors 中添加后，Cowork 自动可用
- 本地 MCP 服务器：通过 `claude_desktop_config.json` 配置后，Cowork 自动可用
- Extensions：在 Settings → Extensions 安装后，Cowork 自动可用

### 权限控制

每个连接器的工具都可以单独设置权限：

- **Allow** — 自动执行，无需确认
- **Ask** — 每次运行前请求确认
- **Block** — 永不执行

路径：**Settings → Connectors** → 选择具体连接器进行配置。

### 注意事项

- Cowork 运行在本地 VM 沙箱中，与主系统隔离
- 仅限 Desktop 应用使用，不支持 Web 和移动端
- 不支持跨设备同步
- 消耗的 Usage 比普通 Chat 多

## 3. Claude Code (CLI)

Claude Code 是终端命令行工具，支持通过 MCP 连接数百种外部工具和数据源。

### 添加 MCP 服务器

**HTTP（Remote，推荐）：**

```bash
claude mcp add --transport http <name> <url>

# 示例：连接 Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 带认证
claude mcp add --transport http my-api https://api.example.com/mcp \
  --header "Authorization: Bearer YOUR_TOKEN"
```

**SSE：**

```bash
claude mcp add --transport sse asana https://mcp.asana.com/sse
```

**Stdio（本地）：**

```bash
claude mcp add <name> -e API_KEY=your-key -- npx -y <package-name>

# 示例：GitHub MCP
claude mcp add github -e GITHUB_PERSONAL_ACCESS_TOKEN=YOUR_PAT \
  -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN \
  ghcr.io/github/github-mcp-server
```

**JSON 方式（v2.1.1+）：**

```bash
claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer YOUR_PAT"}}'
```

### Scope（作用域）

| Scope | 说明 |
|-------|------|
| `local`（默认） | 仅当前用户在当前项目可见 |
| `project` | 通过 `.mcp.json` 文件与项目其他成员共享 |
| `user` | 当前用户在所有项目中可见 |

```bash
claude mcp add --scope user --transport http notion https://mcp.notion.com/mcp
```

### 管理命令

```bash
claude mcp list              # 列出所有 MCP 服务器
claude mcp remove <name>     # 删除 MCP 服务器
claude mcp get <name>        # 查看 MCP 服务器详情
/mcp                         # 在 Claude Code 交互模式中查看状态
```

### 高级用法：Claude Code 作为 MCP 服务器

```bash
claude mcp serve
```

这会将 Claude Code 的工具（Bash、Read、Write、Edit 等）暴露给其他 MCP 客户端，实现 Agent 编排。

## 配置共享关系

```
┌─────────────────────────────────────────┐
│           Claude Desktop App            │
│                                         │
│  ┌─────────┐  ┌────────┐  ┌─────────┐  │
│  │  Chat   │  │Cowork  │  │Code Tab │  │
│  │   Tab   │  │  Tab   │  │         │  │
│  └────┬────┘  └───┬────┘  └────┬────┘  │
│       │           │            │        │
│       └───────────┼────────────┘        │
│                   │                     │
│    ┌──────────────┴──────────────┐      │
│    │  共享配置源                   │      │
│    │  • Remote Connectors        │      │
│    │  • Extensions               │      │
│    │  • claude_desktop_config    │      │
│    └─────────────────────────────┘      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         Claude Code CLI（独立）          │
│                                         │
│    配置源：                              │
│    • claude mcp add 命令                │
│    • ~/.claude.json                     │
│    • 项目级 .mcp.json                   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         claude.ai（Web 端）             │
│                                         │
│    仅支持 Remote Connectors             │
│    在 Connectors 中管理                  │
└─────────────────────────────────────────┘
```

## 常用 MCP 服务器推荐

| 服务 | 用途 | 类型 |
|------|------|------|
| GitHub | 仓库管理、PR、Issues | Remote / Stdio |
| Google Drive | 文档搜索和读取 | Remote |
| Gmail | 邮件管理 | Remote |
| Slack | 消息和频道 | Remote |
| Notion | 知识库管理 | Remote |
| Context7 | 实时编程文档 | Remote |
| Sequential Thinking | 复杂任务分解 | Stdio |
| Desktop Commander | 本地系统操作 | Stdio |
| Rube (Composio) | 通用 MCP 聚合器 | Remote |

## 参考链接

- [MCP 官方文档](https://modelcontextprotocol.io)
- [Claude Code MCP 文档](https://code.claude.com/docs/en/mcp)
- [Cowork 入门指南](https://support.claude.com/en/articles/13345190-getting-started-with-cowork)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)

---

*最后更新：2026-02-25*
