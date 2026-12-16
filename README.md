n8n Workflows & Local Python Scripts

Lightweight n8n automations and local Python utilities built by BonzaIndustries. The n8n workflows run on a Google AI Studio (Gemini Flash Lite) key and a standard Telegram bot; the Python tools run locally from your own folder and .env file.

Available Workflows & Scripts


Tool	Description	Price / Link
Daily Crypto News Digest (n8n)
	Pulls CoinDesk RSS at 8 AM, summarizes top 5 headlines + market sentiment, sends to Telegram	Free (€0) - Download on Gumroad (or grab the .json in this repo)
Multi-Coin Crypto Alert Bot (n8n)
	Scans OKX every 30m for EMA 20/50 + RSI 14 alignment with 4h cooldown & AI read	Get it on Gumroad (€10)
AI Website & Price Monitor (n8n)
	Checks any URL hourly with built-in snapshot diffing and pings Telegram only on real changes	Get it on Gumroad (€15)
Python PDF Invoice Sorter to CSV
	Extracts invoice fields with Gemini (gemini-3.5-flash-lite), sorts PDFs into monthly folders, logs semicolon CSV, skips duplicates via SHA-256, optional Telegram/WhatsApp alerts	Get it on Gumroad (€19)
Offline CSV Cleaner & Merger (Python)
	Runs 100% offline with no API keys, detects ; , or tab delimiters, normalizes dates and European numbers, removes duplicates via SHA-256	Get it on Gumroad (€14)


Quick Setup (n8n)

1. Download the .json file and import it into your n8n (Workflow -> Import from File).
2. Add your Gemini API key from Google AI Studio and your Telegram Bot Token / Chat ID.
3. Run a manual test once, then flip the workflow to Active.

Quick Setup (Python)

1. Unzip the package, install dependencies (pip install -r requirements.txt), and copy .env.example to .env.
2. Keep DRY_RUN=true on the first run to inspect output before moving or writing files.
3. Flip DRY_RUN=false when ready.
