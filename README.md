# Sana Computer: ask before you buy

**Long Tail hackathon (CoinGecko × Superteam), Consumer Apps track.**

On Solana, anyone can launch a token in seconds, and the same stock is tokenized by a dozen issuers at different prices. **Sana Computer** is the AI assistant inside Sana, a self-custody money app. Ask it in plain words before you buy: it checks the token, the stock token or the wallet with the CoinGecko API, shows what it found as a card, and links a public page you can share. When it buys for you automatically, it runs the same check first.

- **Live app:** [sana.money](https://sana.money)
- **The same checks without an account:** [sana.money/check](https://sana.money/check)
- **Thread on X:** [x.com/sanafionchain/status/2132336067743531098](https://x.com/sanafionchain/status/2132336067743531098)
- **Demo video:** _link added at submission_

> This repository documents the hackathon entry. Sana's application code is private, so this repo holds the write-up and screenshots only. Everything described here can be tried on the live site.

---

## Ask Sana Computer

### "Is this token safe?"

Computer reads CoinGecko's on-chain data on the token, and the token's mint on Solana, and answers with a plain verdict (**Looks OK**, **Be careful** or **Risky**), the reasons behind it, and a link to the token's public check page. It adds a line on smart money: what the top traders made and how concentrated the holders are.

![Sana Computer answering "Is BONK safe to buy?": Looks OK, an established token listed on CoinGecko and verified by Jupiter, with no one able to mint more or freeze tokens, and holders spread out](images/computer-bonk.webp)

### "What's the real price of this stock token?"

The same share is tokenized by many issuers (Sunrise, xStocks, Ondo, Robinhood, Coinbase and more), and their prices drift apart. Computer lists every version with its price, its premium or discount against the reference price, and its daily volume, and flags versions that are too thin, stale or far off to trust. Sana trades Sunrise's version, so Computer says how that one compares.

![Sana Computer answering "Which NVDA token tracks the share price best?": every tokenized NVDA side by side against the reference price](images/computer-nvda.webp)

### "Check this wallet" / "Is this trader worth copying?"

Any Solana wallet, or your own: its value, its realized and unrealized profit, its largest holdings, and a verdict on each of its 10 largest tokens, from CoinGecko's Solana wallet data.

![Sana Computer checking a trader's wallet: about $3.59M across 995 tokens, $1.30B of realized profit, and none of its 10 largest tokens flagged](images/computer-wallet.webp)


### More you can ask

| You ask | Computer answers with |
| --- | --- |
| "Is this token safe?" | The safety card, plus smart money |
| "Which NVDA token tracks the share price?" | Every tokenized version against the reference price |
| "Check my wallet", "Is this trader worth copying?" | Holdings, profit and a verdict per token |
| "Why did JUP move today?" | Price, volume, buys against sells and news from CoinGecko, with numbered sources |
| "Tell me if anything in my wallet turns risky" | A wallet watch routine (below) |

Every answer that uses this data says **Data by CoinGecko API**, and links the public check page so it can be shared.

## What Computer does on its own

- **Checks before every automatic buy.** Computer can run recurring buys and dip buys from an optional agent wallet. Before each buy it checks the token: one rated Risky or Be careful is never bought without you, and a buy whose price is more than 5% off CoinGecko's is refused. Sells are never blocked.
- **Watches your wallet.** A wallet watch re-checks your largest tokens every six hours and messages you when one is newly flagged, with the reason.

---

## Also in Sana: the same checks everywhere

### Safety verdicts

The verdict looks at:

- who can still mint more tokens or freeze yours;
- liquidity, and how hard it would be to sell;
- how concentrated the holders are, and how much the developer holds;
- the honeypot flag, the token's age, buys against sells, and GeckoTerminal's score;
- issuer controls on Token-2022 tokens (permanent delegate, paused transfers, transfer fees, transfer hooks), read from the token's mint on Solana when CoinGecko doesn't report them.

Established tokens (listed on CoinGecko, verified by Jupiter, with deep liquidity) aren't flagged for normal issuer powers, and tokenized stocks aren't flagged for their issuer's controls, so the warnings stay meaningful.

![Two safety cards: BONK "Looks OK" and a new, thinly traded token marked "Risky"](images/check.webp)

### Public check pages, no account needed

[sana.money/check](https://sana.money/check) has three modes, and every Computer answer links to one:

| Mode | What it shows |
| --- | --- |
| **Token safety** (`/check/<token address>`) | The verdict and the facts behind it, smart money, and a share image for X and Telegram |
| **Stock prices** (`/check/stock/<ticker>`) | Every tokenized version of a share side by side, with each one's premium or discount, its trading venues and spread |
| **Wallet** (`/check/wallet/<address>`) | Any Solana wallet's holdings, profit, and a verdict on its largest tokens. Never indexed by search engines |

<p>
  <img src="images/check-risky.webp" width="32%" alt="Public check page for ASTRA, a token launched that day: Risky, with very little liquidity ($7K) and a young token" />
  <img src="images/check-token.webp" width="32%" alt="Public check page for JUP: Looks OK, with smart money (top traders made $501M), market and holder facts" />
  <img src="images/check-stock.webp" width="32%" alt="NVDA across issuers: twelve tokenized versions against the median price, Sana's version at +0.26%, thin and mismatched versions set aside" />
</p>

### Token pages and the swap

Every crypto token's page shows the verdict under the chart, then **smart money**: what the top 10 traders made, how the number of holders moved this week, and how much the largest wallets hold. Each trader links to their wallet check. Before you sign a swap, the quote is compared with CoinGecko's on-chain price (**vs. market (CoinGecko)**), and a gap of more than 3% is flagged.

<p>
  <img src="images/app-smart-money.webp" width="40%" alt="Token page for JUP: Looks OK, GeckoTerminal score 90/100, and smart money: the top 10 traders made $501M" />
  <img src="images/app-token-swap.webp" width="58%" alt="Token page for JUP with the swap ticket and the price check row: vs. market (CoinGecko) 0.06% above" />
</p>

### Holdings: check my wallet

One tap checks every crypto token you hold, risky ones first, with the main reason for each and your profit or loss. One more tap turns on the wallet watch.

![Check my wallet on Holdings: JUP, Looks OK, "Nothing worrying in CoinGecko's data"](images/app-check-my-wallet.webp)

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

Sana's wallet, trading, card and Sana Computer itself existed before December. For this hackathon we built:

- **in Sana Computer:** CoinGecko answers for token safety, stock token prices across issuers, wallet checks and "why did it move", each linked to a public page; the token check before every automatic buy; and the wallet watch;
- the safety check and its verdict rules, including Token-2022 issuer controls;
- the public check pages for tokens, tokenized stocks and wallets, with share images;
- smart money on token pages, the swap price check, and "Check my wallet".

## Try it

1. Open [sana.money/check](https://sana.money/check) and paste any Solana token address, a stock ticker such as `NVDA`, or a wallet address. No account needed.
2. For the full app, open [sana.money](https://sana.money) and choose **Open app**. Sign in with an email address; Sana creates a Solana wallet only you can sign with. The app is invite-only: the invite code for judges is in the submission form.
3. Open **Computer** and ask "Is BONK safe to buy?", "Which NVDA token tracks the share price best?" or "Check this wallet: <address>".
4. Every page works with an empty wallet, so you can look around without adding money.

## Feedback on the CoinGecko API

- **Token-2022 coverage:** on-chain token info often has no mint or freeze authority for Token-2022 tokens, and doesn't report their extensions (permanent delegate, pausable, transfer fees, transfer hooks). We read those from the mint ourselves; having them in the API would help every wallet.
- **Split multipliers:** for Token-2022 tokens that use a scaled amount, the on-chain price is per base unit, while wallets show the scaled amount. A flag or a scaled price in the response would help.
- **Solana wallet data:** balances and profit worked well for a wallet check. Wallet trades came back empty for the wallets we tried, and there's no transfers endpoint for Solana yet. Recent buys and sells would let us explain where a wallet's profit came from.
- **Batching:** checking many tokens at once (a whole wallet, or a market list) takes one call per token. A batch endpoint for on-chain token info would make it much cheaper.

## Notes

- A check is not a guarantee, and nothing here is investment advice.
- Tokenized stocks are not shares, and are not offered to US persons.

**X:** [@sanafionchain](https://x.com/sanafionchain) · **Built by** Sanafi Labs
