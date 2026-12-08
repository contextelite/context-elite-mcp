# Context Elite MCP server: earnings call intelligence

What 5,000+ listed companies said on their earnings calls, sorted by business function and ready for your AI assistant.

Context Elite reads the earnings calls of **5,485 listed companies in 61 countries** and turns what management said into short, sourced insights in 15 business-function categories: achievements, challenges, commitments, growth strategy, M&A, legal, marketing and sales, supply chain, AI strategy and more. The MCP server puts that evidence inside Claude, Cursor, VS Code or any MCP client. Every answer names the company, the call and its date.

- **Server URL:** `https://contextelite.com/mcp`
- **Transport:** Streamable HTTP (stateless, JSON responses)
- **Auth:** `Authorization: Bearer YOUR_KEY` (create a key at [contextelite.com/account](https://contextelite.com/account))
- **Docs and plans:** [contextelite.com/developers](https://contextelite.com/developers)
- **Registry name:** `com.contextelite/earnings-calls`

> This repository holds the documentation and registry metadata for the hosted server. There is nothing to install or run: connect your client to the URL above.

## What you can ask

- "Which European banks talk about AI agents?"
- "Is talk of tariffs rising or falling in industrial companies? Show it quarter by quarter."
- "What do analysts ask small US application-software companies most, and which research firms ask?"
- "Find European software companies under $300M whose latest call was after July, smallest first."
- "Compare what NVIDIA, AMD and Intel said about their AI strategy on their latest calls."
- "Who asked NVIDIA what on its last call, and which topics came up most?"

## Tools

**Across the market**

| Tool | What it does |
|---|---|
| `search` | Ask in plain words. One answer covers what companies said, what analysts asked and guidance, and shows how the question was read. Start here. |
| `search_insights` | Search what every company said on its calls, with matches and companies counted for you. |
| `topic_trend` | How a topic moves quarter by quarter: the share of calls that mention it, and how often analysts raise it. |
| `question_themes` | What analysts ask across a sector, sub-sector, country, size band or peer group, and which research firms ask most. |
| `search_questions` | Who asked about a topic: company, call, analyst, firm and topics, market-wide. |
| `search_companies` | Find or screen companies by sector, sub-sector, country, market value, employees, latest call and analyst questions. |

**One company at a time**

| Tool | What it does |
|---|---|
| `get_company` | A company profile and every analysed call, with how much each category holds. |
| `get_insights` | What a company said on its latest calls, by business function. |
| `get_call_questions` | Who asked what on a company's latest calls: analyst, research firm and topics, question by question. |
| `get_guidance` | Guidance as numbers: metric, period, low, high, midpoint and unit. |
| `compare_companies` | Two to eight companies side by side on one business function. |
| `list_categories` | The 15 business-function categories every call is analysed into. |

All tools are read-only.

## Setup

Replace `YOUR_KEY` with a key from [contextelite.com/account](https://contextelite.com/account).

**Claude Code**

```bash
claude mcp add --transport http context-elite https://contextelite.com/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "context-elite": {
      "url": "https://contextelite.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "context-elite": {
      "type": "http",
      "url": "https://contextelite.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**Claude Desktop** (`claude_desktop_config.json`, needs Node.js, then restart Claude)

```json
{
  "mcpServers": {
    "context-elite": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://contextelite.com/mcp", "--header", "Authorization:${CE_AUTH}"],
      "env": { "CE_AUTH": "Bearer YOUR_KEY" }
    }
  }
}
```

**Any client / curl**

```bash
curl -s https://contextelite.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search","arguments":{"query":"European banks talking about AI agents"}}}'
```

## Plans

| Plan | Price | MCP calls a month | API keys |
|---|---|---|---|
| MCP Pro | $45 / month | 5,000 | 5 |
| MCP Elite | $180 / month | 25,000 | 5 |
| MCP Enterprise | $1,000 / month | 200,000 | 25 |

Need more volume, a data feed for your own systems or your own terms? Write to contact@contextelite.com. Details: [contextelite.com/pricing](https://contextelite.com/pricing#mcp).

## The data

- **Coverage:** 5,485 companies, 16,233 earnings calls analysed, 594,659 insights by business function, 82,112 analyst questions.
- **Freshness:** new calls are read as they come in; every company page follows its latest call.
- **What you get back:** short insights, counts, guidance figures and who asked what, each tied to its company, call and date. Browse the same evidence on the web at [contextelite.com/companies](https://contextelite.com/companies).

## About

Context Elite is built in Zug, Switzerland, by Onur Efe Caglar and Engin Caglar.

- Website: [contextelite.com](https://contextelite.com)
- Contact: contact@contextelite.com
- Legal: [contextelite.com/legal](https://contextelite.com/legal)
