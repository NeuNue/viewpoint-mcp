# Viewpoint MCP 中文接入指南

[English](README.md) · [工具参数与示例](examples.md)

通过 AI Agent 查询 X（Twitter）作者过去对美股和加密资产的看法。你可以按作者、标的、观点方向和日期筛选，每条结果都附有发帖时间和原帖链接。

> 先列出可以查询的作者。Peter Schiff 在 2026 年 12 月 29 日怎么看比特币？请给出 UTC 发帖时间和原帖链接。

Agent 可以通过 `list_authors` 找到 `peterschiff`，再调用 `search_views` 查到[当天 14:04:52 UTC 发布的 BTC 帖子](https://x.com/peterschiff/status/2137912742296084883)。

**截至 2026 年 12 月 30 日**，公开试用覆盖 23 位作者、235 篇帖子、309 条已发布观点。新观点发布后即可查到。历史摘要不能代表作者当前持仓，也不构成投资建议。

## 如何连接

本仓库提供远程 MCP 服务的接入说明和示例。无需下载仓库或在本地启动服务。

| 配置项 | 公开试用 |
| --- | --- |
| 名称 | `viewpoint` |
| 地址 | `https://viewpoint-mcp-production.up.railway.app/mcp` |
| 传输方式 | Streamable HTTP |
| 认证 | 选择“无”，省略整个 `Authorization` 请求头 |
| 只读工具 | `list_authors`、`search_views` |

**已接入旧版样本的用户**，请将原测试地址替换成上表中的新地址，刷新工具列表或新开会话。

支持匿名远程 MCP 的图形客户端可以直接添加上表中的服务。命令行用户按所用客户端选择下面一条命令即可。浏览器地址栏无法执行 MCP 查询。

### Codex CLI

```sh
codex mcp add viewpoint --url https://viewpoint-mcp-production.up.railway.app/mcp
```

### Claude Code

```sh
claude mcp add --transport http viewpoint https://viewpoint-mcp-production.up.railway.app/mcp
```

新开会话，试问上面的比特币问题。先调用 `list_authors`，参数为 `{}`，可获取作者账号数组 `authors` 和作者数 `total`。此调用只计协议请求，不消耗检索尝试或非空额度。

## 可以查到什么

`search_views` 可以检索全部已发布观点。服务不会实时搜索 X，也不覆盖作者的完整历史。必须传入 `author`，支持按股票或加密资产代码、资产类型、方向及日期筛选。

例如，查询 @stocksavvyshay 在 2026 年 12 月 28 日对英伟达的看法。

```json
{"author":"stocksavvyshay","ticker":"NVDA","from":"2026-12-28","to":"2026-12-29","limit":1}
```

可以核对[当天 18:36:07 UTC 的原帖](https://x.com/stocksavvyshay/status/2137618616912904578)。日期按 UTC 计算，包含 `from`，不含 `to`。

回答时说明 `data_scope=published` 仅覆盖已发布观点，并注明剩余非空查询次数 `remaining_queries`。每条摘要都应附上 `published_at` 和 `url`，不能将摘要作为原文引用。检索结果中的 `total` 按匹配的帖子数计算。

## 额度与常见问题

- 同一网络出口共享额度，滚动 24 小时最多 6 次非空查询、18 次检索尝试，每分钟最多 6 次尝试。空结果和无效检索只计尝试。一次提问可能触发多次检索。
- 每次最多返回 3 帖，不支持翻页。若 `has_more=true`，可以缩小日期范围或指定标的。
- 每个出口每分钟最多 60 次协议请求，全站滚动 24 小时最多 1,000 次匿名检索尝试。
- 遇到 HTTP 401 时，检查是否误传了认证头。遇到 HTTP 429 或 `preview_rate_limited` 时，停止自动重试，按 `Retry-After` 或 `retry_after_seconds` 提示的秒数等待。
- `isError=true` 或服务不可用表示查询失败。只有查询成功且 `total=0` 才表示已发布数据内没有匹配。

如需反馈，请在 [Issues](https://github.com/NeuNue/viewpoint-mcp/issues) 中提供客户端名称、版本和脱敏后的错误信息。请勿公开凭据或私人对话。
