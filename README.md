<p align="center">
  <img src="logo.svg" alt="Euler" width="80" height="80" />
</p>

# Euler MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-eulercapital-euler-mcp-eeb3fba4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-eulercapital-euler-mcp-eeb3fba4)

Financials, KPIs, peer benchmarks, growth outlook, and valuation for public SaaS companies — inside Claude, ChatGPT, Cursor, or any AI assistant that supports the [Model Context Protocol (MCP)](https://modelcontextprotocol.io).

The assistant writes the answer; Euler gives it the numbers from company filings, so it doesn't have to guess them.

- **Endpoint:** `https://api.euler.capital/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth (free — signing in creates your Euler account)
- **Website & Docs:** https://euler.capital/mcp
- **Official MCP Registry:** `capital.euler/euler`

---

## Connect

### Claude Code

```bash
claude mcp add --transport http euler https://api.euler.capital/mcp
```

Then run `/mcp`, pick `euler`, and sign in.

### Cursor, VS Code, and other `mcp.json` clients

Add Euler to your MCP configuration (`mcp.json`):

```json
{
  "mcpServers": {
    "euler": {
      "type": "http",
      "url": "https://api.euler.capital/mcp"
    }
  }
}
```

### Claude (claude.ai & Desktop)

1. Open **Customize** in the sidebar and choose **Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Name it `Euler`, paste `https://api.euler.capital/mcp`, and click **Add**, then **Connect**.
4. Euler opens in a new window: sign in and click **Allow**.
5. In a chat, click **+** below the message box, open **Connectors**, and turn Euler on.

### ChatGPT

1. Open **Settings** → **Apps & Connectors**.
2. Under **Advanced settings**, turn on **Developer mode**.
3. Back in **Apps & Connectors**, click **Create**, name it `Euler`, paste `https://api.euler.capital/mcp`, set authentication to **OAuth**, and click **Create**.
4. Sign in to Euler and click **Allow**.

---

## Tools

| Tool | What it returns |
| --- | --- |
| `get_companies` | Screen, rank, and compare public SaaS companies across growth, margins, Rule of 40, multiples, stock performance, growth persistence, net new revenue, growth momentum, and what each sells. Filters, sorts, and limits on the server. |
| `get_historical_financials` | Quarterly financials for one or more companies: income statement, cash flow, balance sheet, and company-reported KPIs (ARR, RPO, NRR, customers) with each company's own definitions. |
| `get_prices` | Share prices and valuation multiples over time, by day or by month, for one or more companies. |
| `get_price_change_factors` | Decomposes what moved a stock's price over each period (from a day to five years): EV/Rev multiple, revenue, net debt, and share count. |
| `get_valuation_benchmark` | Average, quartiles, and median of EV/Rev, EV/GP, and P/FCF across all covered companies, today or over time. |
| `get_company_peers` | A company's closest peers with their valuation — matched on what they sell and growth (with optional margins and size). |
| `get_competitors` | Competitors companies are named alongside, including ones Euler doesn't cover. |
| `get_acquisitions` | Companies acquired or agreed to be acquired over the last five years, with dates, disclosed price, and source. |
| `get_fair_value` | Implied valuation multiple from growth and FCF margin (or other figures) across all covered companies, plus premium or discount to it. |
| `get_growth_outlook` | Where revenue growth is heading over coming quarters and the fiscal year: implied growth from guidance alongside constant net new dollars and the net new revenue trend. |
| `get_score_card` | How companies score against all covered companies, a sector, or a custom peer group across general, margin, and cost metrics, with rank, quartiles, and grade. |
| `get_guidance` | Everything companies guided with their latest quarter, as given. |
| `get_earnings_report` | Qualitative takeaways from the latest results: press release summary, highlights, lowlights, and presentation business updates. |
| `list_fields` | Every field the tools return, with its unit and definition. |

---

## Example questions

- *Which companies does Euler cover in Cloud Infrastructure?*
- *How has Datadog's net revenue retention developed over the last two years?*
- *Compare Snowflake's and MongoDB's growth, FCF margin, and EV/Rev.*
- *Is Cloudflare expensive for its growth?*
- *Is ServiceNow cheap or expensive against its own last three years?*
- *How much of Palo Alto Networks' rise this year came from revenue, and how much from its multiple?*
- *How much of Salesforce's growth is bought? List its acquisitions.*
- *How much stock-based compensation does CrowdStrike pay as a share of revenue?*

---

## Links

- [Euler](https://euler.capital)
- [MCP Setup Guide](https://euler.capital/mcp)
- [Methodology](https://euler.capital/methodology)
- [Privacy Policy](https://euler.capital/privacy)
- [Terms of Service](https://euler.capital/terms)
