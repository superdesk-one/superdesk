# Tokenized stocks: issuers, venues, data and APIs

Who issues stock tokens, where stock perps trade, and where to get the data. Every link was opened on **29 December 2026**. "Not checked yet" means exactly that: we did not confirm it.

A stock token is not always a share. Some are company shares, some are debt, some are certificates that follow a price. That is why the issuer table says what you actually hold.

- [Issuers](#issuers)
- [Perp venues](#perp-venues)
- [Pre-IPO markets](#pre-ipo-markets)
- [Data and dashboards](#data-and-dashboards)
- [APIs](#apis)
- [Code](#code)
- [Regulation](#regulation)
- [Research](#research)
- [How entries get in](#how-entries-get-in)

## Issuers

| Issuer | What you hold | Chains | Who can buy |
|---|---|---|---|
| [xStocks (Backed)](https://assets.backed.fi/legal-documentation) | Tracker certificate, Swiss law | [Listed in the docs](https://docs.xstocks.fi/) | Not offered to US persons |
| [Ondo Stocks](https://docs.ondo.finance/ondo-stocks/overview) | Total return tracker token of a BVI company, backed by the stocks and ETFs | Ethereum, BNB Chain, Solana | Check the docs for your country |
| [Robinhood Stock Tokens](https://docs.robinhood.com/chain/stock-tokens/) | Tokenized debt security of Robinhood Assets (Jersey) Limited | Robinhood Chain | Not for US persons; limits in Canada, UK, Switzerland |
| [Binance bStocks](https://www.adgm.com/globalassets/market-disclosure/content/prospectus/btech-holdings---prospectus---24-november---ishares_bitcoin_trust_bstocks.pdf) | Certificate issued by BTech Holdings (link: one of the prospectuses, PDF) | BNB Chain | Not offered to US persons |
| [Coinbase Tokenized Stocks](https://docs.base.org/specifications/b20/tokenized-stocks) | B20 token issued by Coinbase | Base | Eligible countries outside the US |
| [Dinari dShares](https://dinari.com/) | Token backed 1:1 by securities in a custodial brokerage account | See [docs](https://docs.dinari.com/docs/what-is-dshare) | 92 jurisdictions including the US, says the issuer |
| [Superstate Opening Bell](https://superstate.com/opening-bell) | Registered company shares | Ethereum, Solana | Wallets that passed KYC |
| [Figure OPEN](https://figure.com/open) | Shares issued natively on chain | Provenance | Not checked yet |
| [ST0x](https://st0x.io) | Token backed by shares, says the issuer | Base, Ethereum, HyperEVM, Robinhood Chain, BNB Chain, 0G | Not checked yet |
| [Backpack Securities](https://support.backpack.exchange/exchange/backpack-securities) | Tokenized securities | Not checked yet | Not in the US, UK, UAE, Japan or on Backpack EU |

[Securitize](https://securitize.io) is a tokenization firm with transfer agent, broker-dealer and ATS roles. It serves issuers and also shows US stock trading.

## Perp venues

A perp follows the price. You never own a share, and you pay or receive funding while you hold it.

- [trade.xyz](https://docs.trade.xyz) - Stocks, indices, commodities, FX and pre-IPO on Hyperliquid (HIP-3). 153 live markets, about $1.9B traded in 24 hours.
- [Entropy](https://docs.entropy.io) - Pre-IPO, stock and ETF perps on Hyperliquid (HIP-3). 33 live markets, about $53M in 24 hours.
- [Paragon](https://docs.paragon.trade) - Crypto index and single-stock perps on Hyperliquid (HIP-3). 34 live markets, about $3.1M in 24 hours.
- [Lighter](https://docs.lighter.xyz/trading/real-world-assets-rwas.md) - Perp exchange with real-world asset markets.
- [Ostium](https://docs.ostium.com) - Stocks, ETFs, commodities, indices and FX on Arbitrum.
- [Variational Omni](https://docs.variational.io) - TradFi and pre-IPO perps with a public stats endpoint.
- [Arcus](https://docs.arcus.xyz) - dYdX Labs exchange for tokenized equities and perps.
- [QFEX](https://docs.qfex.com) - Stock, index and pre-IPO stock perps.
- [Aster](https://docs.asterdex.com) - Crypto, stock and commodity perps.
- [Gains (gTrade)](https://docs.gains.trade) - Crypto, FX, commodities, stocks and indices. Non-crypto markets keep their market hours.

Market counts and volumes come from the Hyperliquid API on 29 December 2026.

## Pre-IPO markets

Private companies have no public share price, so two venues can show very different numbers for the same name. Check whether a price is per share or for the whole company.

- [PreStocks](https://prestocks.com) - Solana tokens with economic exposure to private companies. No shareholder rights. Not for US persons.
- [Paimon Finance](https://paimon.finance) - Tokenized SPV interests in private companies on BNB Chain. Not for US persons.
- [Tessera](https://tessera.pe) - Tokenized private-market instruments.
- [Lighter pre-IPO markets](https://docs.lighter.xyz/trading/real-world-assets-rwas/pre-ipo-markets.md) - Perps quoted as company value, on the assumption of one billion shares.
- [trade.xyz pre-IPO perps](https://docs.trade.xyz/perpetuals/markets/pre-ipo-perpetuals.md) - Cash-settled perps on the expected listing. The page explains what happens if the listing goes another way.

## Data and dashboards

- [RWA.xyz: stocks](https://app.rwa.xyz/stocks) - Value, holders and volume by platform and network.
- [Token Terminal: tokenized stocks](https://tokenterminal.com/explorer/markets/tokenized-stocks) - Market cap, holders and transfers by asset, issuer and chain.
- [CoinMarketCap: tokenized stock](https://coinmarketcap.com/view/tokenized-stock/) - Tokens by market cap with price and volume.
- [Dune: Wall Street sleeps, the price doesn't](https://dune.com/dune/tokenized-stocks-wall-street-sleeps-the-price-doesn-t) - On-chain volume by NYSE session, chain and token type.
- [Dune: weekend volume by issuer and venue](https://dune.com/paigeisonfire/tokenized-stocks-weekend-volume-by-issuer-and-venue) - DEX volume by US market session for six issuers.
- [Castle Labs: pre-IPO markets](https://castlelabs.io/research/pre-ipo-markets) - Daily page on Hyperliquid pre-IPO perps and private-company tokens.
- [Chainlink: tokenized equity feeds](https://docs.chain.link/data-feeds/tokenized-equity-feeds) - On-chain price feeds and their risks.
- [Superdesk: tokenized stocks](https://superdesk.one/tokenized-stocks/?utm_source=github&utm_medium=readme&utm_campaign=tokenized-stocks) - Token and perp prices next to the real share, by provider. *We make this one.*

## APIs

| API | Key | Free limit |
|---|---|---|
| [Hyperliquid info](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/rate-limits-and-user-limits) (covers HIP-3 stock perps) | No | Weight 1,200 a minute per IP |
| [Lighter](https://docs.lighter.xyz/developers/reference/rate-limits.md) | No for order books | 60 requests a minute |
| [Variational Omni stats](https://docs.variational.io/technical-documentation/api) | No | 10 requests in 10 seconds per IP |
| [xStocks public API](https://docs.xstocks.fi/developers/quickstart.md) (assets, proof of reserves, corporate actions) | No for public endpoints | Not checked yet |
| [Base tokenized stocks](https://docs.base.org/sdks/tokenized-stocks/overview) (supply, prospectuses, corporate actions) | No | Not checked yet |
| [CoinGecko Demo](https://docs.coingecko.com/docs/common-errors-rate-limit) | Yes | 100 calls a minute |
| [CoinMarketCap Basic](https://coinmarketcap.com/api/pricing/) | Yes | 50 requests a minute, 15,000 credits a month |
| [0xArchive](https://docs.0xarchive.io/rate-limits) (Hyperliquid and Lighter history) | Yes | 15 requests a second, 50,000 credits a month |
| [Alpha Vantage](https://www.alphavantage.co/premium/) (price of the real share) | Yes | 25 requests a day |

## Code

**From the issuers and venues**

- [backed-fi/backed-token-contract](https://github.com/backed-fi/backed-token-contract) - Token contracts from the xStocks issuer. Solidity, MIT.
- [dinaricrypto/sbt-contracts](https://github.com/dinaricrypto/sbt-contracts) - Contracts behind Dinari dShares. GPL-3.0.
- [ondoprotocol/ondo-global-markets-token-list](https://github.com/ondoprotocol/ondo-global-markets-token-list) - Token list of Ondo Global Markets assets.
- [base/base-std](https://github.com/base/base-std) - Interfaces and mocks for Base, including the B20 standard. MIT.
- [hyperliquid-dex/hyperliquid-python-sdk](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) - Official Python SDK. MIT.
- [elliottech/lighter-python](https://github.com/elliottech/lighter-python) - Official Python SDK for Lighter. Apache-2.0.
- [0xOstium/ostium-python-sdk](https://github.com/0xOstium/ostium-python-sdk) - Python SDK for Ostium.
- [krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli) - Command line and MCP server for crypto, tokenized stocks and futures. MIT.

**From the community**

- [nktkas/hyperliquid](https://github.com/nktkas/hyperliquid) - TypeScript SDK for Hyperliquid. MIT.
- [hypurrquant/perp-cli](https://github.com/hypurrquant/perp-cli) - Command line and MCP server for perps on several venues, HIP-3 included. MIT.
- [0xArchiveIO/0xarchive-mcp](https://github.com/0xArchiveIO/0xarchive-mcp) - MCP server for Hyperliquid and Lighter market data. MIT.
- [rwnliwan/radar-tokenized-stocks](https://github.com/rwnliwan/radar-tokenized-stocks) - Price deviation, redemption windows and proof-of-reserve freshness. Apache-2.0.
- [outputlayer/rwa_cli](https://github.com/outputlayer/rwa_cli) - Rust command line for Ondo stocks on Solana. MIT.
- [DimiMili/stonkpile](https://github.com/DimiMili/stonkpile) - Ratings of tokenized stocks on Solana, with an MCP endpoint. MIT.
- [superdesk-one/superdesk-skills](https://github.com/superdesk-one/superdesk-skills) - Skills for AI agents that read the Superdesk pages. *We make this one.*

## Regulation

- [SEC staff statement on tokenized securities](https://www.sec.gov/newsroom/speeches-statements/corp-fin-statement-tokenized-securities-012826) - Categories of tokenized securities under US law. Staff views, 28 January 2026.
- [SEC innovation exemption, release 2026-90](https://www.sec.gov/newsroom/press-releases/2026-90-sec-issues-innovation-exemption-facilitate-trading-tokenized-nms-stock-request-comment) - Temporary conditional relief for on-chain trading of certain US stocks. 17 September 2026.
- [ESMA risk monitor 2/2026](https://www.esma.europa.eu/sites/default/files/2026-09/ESMA50-1949966494-4282_TRV_Risk_Monitor_2_2026.pdf) - The section on tokenized equities starts on page 47. PDF.
- [EU DLT Pilot Regime](https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/dlt-pilot-regime) - EU rules for trading and settling on-chain instruments, in force since March 2023.

## Research

- [Price Discovery around Stock Market Reopenings](https://arxiv.org/abs/2611.41257) - Weekend information in equity perps: 421 US stocks, 22 venues. Preprint.
- [NEST: Stale-Robust Tokenized-Stock Measurement](https://arxiv.org/abs/2610.21491) - How to measure prices when the stock market is closed. Preprint.
- [When Cross-Venue Agreement Is Not Price Discovery](https://arxiv.org/abs/2608.09188) - What a 24/7 oracle knows while the market is closed. Preprint.
- [Basis-Only Funding Is Not Dividend Fair](https://arxiv.org/abs/2610.22839) - Dividends and funding in equity perps. Preprint.
- [Perpetual Futures for Stocks: The SpaceX Pre-IPO Market](https://arxiv.org/abs/2609.05433) - Preprint.
- [Tokenized but Illiquid?](https://arxiv.org/abs/2606.01131) - Secondary-market liquidity of tokenized assets, wider than stocks. Preprint.
- [RedStone: Tokenized Stocks 2026](https://www.redstone.finance/research/tokenized-stocks-2026/) - Industry report by an oracle vendor, October 2026.

## How entries get in

Open an [issue](https://github.com/superdesk-one/superdesk/issues) with a link and one sentence. For an issuer, add the document that says what the holder owns and who cannot buy.

Nobody pays to be here, and competitors of Superdesk are welcome. We do not take referral links or numbers without a source and a date. If you work on the project, say so: we do the same with our own entries.

The list is kept by the team of [Superdesk](https://superdesk.one/?utm_source=github&utm_medium=readme&utm_campaign=tokenized-stocks). This is a reference, not investment advice. Rules on who can buy change, so read the issuer's own documents first.

[Back to Superdesk](../README.md)
