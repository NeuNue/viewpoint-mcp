# Viewpoint MCP 中文接入指南

[English](README.md) · [工具参数与示例](examples.md)

通过 AI Agent 查询 X（Twitter）作者过去对美股和加密资产的看法。你可以按作者、标的、观点方向和日期筛选，每条结果都附有发帖时间和原帖链接。

> NeunueXBT 当时为什么看好英伟达？请给出发帖时间和原帖链接。

根据公开样本，[NeunueXBT 在 2026 年 5 月 20 日 05:10:23 UTC 发布的帖子](https://x.com/neunuexbt/status/2056965739903607168)提到，AI 资本开支持续增长。作者认为，等财报带来的波动平息后，英伟达值得长期关注。

这是对当时观点的概述。不能据此推断作者目前的持仓，也不构成投资建议。

## 如何连接

本仓库提供远程 MCP 服务的接入说明和示例。无需下载仓库或在本地启动服务。

| 配置项 | 公开试用 |
| --- | --- |
| 名称 | `viewpoint` |
| 地址 | `https://viewpoint-api-test.up.railway.app/mcp` |
| 传输方式 | Streamable HTTP |
| 认证 | 选择“无”，省略整个 `Authorization` 请求头 |
| 只读工具 | `search_views` |

支持匿名远程 MCP 的图形客户端可以直接添加上表中的服务。命令行用户按所用客户端选择下面一条命令即可。浏览器地址栏无法执行 MCP 查询。

### Codex CLI

```sh
codex mcp add viewpoint --url https://viewpoint-api-test.up.railway.app/mcp
```

### Claude Code

```sh
claude mcp add --transport http viewpoint https://viewpoint-api-test.up.railway.app/mcp
```

新开一个会话，试着问上面的英伟达问题。也可以先让客户端列出 `viewpoint` 的工具，确认能看到 `search_views`。列出工具不消耗检索额度。

## 可以查到什么

**公开试用仅覆盖 NeunueXBT 的 6 条静态样本**，更新于 2026-12-29 UTC，涉及 ASML、BTC、SPY、SKHY、NVDA 和 HYPE。服务不会实时搜索 X，也不覆盖作者的完整历史。

| 试着问 | 当前样本中的预期结果 |
| --- | --- |
| NeunueXBT 怎么看 NVDA？请附原帖链接。 | 命中 1 帖 |
| 公开样本里有 NeunueXBT 看空 NVDA 的记录吗？ | 没有匹配，不能推断作者从未看空 |
| 样本中 NeunueXBT 的两条加密资产帖子分别说了什么？ | 按时间倒序返回 BTC、HYPE |

调用 `search_views` 时必填 `author`。例如，查询英伟达可以使用以下参数。

```json
{"author": "NeunueXBT", "ticker": "NVDA"}
```

回答时注明样本更新日 `sample_updated`、剩余非空查询次数 `remaining_queries`，并为每条摘要附上 `published_at` 和 `url`。摘要不能当作原文引用。日期筛选使用 UTC，包含 `from`，不含 `to`。

## 额度与常见问题

- 同一网络出口共享额度，滚动 24 小时最多 6 次非空查询、18 次检索尝试，每分钟最多 6 次尝试。空结果和无效检索只计尝试。一次提问可能触发多次检索。
- 每次最多返回 3 帖，不支持翻页。若 `has_more=true`，可以缩小日期范围或指定标的。
- 每个出口每分钟最多 60 次协议请求，全站滚动 24 小时最多 1,000 次匿名检索尝试。
- 遇到 HTTP 401 时，检查是否误传了认证头。遇到 HTTP 429 或 `preview_rate_limited` 时，停止自动重试，按 `Retry-After` 或 `retry_after_seconds` 提示的秒数等待。
- `isError=true` 或服务不可用表示查询失败。只有查询成功且 `total=0` 才表示样本内没有匹配。

如需反馈，请在 [Issues](https://github.com/NeuNue/viewpoint-mcp/issues) 中提供客户端名称、版本和脱敏后的错误信息。请勿公开凭据或私人对话。
