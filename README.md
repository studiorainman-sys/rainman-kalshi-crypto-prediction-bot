# rainman-kalshi-crypto-prediction-bot
Rainman is a crypto prediction contract trading bot on kalshi markets. Works very well.
# RainMan v1.16 — Kalshi 15-Minute Crypto Trading Bot

**RainMan** is an automated and manual trading bot for Kalshi 15-minute crypto event contracts—including Bitcoin (`KXBTC15M`), Ethereum, Solana, Dogecoin, and XRP. It runs on Windows with an interactive desktop dashboard, real-time Coinbase price feeds, and a hands-free voice assistant.

---

## Key Features

### 1. Trading Modes & Presets
* **Paper Trading:** Simulated fills using live Kalshi orderbook prices.
* **Live Trading:** Automated and manual real-money orders on Kalshi (requires Kalshi API keys).
* **Regular Mode:** Follows model predictions when trading signals qualify.
* **Faded Mode:** Bets on the opposite underdog side when contracts are priced low.
* **Martingale Mode:** Uses 0.01 fractional shares sized to hit profit at a $0.90 early take-profit, featuring 4th+ buy auto-Faded recovery.
* **Auto Presets:** Automatically loads optimal toggle settings whenever you switch between trading modes.

### 2. Interactive Charting
* **Live Indicators:** 1-minute candlesticks paired with a MACD indicator pane and a Curved Wave view with the strike target line.
* **Click-to-Trade:** Place resting **Buy UP**, **Buy DOWN**, **Sell**, or **Alert** lines directly on the chart.

### 3. Hands-Free Voice Assistant ("RainMan")
* **Voice Execution:** Trade hands-free with commands like *"RainMan, buy up"* or *"RainMan, sell all."*
* **Instant Mute:** Say *"stop talking"* at any time to silence the assistant immediately.
* **Extras & Onboarding:** Includes local weather updates, live radio streaming, and a built-in interactive voice tutorial (under 4 minutes) for new users.

### 4. Loss Telemetry & Post-Mortem
* **Trade Diagnostics:** Every losing trade automatically logs detailed price trajectories, indicator states, and missed exit opportunities to `data/*_lost_positions.json` for strategy review.

---

## Download & Setup (Windows)

1. Go to the **[Releases](../../releases)** section on the right side of this page and download the latest `RainMan` Windows `.exe` installer.
2. Run the installer (if Windows SmartScreen appears, click **More info** -> **Run anyway**).
3. Launch **RainMan** from your desktop shortcut.
4. On first launch, select **Tutorial** for a guided voice tour or **Start Trading** to open the dashboard.
5. Open the **API Keys** page (`/api-keys`) inside the app and paste your Kalshi API Key ID and private key PEM directly into the form.

---

## Risk Disclaimer
*Trading event contracts and cryptocurrency involves financial risk. RainMan is a software execution tool and does not guarantee profits. Always test your settings thoroughly in Paper Trading mode before enabling Live Trading.*
