# Viewpoint MCP

**Copy this message and paste it into your AI agent.** No API key needed. · [简体中文](README.zh-CN.md)

```text
Connect to Viewpoint MCP via Streamable HTTP without an API key:
https://viewpoint-mcp-production.up.railway.app/mcp
Use search_views to find @peterschiff’s latest published view on BTC.
Summarize it in my language with the UTC time and original X link.
If I need to connect it myself, walk me through the steps.
```

Viewpoint finds historical views on US stocks and crypto from X posts. Each summary links to the original post.

**Try asking next**

- Which authors can I search?
- What did @stocksavvyshay say about NVIDIA?

<details>
<summary>Connect manually</summary>

Add a remote MCP server named `viewpoint`. Choose **Streamable HTTP** and **No authentication**. If you used the old sample, replace its URL.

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

Start a new session or refresh the tools. You should see `list_authors` and `search_views`.

</details>

<details>
<summary>Coverage and free limits</summary>

Viewpoint searches published summaries. Coverage can be incomplete. As of December 30, 2026, it included 23 authors, 235 posts and 309 views. New publications appear automatically.

Each network shares 6 nonempty searches and 18 attempts per rolling 24 hours, with up to 6 attempts per minute. Listing authors uses no search quota. Each search shows up to 3 posts. Narrow by ticker or date for more specific results.

If rate limited, stop automatic retries and wait for the indicated time. [Full limits and error handling](examples.md#limits)

</details>

[Tool examples](examples.md) · [Report an issue](https://github.com/NeuNue/viewpoint-mcp/issues)
