---
order: 11
---

# MCP 服务

LynkAuth 内置一个 **MCP（Model Context Protocol）** 服务，让智能体在获得授权后管理平台。传输方式为 **Streamable HTTP**（无状态），只有持有有效的 Bearer 令牌才能访问。

## 启用与认证

1. 后台 → **MCP** → 打开“启用 MCP 端点”；
2. 点“生成令牌”，保存后复制该令牌；
3. 选择访问档位，按需打开“为工具名称加前缀”；
4. 访问地址为 `https://<issuer>/mcp`。

请求头须包含：

```http
Authorization: Bearer <令牌>
Content-Type: application/json
```

关闭开关或令牌不匹配时，端点返回 `401` 并带上 `WWW-Authenticate: Bearer`。`GET /mcp` 返回 `405`，`DELETE /mcp` 返回 `204`。

响应格式按 `Accept` 协商：默认返回 `application/json`；如果客户端只接受 `text/event-stream`，则返回一条 `event: message` 的 SSE 事件，内容与 JSON 响应一致。

## 访问档位

| 档位 | 能力 | 说明 |
| --- | --- | --- |
| `readonly` 只读 | 6 个只读工具：`system_status`、`list_audit_logs`、`get_settings`、`list_upstreams`、`list_clients`、`list_users` | `tools/list` 直接隐藏写工具；强行调用写入类工具返回 `mcp_read_only` |
| `limited` 受限（默认） | 可改动大部分配置与上下游渠道 | 不能改 `database`、`server`、`mcp` 三个分区，防止误切库、误改 issuer 或自我提权 |
| `full` 完全 | 所有工具与所有可编辑分区 | 允许切换数据库（会先做连通性探测、重建表结构并返回 `relogin_required`） |

档位在 `config.json` 的 `mcp.access` 中，后台 MCP 页可直接切换；令牌本身不变。

**工具前缀**：打开 `mcp.tool_prefix` 后，`tools/list` 返回的名字全部带上 `lynkauth_`（例如 `lynkauth_system_status`），`tools/call` 也必须使用带前缀的名字；关闭时只接受原名。

## 快速验证

```bash
curl -s https://example.com/mcp \
  -H "Authorization: Bearer $LYNKAUTH_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

返回 `serverInfo.name=lynkauth`、`protocolVersion` 与 `capabilities.tools`。随后即可调用 `tools/list` 与 `tools/call`。

## 工具清单

| 工具 | 作用 | 关键参数 |
| --- | --- | --- |
| `system_status` | 版本、运行时长、数据库与 Redis 状态、用户/客户端/会话计数、邮件与上游概况 | 无 |
| `list_audit_logs` | 读取审计日志（倒序） | `limit`、`action` 前缀、`actor`、`target`、`since` |
| `get_settings` | 读取配置分区；不传 `section` 返回全部可读分区，密钥自动打码 | `section` |
| `update_settings` | 修改配置分区（校验规则与后台一致） | `section`、`values` |
| `list_upstreams` | 列出上游渠道，`client_secret` 打码 | 无 |
| `create_upstream` | 新建上游渠道 | `key`、`name`、`client_id`、三个端点、`scopes` 等 |
| `update_upstream` | 按 `id` 局部更新渠道 | `id`、`values` |
| `set_upstream_enabled` | 启用/停用渠道；启用前校验配置完整性 | `id`、`enabled` |
| `delete_upstream` | 删除渠道并清理上传的图标 | `id` |
| `list_clients` | 列出下游 OAuth 客户端 | 无 |
| `create_client` | 创建下游客户端，密钥只返回一次 | `name`、`redirect_uris`、`scopes` 等 |
| `update_client` | 按数字 `id` 更新客户端 | `id`、`values` |
| `delete_client` | 删除客户端并撤销其令牌 | `id` |
| `list_users` | 只读用户列表 | `query`、`page`、`per_page` |

约定：

- `tools/call` 的返回统一是 `content[0].text` 内的 JSON 文本；工具级失败带 `isError: true`。
- `update_settings` 的分区限制随档位变化：受限档禁止 `database`/`server`/`mcp`，完整档允许切换数据库。
- 每次 `initialize` 与 `tools/call` 都会写入审计日志（`mcp.initialize`、`mcp.tool_call`）。
- 协议版本固定返回 `2025-06-18`；无会话 ID，重试安全。

## 安全建议

- 令牌等价于管理员权限，请只交给可信的智能体，并定期在后台轮换。
- 不要把 `/mcp` 暴露在无 TLS 的公网地址上；如可能，用反向代理限制来源 IP。
- 一旦怀疑泄露，先在后台关闭 MCP 或重新生成令牌，再检查审计日志中的 `mcp.tool_call`。
