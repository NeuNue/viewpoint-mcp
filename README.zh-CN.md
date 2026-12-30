# Viewpoint MCP

**点右上角的复制按钮，把下面这段话发给你的 AI 助手。** 无需密钥。 · [English](README.md)

```text
请帮我连接 Viewpoint MCP（Streamable HTTP，无需密钥）：
https://viewpoint-mcp-production.up.railway.app/mcp
用 search_views 查一下 @peterschiff 最近一条已收录的比特币（BTC）观点。
用中文概括他的看法，附上 UTC 发帖时间和 X 原帖链接。
如果需要我手动连接，请一步步带我操作。
```

Viewpoint 帮你查 X 上的作者过去怎么看美股和加密资产。每条摘要都附有原帖链接。

**接下来可以问**

- 还能查哪些作者？
- @stocksavvyshay 怎么看英伟达？

<details>
<summary>手动连接</summary>

添加名为 `viewpoint` 的远程 MCP 服务，传输方式选 **Streamable HTTP**，认证选 **无**。如果用过旧版样本，请替换原来的地址。

```text
https://viewpoint-mcp-production.up.railway.app/mcp
```

**Codex CLI**

```sh
codex mcp add viewpoint --url https://viewpoint-mcp-production.up.railway.app/mcp
```

**Claude Code**

```sh
claude mcp add --transport http viewpoint https://viewpoint-mcp-production.up.railway.app/mcp
```

刷新工具列表或新开会话，确认能看到 `list_authors` 和 `search_views`。

</details>

<details>
<summary>数据范围与免费额度</summary>

Viewpoint 仅检索已发布的观点摘要，无法覆盖作者的完整历史。截至 2026 年 12 月 30 日，已收录 23 位作者、235 篇帖子、309 条观点。新观点发布后即可查到。

同一网络出口共享额度，滚动 24 小时最多 6 次非空查询、18 次尝试，每分钟最多 6 次尝试。列出作者不扣检索额度。每次最多返回 3 帖，可以按标的或日期缩小范围。

遇到限流时停止自动重试，按提示等待。[完整限流和错误说明](examples.md#limits)

</details>

[工具示例](examples.md) · [反馈问题](https://github.com/NeuNue/viewpoint-mcp/issues)
