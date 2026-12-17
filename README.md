> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Memecoin Intelligence Bot

A Solana token scanner that runs around the clock. It watches for new token launches, weeds out low-quality ones, scores the survivors using real trading data, and pushes alerts straight to Telegram. It's built for traders who want to get in early without staring at charts all day.

---

## What It Does

Every 30 seconds, the bot scans DexScreener for new Solana tokens. Each token goes through a filter that removes obvious rugs and weak launches. Tokens that make it through get scored and sent to your Telegram channel as an alert.

You decide whether to buy. The bot does the research.

---

## Benefits

- Catch early token launches you'd otherwise miss
- Automatic filters screen out low liquidity, low volume, and suspicious tokens
- A scoring system ranks every token so you know which ones deserve attention
- Runs 24/7 on a VPS, so it keeps working while you sleep
- A Claude AI analysis layer explains why a token is interesting and suggests exit ranges
- A single alert reaches all subscribers at the same time

---

## Alert Format

Every alert sent to Telegram looks like this:
```
NEW TOKEN ALERT

Name: PepeCat
Ticker: $PEPECAT
Contract: 7xK3...9mNp
Chain: Solana

-----------------
METRICS
Market Cap: $48K
Liquidity: $22K
Volume (5m): $8K
Holders: 312 (growing fast)
Buy/Sell Ratio: 74/26

-----------------
SAFETY
Mint Renounced: Yes
Liquidity Locked: Yes
Top Holder: 8%
Tax: 0/0

-----------------
HYPE SCORE: 7/10
RISK LEVEL: Medium
OPPORTUNITY SCORE: 8/10

-----------------
CLAUDE ANALYSIS
Early momentum with clean contract. Holder growth is
organic. Watch for whale exit above $200K mcap.
Suggested exit: 3x-5x range.

-----------------
Age: 14 mins
DexScreener: https://dexscreener.com/solana/...
Rugcheck: https://rugcheck.xyz/tokens/...
```

---

## Filter Criteria

A token has to meet all of the following before an alert is triggered:

- Chain: Solana only
- Market Cap: above $30,000 (Pump.fun tokens)
- Liquidity: above $10,000 (Raydium graduated tokens)
- Volume (1h): above $5,000
- Buys (1h): above 20

---

## Scoring System

Each token is scored out of 10 based on:

- Volume momentum
- Buy pressure vs sell pressure
- Price change over the last hour
- Liquidity depth
- Market cap progression

Risk levels:
- Score 8 and above: Low risk
- Score 6 to 7: Medium risk
- Score 5 and below: High risk

---

## Tech Stack

- Node.js
- DexScreener API
- Rugcheck API
- Claude AI (Anthropic)
- Telegram Bot API
- PM2 (process manager)
- Ubuntu VPS (24/7 uptime)

---

## Disclaimer

This bot is for informational purposes only. Nothing it sends constitutes financial advice. Memecoin trading carries a significant risk of total loss. Always do your own research before making any investment decision.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
