# Connect Superdesk to your AI agent

The [Superdesk MCP server](https://superdesk.one/mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) gives an AI agent the live radars of [Superdesk](https://superdesk.one?utm_source=github&utm_medium=readme&utm_campaign=superdesk), read-only: it can look at the market, it cannot trade.

| | |
|---|---|
| Server address | `https://superdesk.one/mcp` |
| Type | Remote, Streamable HTTP |
| Access | An API key from your account, or pay per call in USDC on Solana with x402 |

**In this file:** [Get a key](#1-get-a-key) · [Claude Code](#claude-code) · [Claude on the web and desktop](#claude-on-the-web-and-desktop) · [Cursor](#cursor) · [Codex](#codex) · [VS Code](#vs-code) · [Windsurf](#windsurf) · [No account](#without-an-account-x402) · [Live stream](#live-stream-websocket) · [Tools](#tools) · [If it does not work](#if-it-does-not-work)

## 1. Get a key

Sign in at [superdesk.one](https://superdesk.one?utm_source=github&utm_medium=readme&utm_campaign=superdesk), open **Account → MCP** and create an API key. The key comes with the [MCP + PRO plan](https://superdesk.one/pricing/?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

Put it in place of `YOUR_API_KEY` below. The key is a password: do not commit it to a repository and do not paste it in a chat.

## 2. Add the server

### Claude Code

```bash
claude mcp add --transport http superdesk https://superdesk.one/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Claude on the web and desktop

1. Open **Customize → Connectors**, press **Add** and choose **Add custom connector**.
2. Paste the server address: `https://superdesk.one/mcp`
3. Add a request header named `Authorization` with the value `Bearer YOUR_API_KEY`.

### Cursor

File `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "superdesk": {
      "url": "https://superdesk.one/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Codex

Save the key in the environment variable `SUPERDESK_MCP_KEY`, then add to `~/.codex/config.toml`:

```toml
[mcp_servers.superdesk]
url = "https://superdesk.one/mcp"
bearer_token_env_var = "SUPERDESK_MCP_KEY"
```

### VS Code

File `.vscode/mcp.json`. VS Code asks for the key once and keeps it out of the file:

```json
{
  "inputs": [
    { "type": "promptString", "id": "superdesk-key", "description": "Superdesk API key", "password": true }
  ],
  "servers": {
    "superdesk": {
      "type": "http",
      "url": "https://superdesk.one/mcp",
      "headers": { "Authorization": "Bearer ${input:superdesk-key}" }
    }
  }
}
```

### Windsurf

File `mcp_config.json`. Open it from the MCP settings of Cascade:

```json
{
  "mcpServers": {
    "superdesk": {
      "serverUrl": "https://superdesk.one/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### ChatGPT

The chat itself cannot send an API key to a custom server, so it does not connect yet. With an OpenAI account, use [Codex](#codex).

## 3. Ask a question

- Which coins have unusual funding right now?
- What is on the Spikes radar, and what does Open Interest say about those coins?
- Check SOL and HYPE and compare them.

## Tools

| Tool | What it returns |
|---|---|
| `get_market_overview` | The market in one answer: regime, Daily Read, funding, ETF flows |
| `get_radar` | One radar, with filters by coin, market, side and venue |
| `get_radar_batch` | Several radars in one call, up to 8 |
| `check_coin` | One coin or a list: the radars it is on, SD Score, trend, funding and open interest |
| `estimate_price` | The price of a call before you pay with x402, free |

The answers cover the last 24 hours at most. The limits of a key are on the [MCP page](https://superdesk.one/mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

## Without an account (x402)

An agent with a Solana wallet can pay per call in USDC. Ask for the price first, it is a free dry run:

```bash
curl -sS -X POST "https://superdesk.one/mcp?quote=true" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_radar","arguments":{"slug":"screener"}}}'
```

To check the quote in a script, save the response above as `quote.json` and run this with Python 3. It reads the price without connecting a wallet or making a paid call.

```python
import json
from decimal import Decimal

with open("quote.json", encoding="utf-8") as response:
    quote = json.load(response)["result"]["structuredContent"]

if (quote["dry_run"] is not True
        or quote["network"] != "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp"
        or quote["asset"] != "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"):
    raise ValueError("Expected a Solana mainnet USDC dry run")

units = quote["amount_micro_usdc"]
if type(units) is not int or units < 0:
    raise ValueError("Expected a nonnegative integer in micro-USDC")
print(Decimal(units) / 1_000_000, "USDC")
```

For example, 50,000 micro-USDC is 0.05 USDC. Compare the current quote with the paying wallet's balance on Solana. If it needs funding for repeated calls, Bitpont offers [SOL to USDC on Solana](https://www.bitpont.com/swap/sol/usdc/) and [USDC from Arbitrum to Solana](https://www.bitpont.com/bridge/arbitrum/usdc/solana/usdc/). Check the receiving wallet, minimum output and fees first. Moving funds can cost more than a single call.

## Live stream (WebSocket)

For your own Python scripts. It needs the same key:

```python
import asyncio, json, websockets

URI = "wss://superdesk.one/mcp/ws?channels=spikes,supertrend,screener&snapshot=true"
HEADERS = {"Authorization": "Bearer YOUR_API_KEY"}

async def main():
    async with websockets.connect(URI, additional_headers=HEADERS) as ws:
        async for raw in ws:
            event = json.loads(raw)
            print(event.get("channel"), event.get("event"), event.get("data"))

asyncio.run(main())
```

## If it does not work

- **The agent is refused.** Check that the header is `Authorization: Bearer` and a space before the key, and that the key is active in **Account → MCP**.
- **The agent does not see the tools.** Restart the app after you edit the file.
- **Still stuck?** Write through [superdesk.one](https://superdesk.one?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

This is market research, not financial advice.

[Back to the main page](../README.md)
