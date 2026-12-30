# Viewpoint MCP

[简体中文](README.zh-CN.md) · [Query examples](examples.md)

Ask an AI agent what an author on X (Twitter) said about a US stock or cryptocurrency. Viewpoint searches by author, ticker, sentiment and date, then returns a summary with the time and a link to the original post.

> **Which authors can I search? What did Peter Schiff say about Bitcoin on December 29, 2026? Include the UTC timestamp and source.**

The agent can discover `peterschiff` through `list_authors`, then use `search_views` to find the [BTC post from 14:04:52 UTC](https://x.com/peterschiff/status/2137912742296084883).

**Coverage on December 30, 2026** · 23 authors · 235 posts · 309 published views. The public trial searches all published views. New publications appear automatically. Coverage is historical and may be incomplete.

## Connect your agent

This repository contains setup instructions and examples for the hosted Model Context Protocol (MCP) server. You can connect without cloning the repository or installing a local server.

| Setting | Public preview |
| --- | --- |
| Server name | `viewpoint` |
| URL | `https://viewpoint-mcp-production.up.railway.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | None. Omit the `Authorization` header. |
| Read-only tools | `list_authors`, `search_views` |

**Already connected to the old sample?** Replace the test URL with the URL above, then refresh your tools or start a new session.

Choose one setup method. For a graphical client that supports anonymous remote MCP, add a server using the settings above. The URL accepts MCP requests. Opening it in a browser will not run a search.

### Codex CLI

```sh
codex mcp add viewpoint --url https://viewpoint-mcp-production.up.railway.app/mcp
```

### Claude Code

```sh
claude mcp add --transport http viewpoint https://viewpoint-mcp-production.up.railway.app/mcp
```

Start a new session and ask the Bitcoin question above. To check the connection without spending a search, ask your client to list the tools on `viewpoint`. Look for both `list_authors` and `search_views`.

## What can I search?

| Tool | Try asking |
| --- | --- |
| `list_authors` | Which X accounts have published views in Viewpoint? |
| `search_views` | How did @stocksavvyshay view NVDA on December 28, 2026? |
| `search_views` | Find the two most recent published BTC posts by @peterschiff. |

Ask the agent to state the data scope, cite timestamps and source links, and report the remaining search quota. [See the exact tool arguments and how to interpret results](examples.md).

Viewpoint returns summaries of indexed posts. It does not search X live, establish current holdings or provide investment advice.

## Limits and troubleshooting

- Calling `list_authors` uses no search attempts or results. It counts toward the protocol limit of 60 requests per minute per network.
- Each shared network gets up to **6 nonempty searches and 18 attempts per rolling 24 hours**, with up to 6 attempts per minute. Empty and invalid searches count as attempts. One prompt can trigger several searches.
- Each search returns up to 3 posts. The preview has no pagination. Narrow your search by ticker or date.
- **401** — Remove the entire authorization header. A blank token can still cause an error.
- **429 or `preview_rate_limited`** — Stop automatic retries. Wait for the indicated `Retry-After` or `retry_after_seconds` interval. [Other limits and errors](examples.md#limits).

For connection problems, [open an issue](https://github.com/NeuNue/viewpoint-mcp/issues) with the client name, version and a redacted error. Keep credentials and private conversations out of public issues.
