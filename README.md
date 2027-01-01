# Viewpoint MCP

[Website](https://viewpoint.cx/) · [Tool examples](examples.md)

**Copy this message and send it to your AI agent.** No API key needed. · [简体中文](README.zh-CN.md)

```text
Connect me to Viewpoint MCP using Streamable HTTP. Omit the Authorization header.
https://mcp.viewpoint.cx/mcp

How do investors feel about NVIDIA (NVDA) lately?
Choose 3 authors on Viewpoint. For each, find their latest view on NVDA
from the past 30 days. Who’s bullish, bearish or neutral, and why?
Compare their reasoning. Include UTC timestamps and original X links.
Let me know if you found no matching posts for any of them.

If I need to set it up manually, walk me through it.
```

**Viewpoint is an investment opinion database built for AI agents.**

We aggregate public views from investors, analysts, and traders, transforming unstructured information into standardized investment data with asset identifiers, sentiment, underlying reasoning, timestamps, and original sources.

By extracting, classifying, and structuring investment opinions in advance, Viewpoint enables AI agents to:

- **Accelerate investment research** — Access structured data directly and spend less time searching, reading, and organizing information.
- **Reduce token consumption** — Retrieve relevant investment views while minimizing the context overhead of repeatedly processing raw content.
- **Improve reproducibility** — Conduct sentiment analysis and historical research using consistent classifications, explicit time windows, and traceable sources.
- **Deepen research** — Compare opinions across investors, assets, and time to uncover consensus, disagreements, and evolving investment theses.

## What does Viewpoint add to an answer?

“Two investors think NVIDIA looks cheap.” A summary like that leaves a question open. **Cheap by whose measure?**

Viewpoint gives your agent dated records with source links so it can compare the arguments side by side. Here’s an excerpt from a real search. From December 1–30, 2026 (UTC), Viewpoint found **3 NVDA posts** across the two accounts below. Taking only the latest post per author gives us **2 distinct views**.

| Author and original post (UTC) | Sentiment | Reasoning summarized from the post |
| --- | --- | --- |
| @stocksavvyshay · [Dec 28, 18:36](https://x.com/stocksavvyshay/status/2137618616912904578) | Bullish | The author put NVDA at about 7 times estimated 2028 earnings and argued the price understated its long-term growth potential. |
| @beth_kindig · [Dec 13, 18:44](https://x.com/beth_kindig/status/2132184926623764913) | Bullish | The author cited a trailing 12-month P/E of about 13.7, near its lowest level since 2013. |

**Example agent analysis** · Both authors were bullish, but the two multiples use different earnings periods. To evaluate the first argument, ask what it would take to reach the 2028 earnings estimate. For the second, ask whether NVIDIA’s business has changed enough to make historical comparisons less useful.

The figures reflect the authors’ views as summarized in Viewpoint. Follow the timestamps to check the original posts. Two authors cannot establish market-wide sentiment.

## Research with Viewpoint

Pick a question and send it to your connected agent. It can compare views from multiple authors in a single search.

| Pain point | Prompt for your agent |
| --- | --- |
| **Reading sentiment** · Frequent posters can dominate the conversation. | How do investors feel about NVDA? For the past 30 days, compare sentiment by post with sentiment using only each author’s latest view. Is one prolific account making either side look bigger? |
| **Testing consensus** · Investors can like the same stock for different reasons. | Which US stocks have several investors been bullish on lately? Pick one and compare their assumptions about revenue growth, margins and valuation. Which assumption would undermine several arguments if it proved wrong? |
| **Spotting reversals** · A new caveat can sound like a change of mind. | Has anyone gone from bullish to cautious on BTC lately? Compare earlier and later posts by the same person. Did new evidence change their view, or did a condition they identified fail to materialize? |
| **Finding counterarguments** · Conviction can make contrary evidence easy to miss. | I’m bullish on AI chip stocks. Find the strongest case against my view. Are the skeptics questioning demand, customers’ returns on investment or the price of the stocks? What evidence should I check first? |
| **Finding shared risks** · Different stocks can depend on the same bet. | If cloud providers slow their AI spending, which bullish stock theses would be vulnerable? List the key assumptions for each company. Separate risks the authors identified from the effects you infer. |
| **Reconstructing a thesis** · Hindsight obscures what someone believed at the time. | How has Michael Burry’s thinking about AI stocks evolved? Build a timeline of the companies he discussed, his views and the reasons he gave at the time. Which concerns persisted and which emerged later? |
| **Separating time horizons** · A near-term warning can sound like a long-term bearish call. | Among BTC bears, who expects a correction and who questions Bitcoin’s long-term value? Show the evidence for each time horizon. Mark it as unknown when the author didn’t specify one. |
| **Checking a narrative** · A few viral posts can make it sound like every institution is buying. | Are institutions turning bullish on crypto? Find statements for and against that claim. Which reflect personal views and which explicitly speak for an institution? Is there evidence of actual purchases? |

**Reading the results** · Comparisons cover only the published views retrieved. They cannot establish market-wide sentiment. A missing result does not imply neutrality, and a public opinion does not establish a position.

## Trace each conclusion to a source

When you’re ready to write up your research, send this follow-up.

```text
Make a table with the author, UTC timestamp, ticker, view, reasoning
and original link. Separate the author’s summarized views from your analysis.
State which authors and dates you checked. Distinguish insufficient evidence,
no matches and failed searches. Stop on rate limits without retrying.
```

<details>
<summary>Six read-only tools</summary>

- `list_authors`, `list_tickers` and `get_data_coverage` show the author directory, available symbols and coverage. They use no search quota.
- `search_views` filters views by author, ticker, sentiment or UTC date. Use `group_by: ["author"]` and `group_limit: 1` for each author’s latest view.
- `get_post_views` looks up views from one post by URL or post ID.
- `count_views` counts matching views, distinct posts and distinct authors, optionally grouped.

</details>

<details>
<summary>Connect manually</summary>

Add a remote MCP server named `viewpoint`. Choose **Streamable HTTP** and **No authentication**. Omit the `Authorization` header.

```text
https://mcp.viewpoint.cx/mcp
```

**Codex CLI**

```sh
codex mcp add viewpoint --url https://mcp.viewpoint.cx/mcp
```

**Claude Code**

```sh
claude mcp add --transport http viewpoint https://mcp.viewpoint.cx/mcp
```

Start a new session or refresh the tool list. You should see six tools. Call `list_authors` once to check the connection.

Already using `https://viewpoint-mcp-production.up.railway.app/mcp`? Keep your existing connection. Both addresses share the same quota. Configure only one.

</details>

<details>
<summary>Coverage and free limits</summary>

Use `get_data_coverage` for current coverage and remaining quota. Only published views are searchable. Viewpoint does not search X live or guarantee complete account histories.

Each network shares 10 nonempty queries, 30 returned views, 30 attempts and 10 statistical queries per rolling 24 hours, with up to 6 attempts per minute. Empty and invalid searches count only as attempts. Anonymous searches return 5 views by default and up to 10, without pagination.

If rate limited, stop automatic retries and wait for the indicated time. [Full limits and error handling](examples.md#limits)

</details>

[Tool examples](examples.md) · [Report an issue or suggest an author](https://github.com/NeuNue/viewpoint-mcp/issues)
