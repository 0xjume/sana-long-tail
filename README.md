# Sana: check before you buy

**Long Tail hackathon (CoinGecko × Superteam), Consumer Apps track.**

On Solana, anyone can launch a token in seconds. Sana is a self-custody money app that checks every token, quote, tokenized stock and wallet with the CoinGecko API before you put money in, and says what it found in plain words.

- **Live app:** [sana.money](https://sana.money)
- **Public checks, no sign-in:** [sana.money/check](https://sana.money/check)
- **Demo video:** _link added at submission_

![Sana: "Buy $TSLA at 3am. Pay for coffee at 9am." above the app's home screen](images/landing.webp)

> This repository documents the hackathon entry. Sana's application code is private, so this repo holds the write-up and screenshots only. Everything described here can be tried on the live site.

---

## What it does

### Token safety check

Before you buy a token, Sana gives a plain verdict (**Looks OK**, **Be careful** or **Risky**) with the reasons behind it:

- who can still mint more tokens or freeze yours;
- liquidity, and how hard it would be to sell;
- how concentrated the holders are, and how much the developer holds;
- the honeypot flag, the token's age, buys against sells, and GeckoTerminal's score;
- issuer controls on Token-2022 tokens (permanent delegate, paused transfers, transfer fees, transfer hooks), read from the token's mint on Solana when CoinGecko doesn't report them.

Established tokens (listed on CoinGecko, verified by Jupiter, with deep liquidity) aren't flagged for normal issuer powers, so the warnings stay meaningful.

The check appears on every token page, in the swap ticket before you sign, and as a public page you can share.

![Two safety cards: BONK "Looks OK" and a new, thinly traded token marked "Risky"](images/check.webp)

### Public check pages

[sana.money/check](https://sana.money/check) works without an account and has three modes:

| Mode | What it shows |
| --- | --- |
| **Token safety** (`/check/<token address>`) | The verdict and the facts behind it, smart money, and a share image for X and Telegram |
| **Stock prices** (`/check/stock/<ticker>`) | Every tokenized version of a share (Sunrise, xStocks, Ondo, Robinhood, Coinbase and more) side by side, with each one's premium or discount, its trading venues and spread. Thin, stale and mismatched versions are set aside |
| **Wallet** (`/check/wallet/<address>`) | Any Solana wallet's holdings, its realized and unrealized profit, and a verdict on its largest tokens, using CoinGecko's Solana wallet data. Wallet pages are never indexed by search engines |

<p>
  <img src="images/check-token.webp" width="49%" alt="Public check page for JUP: Looks OK, an established token, with smart money (top traders made $501M), market and holder facts" />
  <img src="images/check-stock.webp" width="49%" alt="NVDA across issuers: twelve tokenized versions against the median price, Sana's version at +0.26%, thin and mismatched versions set aside" />
</p>

### Inside the Sana app

The same CoinGecko checks are built into the wallet app itself, where people actually buy, so they see them at the moment it matters.

#### Token pages

Every crypto token's page shows the verdict right under the chart, with GeckoTerminal's score and a link to share the check. Below it, **smart money**: what the top 10 traders made, how the number of holders moved this week, how much the largest wallets hold, and each top trader's realized profit. Each trader links to their wallet check, so you can see what a profitable wallet holds before copying it.

<img src="images/app-smart-money.webp" width="60%" alt="Token page for JUP: Looks OK, GeckoTerminal score 90/100, and smart money: the top 10 traders made $501M, holders -0.1% this week, the largest wallet holds 25%" />

#### The swap

Before you sign a swap, the quote is compared with CoinGecko's on-chain price and shown as **vs. market (CoinGecko)**. A gap of more than 3% is flagged with a warning to try a smaller amount or check the token first.

![Token page for JUP with the swap ticket: 25 USDC to JUP, and the price check row "vs. market (CoinGecko): 0.06% above"](images/app-token-swap.webp)

#### Holdings: check my wallet, and a wallet watch

- **Check my wallet:** one tap checks every crypto token you hold, with the risky ones first, the main reason for each, and your profit or loss on each token.
- **Wallet watch:** after the check, one more tap asks Sana to keep watching. It re-checks your largest tokens every six hours and tells you when one is newly flagged.

![Check my wallet on Holdings: JUP, Looks OK, "Nothing worrying in CoinGecko's data"](images/app-check-my-wallet.webp)

#### Sana Computer, the AI assistant

Ask in plain words and it answers from CoinGecko's data, shows the result as a card, and links the public check page to share:

| You ask | It answers with |
| --- | --- |
| "Is this token safe?" | The safety card, plus a line on smart money |
| "Check my wallet", "Is this trader worth copying?" | Holdings, profit and a verdict per token |
| "Which NVDA token tracks the share price?" | The stock comparison across issuers |
| "Why did it move?" | Price, volume, buys against sells and news from CoinGecko, with numbered sources |
| "Tell me if anything in my wallet turns risky" | A wallet watch routine |

**Safer automatic buys.** Sana Computer can run automatic buys from an optional agent wallet. Before each buy it checks the token: one rated Risky or Be careful is never bought without you, and a buy whose price is more than 5% off CoinGecko's is refused. Sells are never blocked.

Wherever this data appears, in the app or on the public pages, Sana says **Data by CoinGecko API**.

---

## How the CoinGecko API is used

All calls are made from Sana's server to the CoinGecko Pro API, and answers are cached briefly.

| Endpoint | What Sana uses it for |
| --- | --- |
| `onchain/networks/solana/tokens/{address}/info` | Safety check: mint and freeze authority, holders and top-10 share, honeypot flag, developer holding, GeckoTerminal score |
| `onchain/networks/solana/tokens/{address}?include=top_pools` | Liquidity, token age, buys against sells and volume; the price for the swap price check |
| `onchain/networks/solana/tokens/{address}/top_traders`, `/top_holders`, `/holders_chart` | Smart money: what the top traders made, the largest holders, and the holder count over the week |
| `onchain/wallets/{address}/balances?networks=solana` | A wallet's holdings for the wallet check |
| `onchain/wallets/{address}/pnl?networks=solana` | A wallet's realized and unrealized profit, per token |
| `onchain/networks/solana/tokens/{address}/pools`, `onchain/networks/solana/pools/{pool}/ohlcv/{timeframe}` | Price charts |
| `onchain/networks/solana/trending_pools` | Trending tokens |
| `onchain/simple/networks/solana/token_price/{addresses}` | Prices and 24-hour change for holdings |
| `simple/price` | Bitcoin and SOL's 24-hour moves, as context for "why did it move" |
| `news` | Recent news about a token, cited by Sana Computer |
| `search`, `coins/markets` | Other issuers' tokens for the same stock, with price and volume |
| `rwas/markets`, `rwas/{id}/tickers` | Each tokenized stock's trading venues and spread, with CoinGecko's stale and anomaly flags |
| `companies/public_treasury/{coin}` | The crypto a listed company holds (for example, "Strategy holds 853,000 BTC") |

CoinGecko's wallet and holder data is in beta. Sana treats it with care: an unrealized loss far larger than what a wallet holds is treated as a gap in the data and not shown, and tokenized stocks aren't flagged for their issuer's normal controls.

## How Solana is used

- **Self-custody wallets.** Each user has their own Solana wallet (a Privy embedded wallet). Sana prepares transactions and the user's wallet signs them; Sana never holds users' funds.
- **Everything settles on Solana:** token swaps through Jupiter, tokenized stocks as SPL tokens, and transfers.
- **Reading the chain directly.** When CoinGecko has no mint or freeze authority data, Sana reads the token's mint account on Solana, including Token-2022 extensions that let an issuer control holders' tokens.
- **The checks work for any Solana token or wallet address**, including tokens that launched minutes ago.

## Built during the hackathon (from 1 December)

Sana's wallet, trading and card existed before December. For this hackathon we built:

- the safety check and its verdict rules, including Token-2022 issuer controls;
- the public check pages for tokens, tokenized stocks and wallets, with share images;
- smart money on token pages;
- the swap price check;
- "Check my wallet" and the wallet watch;
- CoinGecko answers in Sana Computer, including the wallet and stock tools;
- the token check before every automatic buy.

## Try it

1. Open [sana.money/check](https://sana.money/check) and paste any Solana token address, a stock ticker such as `NVDA`, or a wallet address. No account needed.
2. For the full app, open [sana.money](https://sana.money) and choose **Open app**. Sign in with an email address; Sana creates a Solana wallet only you can sign with. The app is invite-only: the invite code for judges is in the submission form.
3. Every page works with an empty wallet, so you can look around without adding money.

## Feedback on the CoinGecko API

- **Token-2022 coverage:** on-chain token info often has no mint or freeze authority for Token-2022 tokens, and doesn't report their extensions (permanent delegate, pausable, transfer fees, transfer hooks). We read those from the mint ourselves; having them in the API would help every wallet.
- **Split multipliers:** for Token-2022 tokens that use a scaled amount, the on-chain price is per base unit, while wallets show the scaled amount. A flag or a scaled price in the response would help.
- **Solana wallet data:** balances and profit worked well for a wallet check. Wallet trades came back empty for the wallets we tried, and there's no transfers endpoint for Solana yet. Recent buys and sells would let us explain where a wallet's profit came from.
- **Batching:** checking many tokens at once (a whole wallet, or a market list) takes one call per token. A batch endpoint for on-chain token info would make it much cheaper.

## Notes

- A check is not a guarantee, and nothing here is investment advice.
- Tokenized stocks are not shares, and are not offered to US persons.

**X:** [@sanafionchain](https://x.com/sanafionchain) · **Built by** Sanafi Labs
