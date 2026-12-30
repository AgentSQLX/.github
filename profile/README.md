![AgentSQLX — Database tools for AI agents](https://raw.githubusercontent.com/AgentSQLX/.github/main/assets/header.png)

[**SQL MCP Server**](https://github.com/AgentSQLX/sqlx-mcp-server) lets AI agents inspect schemas and run SQL through the Model Context Protocol (MCP). Connect several databases to one server, choose which ones each client can reach, and grant write access separately.

**AgentSQLX** 为 AI 智能体提供开源数据库工具。通过 SQL MCP Server，智能体可以查看表结构、查询数据。你可以在管理界面中为每个客户端指定可访问的数据库，并单独授权写入。

**MySQL · PostgreSQL · SQLite · SQL Server · ClickHouse**

### Agent plugins · 智能体插件

- [DeepSeek Harness](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/dsh) — Connect a DSH profile with a scoped access token. 使用限定数据库范围的令牌连接 DSH。
- [Orca](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/orca) — Sign in with OAuth and choose which workspaces can use the server. 通过 OAuth 登录，按工作区启用数据库工具。

[Quick start · 快速开始](https://github.com/AgentSQLX/sqlx-mcp-server#quick-start)　▸　[Downloads · 下载](https://github.com/AgentSQLX/sqlx-mcp-server/releases/latest)　▸　[Access control · 访问控制](https://github.com/AgentSQLX/sqlx-mcp-server#authentication)　▸　[Issues · 问题反馈](https://github.com/AgentSQLX/sqlx-mcp-server/issues)
