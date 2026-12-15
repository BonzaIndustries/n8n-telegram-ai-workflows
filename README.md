# n8n + Gemini + Telegram Workflows

Lightweight, low-token n8n automations built by **BonzaIndustries**. All workflows run on a free Google AI Studio (Gemini Flash Lite) key and a standard Telegram bot.

## Available Workflows

| Workflow | Description | Price / Link |
| :--- | :--- | :--- |
| **Daily Crypto News Digest** | Pulls CoinDesk RSS at 8 AM, summarizes top 5 headlines + market sentiment, sends to Telegram | **[Free ($0) - Download on Gumroad](https://gumroad.com)** *(or grab the `.json` in this repo)* |
| **Multi-Coin Crypto Alert Bot** | Scans OKX every 30m for EMA 20/50 + RSI 14 alignment with 4h cooldown & AI read | **[Get it on Gumroad ($10)](https://bonza2p.gumroad.com/l/htzzas?_gl=1*mrryu2*_ga*MTk3MzEyNDI0OS4xNzk3MjgxNTM2*_ga_6LJN6D94N6*czE3OTczNDc2MDUkbzYkZzEkdDE3OTczNDc2OTQkajYwJGwwJGgw)** |
| **AI Website & Price Monitor** | Checks any URL hourly with built-in snapshot diffing and pings Telegram only on real changes | **[Get it on Gumroad ($15)](https://bonza2p.gumroad.com/l/imudwy?_gl=1*mrryu2*_ga*MTk3MzEyNDI0OS4xNzk3MjgxNTM2*_ga_6LJN6D94N6*czE3OTczNDc2MDUkbzYkZzEkdDE3OTczNDc2OTQkajYwJGwwJGgw)** |

## Quick Setup
1. Download the `.json` file and import it into your n8n (`Workflow -> Import from File`).
2. Add your free Gemini API key from Google AI Studio and your Telegram Bot Token / Chat ID.
3. Run a manual test once, then flip the workflow to **Active**.
