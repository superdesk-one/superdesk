<div align="center">

# Superdesk

### What does a tokenized stock really cost next to the real share?

One company trades as many tokens and perpetuals, and each has its own price.<br>
Superdesk puts them all in one table, with the share price and the gap beside them.

### [▶ Compare the prices](https://superdesk.one/tokenized-stocks/?utm_source=github&utm_medium=readme&utm_campaign=superdesk)

No account. Nothing to install.

<a href="https://superdesk.one/tokenized-stocks/?utm_source=github&utm_medium=readme&utm_campaign=superdesk"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tokenized-stocks-dark.gif"><img alt="Screen recording of the Superdesk table: a search for NVIDIA, then every market of the company opens with its price and its gap to the real share" src="assets/tokenized-stocks-light.gif" width="100%"></picture></a>

<sub>Screen recording, December 29, 2026. The prices on the site are newer.</sub>

[Crypto radars](#the-22-radars) · [Free skills for Claude](https://github.com/superdesk-one/superdesk-skills) · [MCP server](#for-ai-agents) · [Guide](https://superdesk.one/docs/guide/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Pricing](https://superdesk.one/pricing/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [X](https://x.com/superdesk_one)

[![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers)
[![Featured on AgentStack](https://agents.techuis.nl/badge/featured.svg)](https://agents.techuis.nl/tool/superdesk)

<a href="https://www.saashub.com/superdesk-one?utm_source=badge&utm_campaign=badge&utm_content=superdesk-one&badge_variant=color&badge_kind=approved" target="_blank"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" alt="Superdesk.one badge" width="150" style="max-width: 150px;"/></a>
[![Measured by Faceabot](https://faceabot.com/badge/one.superdesk/superdesk-mcp.svg)](https://faceabot.com/tools/one.superdesk/superdesk-mcp)
[![contextdog status](https://contextdog.com/badge/one.superdesk/superdesk-mcp.svg)](https://contextdog.com/s/one.superdesk/superdesk-mcp)
[![Listed on PlugMCP](https://plugmcp.ai/api/badge/one.superdesk-superdesk-mcp.svg)](https://plugmcp.ai/mcp/one.superdesk-superdesk-mcp)
[![Listed on SkillsLLM](https://skillsllm.com/badges/listed.svg?slug=superdesk)](https://skillsllm.com/skill/superdesk)
[![SkillsLLM Automated Security Scan](https://skillsllm.com/badges/security.svg?slug=superdesk)](https://skillsllm.com/skill/superdesk)

</div>

## Superdesk in numbers

| | |
|---|---|
| Market radars | **22**, from volume spikes to token unlocks. 5 of them also cover stocks, ETFs and commodities |
| Tokenized stocks and RWA | more than **370** companies, funds and commodities from **11** providers in one table |
| Languages | **14**, the whole interface and not only the home page |
| SD Score | **1 to 100** for a coin: liquidity, age, supply, attention, support and contract safety |
| Tools for AI agents | **5** MCP tools and **3** live WebSocket channels |
| Price during the beta | **$0** for Pro: [create an account](https://superdesk.one/join?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and it opens at once, no card |
| Things to install | **0**: it runs in the browser, on a computer and on a phone |

## Why Superdesk

- **One place instead of ten tabs.** Price, volume, futures positions, whales, unlocks and the talk on X sit next to each other, for a coin or a stock.
- **Stocks and crypto side by side.** One switch turns a radar from crypto to stocks, ETFs and commodities.
- **Starts from a question.** "What jumped today?", "Is this token cheaper than the share?", "Can I trust this coin?" Each radar answers one question and links to the next one.
- **Plain language.** Every number has a short explanation next to it. A new reader does not need a dictionary.
- **Data with a date.** Each board shows the time of its data. When data is old, the page says so.
- **Alerts where you already are.** Radar alerts come to Telegram, with the filters you set.
- **Ready for AI.** Claude, Cursor and Codex can read the same radars through the MCP server, read-only.

## Tokenized stocks, RWA and IPOs

The [Stocks & RWA table](https://superdesk.one/tokenized-stocks/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) puts every token and perpetual of a company next to the price of the real share.

| Question | What the table shows |
|---|---|
| Is the token above or below the share? | The gap in percent, for each provider, now and over 72 hours |
| Where does it trade? | Tokens and perpetuals of one company in one row, sorted by turnover |
| Is that price real? | Markets with little trade are marked and stand apart |
| What happens when the US market sleeps? | A separate view for the hours when the exchange is closed |
| Which companies are near a listing? | IPO and pre-IPO markets in the same table |

5 radars have a TradFi side for stocks, ETFs, indices and commodities: [Screener](https://superdesk.one/radar/screener/?market=tradfi&utm_source=github&utm_medium=readme&utm_campaign=superdesk), [Trading theses](https://superdesk.one/radar/theses/?market=tradfi&utm_source=github&utm_medium=readme&utm_campaign=superdesk), [Daily Read](https://superdesk.one/lab/tradfi-daily-read/?utm_source=github&utm_medium=readme&utm_campaign=superdesk), [SuperTrend](https://superdesk.one/radar/supertrend/tradfi/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and [Spikes](https://superdesk.one/radar/spikes/?market=tradfi&utm_source=github&utm_medium=readme&utm_campaign=superdesk).

Tokenized gold is on the same page: XAUT and PAXG with price, 24-hour change and volume. The trend of gold, indices and stocks is in [SuperTrend for stocks and indices](https://superdesk.one/radar/supertrend/tradfi/?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

**[Who issues stock tokens and what you own](tokenized-stocks/README.md):** 10 issuers, 10 perp venues, pre-IPO markets, free APIs, code, rules and research. 71 links, checked on 29 December 2026.

A token of a share is not always the share itself: read the provider's documents for the rights it gives. Superdesk shows prices, sells no tokens and is not affiliated with the providers.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/steps-dark.png"><img alt="How Superdesk works: find a coin, check the move, decide with a chart, alerts or an AI agent" src="assets/steps-light.png" width="100%"></picture>

1. **Find.** Open the [Screener](https://superdesk.one/radar/screener/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) or [Spikes](https://superdesk.one/radar/spikes/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and pick a coin that moves.
2. **Check.** Look at [Open Interest](https://superdesk.one/radar/open-interest/?utm_source=github&utm_medium=readme&utm_campaign=superdesk), [Funding Stress](https://superdesk.one/radar/funding-stress/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and [Toxicity](https://superdesk.one/radar/toxicity/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): is it new money, a squeeze, or a risky token?
3. **Decide.** Open the chart, set a Telegram alert, or ask your AI agent to compare several coins.

## The 22 radars

The same 4 groups stand in the menu of the site.

### Market

What kind of day it is.

| Radar | What it shows |
|---|---|
| [Screener](https://superdesk.one/radar/screener/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | A sieve for coins: only the ones that meet your terms stay. Movers, volume, funding, sector |
| [Trading theses](https://superdesk.one/radar/theses/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Coins on the desk's list right now: why each one is there, its facts when it came on the radar and now, and the price that proves the idea wrong |
| [Daily Read](https://superdesk.one/radar/daily-read/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | The main things of the market day, in short |
| [Market Regime](https://superdesk.one/radar/market-regime/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | A market thermometer from 0 to 100 |

### Signals

What a coin is doing now.

| Radar | What it shows |
|---|---|
| [Spikes](https://superdesk.one/radar/spikes/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Sudden jumps in volume and price on Binance, Bybit, OKX and Hyperliquid, with Telegram alerts |
| [Breakout Radar](https://superdesk.one/radar/breakout-radar/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Coins that have come close to their yearly high |
| [SuperTrend](https://superdesk.one/radar/supertrend/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Trend direction by timeframe. Green is up, red is down. Also for [stocks and indices](https://superdesk.one/radar/supertrend/tradfi/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) |
| [Toxicity](https://superdesk.one/radar/toxicity/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | SD Score of a token: the warning signs to see before you research it further |
| [Relative Strength](https://superdesk.one/radar/relative-strength/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Coins the market favors today |

### Capital

Where the big money goes.

| Radar | What it shows |
|---|---|
| [Sector](https://superdesk.one/radar/sector/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Which group gains weight: games, AI, memes and others |
| [Buyback Radar](https://superdesk.one/radar/buyback-radar/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Projects that buy back their own tokens, and how much they earn |
| [Supply Flow](https://superdesk.one/radar/supply-flow/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Calendar of token unlocks, next to the usual trading volume |
| [Cross-chain Flow](https://superdesk.one/radar/cross-chain-flow/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Which network money comes to, and which it leaves |
| [Whale Accumulation](https://superdesk.one/radar/whale-accumulation/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Which large holders add to a coin and which reduce it |

### Crowd

What people say and how they bet.

| Radar | What it shows |
|---|---|
| [Rare Today](https://superdesk.one/radar/rare-today/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | The market numbers of the last full day that are rare for their own history |
| [Social radar](https://superdesk.one/radar/attention/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Coins people started to talk about on X |
| [ETF Flow](https://superdesk.one/radar/etf-flows/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Money in and out of US spot Bitcoin, Ether and Solana funds |
| [Liquidations](https://superdesk.one/radar/liquidations/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Forced closings of longs and shorts, by exchange |
| [Delta](https://superdesk.one/radar/delta/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Buyers against sellers, on spot and on futures |
| [Funding Rates](https://superdesk.one/radar/funding-rates/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | What each coin's perpetual pays on 5 exchanges, side by side |
| [Funding Stress](https://superdesk.one/radar/funding-stress/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Where longs or shorts pay unusually much to keep a position |
| [Open Interest](https://superdesk.one/radar/open-interest/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Where futures positions grow or close, by coin |

## Charts

| Page | What it shows |
|---|---|
| [All charts](https://superdesk.one/charts/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | The full list of market charts |
| [Liquidation heatmap](https://superdesk.one/charts/liquidations/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Crypto liquidations reported by Binance, Bybit and OKX over the past 24 hours, grouped by coin. The map shows completed events. |
| [Fear and Greed](https://superdesk.one/charts/crypto-fear-and-greed/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | The mood of the crypto market |
| [Altcoin Season](https://superdesk.one/charts/altcoin-season-index/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Do altcoins beat Bitcoin now |
| [Bitcoin Dominance](https://superdesk.one/charts/bitcoin-dominance/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [USDT Dominance](https://superdesk.one/charts/usdt-dominance/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | Where the weight of the market sits |
| [Total market cap](https://superdesk.one/charts/total-crypto-market-cap/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Stablecoins](https://superdesk.one/charts/stablecoin-market-cap/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [DeFi TVL](https://superdesk.one/charts/defi-tvl/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Funding](https://superdesk.one/charts/funding-rate/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) | The size of the market and its money |

## Telegram alerts

Connect a bot once, set the filters, and it writes to you.

| Bot | What it sends |
|---|---|
| [@Super_desk_bot](https://t.me/Super_desk_bot) | The radars you choose: volume spikes, SuperTrend changes, theses, liquidations and a daily digest |
| [@SuperDesk_ai](https://t.me/SuperDesk_ai) | Your own price alerts: a level or a move on any coin |

## For AI agents

### Try it free: 4 skills for Claude, no API key

Ask Claude "should I buy this coin?" and it often answers from memory. With [**superdesk-skills**](https://github.com/superdesk-one/superdesk-skills) it opens live Superdesk data first: the next token unlock, the trust score, the trend and how much you lose if you are wrong.

```
/plugin marketplace add superdesk-one/superdesk-skills
/plugin install superdesk-skills@superdesk
```

Codex, Cursor and other agents: `npx skills add superdesk-one/superdesk-skills`. No Superdesk account is needed. Research, not investment advice.

### MCP server: all the radars, live

The [Superdesk MCP server](https://superdesk.one/mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) gives an AI agent the same live radars, read-only. It works with Claude, Claude Code, Cursor, Codex, Windsurf and VS Code.

**Connect in 3 steps**

1. Create an API key on [superdesk.one](https://superdesk.one?utm_source=github&utm_medium=readme&utm_campaign=superdesk): **Account → MCP**. It comes with the MCP + PRO plan.
2. Add the server to your agent. In Claude Code it is one command:

   ```bash
   claude mcp add --transport http superdesk https://superdesk.one/mcp --header "Authorization: Bearer YOUR_API_KEY"
   ```

3. Ask: *which coins have unusual funding right now?*

| Your agent | Steps |
|---|---|
| Claude Code | [One command](mcp/README.md#claude-code) |
| Claude on the web and desktop | [Custom connector](mcp/README.md#claude-on-the-web-and-desktop) |
| Cursor | [`.cursor/mcp.json`](mcp/README.md#cursor) |
| Codex | [`config.toml`](mcp/README.md#codex) |
| VS Code | [`.vscode/mcp.json`](mcp/README.md#vs-code) |
| Windsurf | [`mcp_config.json`](mcp/README.md#windsurf) |
| Agent with a Solana wallet | [Pay per call with x402, no account](mcp/README.md#without-an-account-x402) |

All tools and answers to common problems are in [mcp/README.md](mcp/README.md).

## Superdesk Play

[Superdesk Play](https://superdesk.one/play/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) is a free game that trains you to read the market. Everything in it is demo money: nothing can be deposited or withdrawn.

<a href="https://superdesk.one/play/?utm_source=github&utm_medium=readme&utm_campaign=superdesk"><img alt="Superdesk Play, the mission map: short missions, 100 real charts and badges" src="assets/play-map.png" width="100%"></a>

- **100 real charts.** You see a real chart with its name and date hidden and answer where the next 16 candles go: up, down or sideways. Then the answer opens. The candles come from Binance and Hyperliquid.
- **2 tracks.** Lite has 5 short missions with no jargon. Advanced has 5 on spot and perp CVD, open interest, liquidations, funding and stocks.
- **Trade check.** Set the entry, the stop and the target and see the risk before you trade.
- **Badges and points.** They are saved in your Superdesk account.

<a href="https://superdesk.one/play/?utm_source=github&utm_medium=readme&utm_campaign=superdesk"><img alt="Superdesk Play, the arena: a real chart with the next 16 candles hidden and 3 answers, up, chop and down" src="assets/play-arena.png" width="100%"></a>

Play in [English](https://superdesk.one/play/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) or [Russian](https://superdesk.one/ru/play/?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

## Learn

- [Guide](https://superdesk.one/docs/guide/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): a 5-minute quick start and a chapter for every screen
- [Education](https://superdesk.one/education/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): how whale tracking, bridges and perpetual futures work
- [Open interest, delta, funding and liquidations](https://superdesk.one/education/oi-delta-funding-liquidations/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): how to read a futures move
- [Indicators](https://superdesk.one/indicators/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): what each indicator measures
- [Research](https://superdesk.one/research/?utm_source=github&utm_medium=readme&utm_campaign=superdesk): market reports and papers worth reading

## Languages

[English](https://superdesk.one/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Русский](https://superdesk.one/ru/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Українська](https://superdesk.one/uk/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Español](https://superdesk.one/es/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Português (Brasil)](https://superdesk.one/pt-br/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Deutsch](https://superdesk.one/de/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Polski](https://superdesk.one/pl/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Türkçe](https://superdesk.one/tr/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Bahasa Indonesia](https://superdesk.one/id/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [Tiếng Việt](https://superdesk.one/vi/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [한국어](https://superdesk.one/ko/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [日本語](https://superdesk.one/ja/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [简体中文](https://superdesk.one/zh/?utm_source=github&utm_medium=readme&utm_campaign=superdesk) · [繁體中文](https://superdesk.one/zh-hant/?utm_source=github&utm_medium=readme&utm_campaign=superdesk)

## Access

| Plan | What you get | Price |
|---|---|---|
| Free | The open sections, with no account. The other radars are open in part, 30 minutes late | $0 |
| Pro | Every radar in full and live, Telegram alerts, watchlist, dashboard | Free during the beta: [create an account](https://superdesk.one/join?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and Pro opens at once. Then $49 a month |
| MCP + PRO | Pro, plus the radars for your AI agent | $79 a month |

Current terms are on the [pricing page](https://superdesk.one/pricing/?utm_source=github&utm_medium=readme&utm_campaign=superdesk).

## What is next

- **Trading terminal.** Perpetuals from centralized and decentralized exchanges in one window. Coming soon.
- **Algo-bots.** In closed tests now. Coming soon.

## Questions

**What is Superdesk?** A website for research on tokenized stocks, RWA, IPOs and crypto. It puts a screener, charts and 22 radars in one place and explains what each number means.

**Can I buy a tokenized stock or join an IPO on Superdesk?** No. The desk compares prices and shows where a market trades. It sells nothing.

**Is it free?** Some sections are open with no account. Pro is free while the beta lasts: [create an account](https://superdesk.one/join?utm_source=github&utm_medium=readme&utm_campaign=superdesk) and it opens at once. No card is needed.

**Does Superdesk trade for me?** No. Today it shows data and sends alerts. The terminal and the bots are not open yet.

**Can my AI agent use it?** Yes, through the [MCP server](https://superdesk.one/mcp-server/?utm_source=github&utm_medium=readme&utm_campaign=superdesk). Access is read-only.

**Is the source code here?** No. This repository is the public page of the project. It holds no code and no market data.

## Links

| | |
|---|---|
| Website | [superdesk.one](https://superdesk.one?utm_source=github&utm_medium=readme&utm_campaign=superdesk) |
| X | [@superdesk_one](https://x.com/superdesk_one) |
| YouTube | [@superdeskone](https://www.youtube.com/@superdeskone) |
| DEV | [dev.to/superdesk](https://dev.to/superdesk) |
| All links | [linktr.ee/superdesk](https://linktr.ee/superdesk) |

## Contributors

<a href="https://github.com/superdesk-one"><img src="https://github.com/superdesk-one.png?size=96" width="48" height="48" alt="superdesk-one"></a>
<a href="https://github.com/0xfoundev"><img src="https://github.com/0xfoundev.png?size=96" width="48" height="48" alt="0xfoundev"></a>

[superdesk-one](https://github.com/superdesk-one) · [0xfoundev](https://github.com/0xfoundev)

## Disclaimer

Superdesk is a research tool. Nothing here is financial advice or an offer to buy or sell. Crypto and tokenized stocks are risky, and you can lose all the money you put in.


© Superdesk. Configs and code examples are free to use (MIT). Texts and pictures: read, quote and link, with credit. See the [license](LICENSE.md).
