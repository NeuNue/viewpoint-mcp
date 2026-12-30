# Viewpoint MCP

[简体中文](README.zh-CN.md) · [Query examples](examples.md)

Ask an AI agent what an author on X (Twitter) said about a US stock or cryptocurrency. Viewpoint searches by author, ticker, sentiment and date, then returns a summary with the time and a link to the original post.

> **What did NeunueXBT say about NVIDIA? Include the date and the original X link.**

In the public sample, [NeunueXBT’s May 20, 2026 post at 05:10:23 UTC](https://x.com/neunuexbt/status/2056965739903607168) was bullish on NVDA. The author pointed to continued growth in AI capital spending and saw long-term value once earnings volatility settled.

That answer paraphrases a historical post. It says nothing about current holdings or what to buy.

## Connect your agent

This repository contains setup instructions and examples for the hosted Model Context Protocol (MCP) server. You can connect without cloning the repository or installing a local server.

| Setting | Public preview |
| --- | --- |
| Server name | `viewpoint` |
| URL | `https://viewpoint-api-test.up.railway.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | None. Omit the `Authorization` header. |
| Read-only tool | `search_views` |

Choose one setup method. For a graphical client that supports anonymous remote MCP, add a server using the settings above. The URL accepts MCP requests. Opening it in a browser will not run a search.

### Codex CLI

```sh
codex mcp add viewpoint --url https://viewpoint-api-test.up.railway.app/mcp
```

### Claude Code

```sh
claude mcp add --transport http viewpoint https://viewpoint-api-test.up.railway.app/mcp
```

Start a new session and ask the NVIDIA question above. To check the connection without spending a search, ask your client to list the tools on `viewpoint`. Look for `search_views`.

## What can I search?

The **public preview** is a fixed sample of six posts by **NeunueXBT**, updated **2026-12-29 UTC**. It covers ASML, BTC, SPY, SKHY, NVDA and HYPE. Searches only cover this sample. There is no live X search.

| Try asking | What to expect in this sample |
| --- | --- |
| What reasons did NeunueXBT give for the NVDA view? | One post with a source link |
| Did NeunueXBT express a bearish view on NVDA? | No matching post in the sample |
| Which two crypto posts by NeunueXBT are in the sample? | BTC and HYPE, newest first |

Ask for the sample date, post timestamps, source links and remaining quota. [See the exact tool arguments and how to interpret results](examples.md).

## Limits and troubleshooting

- Each shared network gets up to **6 nonempty searches and 18 attempts per rolling 24 hours**, with up to 6 attempts per minute. Empty and invalid searches count as attempts. One prompt can trigger several searches.
- Each search returns up to 3 posts. The preview has no pagination. Narrow your search by ticker or date.
- **401** — Remove the entire authorization header. A blank token can still cause an error.
- **429 or `preview_rate_limited`** — Stop automatic retries. Wait for the indicated `Retry-After` or `retry_after_seconds` interval. [Other limits and errors](examples.md#limits).

For connection problems, [open an issue](https://github.com/NeuNue/viewpoint-mcp/issues) with the client name, version and a redacted error. Keep credentials and private conversations out of public issues.
