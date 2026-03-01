# 🤖 FINAL • Crypto Signals + News Risk (Binance, MEXC) • Bulletproof v4

![Workflow Banner](FINAL%20•%20Crypto%20Signals%20+%20News%20Risk%20(Binance,%20MEXC)%20•%20Bulletproof%20v4.PNG)

![n8n](https://img.shields.io/badge/n8n-Workflow-orange?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)
![Binance](https://img.shields.io/badge/Binance-Futures-yellow?style=for-the-badge&logo=binance)
![MEXC](https://img.shields.io/badge/MEXC-Spot-blue?style=for-the-badge)
![Telegram](https://img.shields.io/badge/Telegram-Bot-blue?style=for-the-badge&logo=telegram)

> Automated crypto trading signal generator with multi-exchange support, 7 technical indicators, real-time news sentiment analysis, and instant Telegram alerts.

---

## ✨ Features
* 🔄 **Automated Scheduling:** Runs every 5 minutes on autopilot.
* 📊 **Multi-Exchange Support:** Binance Futures & MEXC Spot parallel processing.
* 🧠 **7 Technical Indicators:** EMA, RSI, ATR, Bollinger Bands, VWAP, Volume, Breakout.
* 📰 **News Sentiment Analysis:** Real-time RSS feeds from CoinDesk & Cointelegraph.
* 🎯 **Weighted Scoring System:** 8-factor scoring for signal confidence (max 100 points).
* 🛡️ **Dynamic Risk Management:** ATR-based Stop-Loss & Take-Profit levels.
* 🚫 **Smart Spam Control:** 5-rule deduplication to avoid repeated alerts.

---

## 📈 Technical Indicators & Scoring

### LONG Signal Scoring (Bullish)
| Condition | Points | Description |
|-----------|--------|-------------|
| EMA 50 > EMA 200 | +20 | Macro bullish trend confirmed |
| EMA 9 > EMA 21 | +15 | Short-term bullish momentum |
| Price > VWAP | +10 | Trading above institutional level |
| RSI between 50-70 | +10 | Healthy bullish momentum zone |
| Breakout Up | +20 | Price broke 20-candle resistance |
| Volume Spike | +10 | Strong buying volume confirmation |
| Price > BB Mid | +10 | Above Bollinger middle band |
| No Negative News | +5 | Clean market sentiment |
| **RSI ≥ 70** | **-15** | Penalty for extreme overbought |

*(Note: Short signals use the exact inverse logic)*

---

## 📰 News Sentiment Analysis
The bot scans real-time RSS feeds and detects 30+ negative keywords (e.g., *hack, sec, bankrupt, crash, war, missile*).
* **LOW Risk:** Normal threshold (60)
* **MED Risk:** Stricter threshold (+8 points)
* **HIGH Risk:** Strictest threshold (+15 points)

---

## 🛡️ Risk Management (ATR-Based)
The system uses Average True Range (ATR) for dynamic, volatility-adjusted levels:
* **Stop Loss:** `Entry ± (ATR × 1.2)`
* **Take Profit 1:** `Entry ± (ATR × 1.2)`
* **Take Profit 2:** `Entry ± (ATR × 2.4)`

---

## 🚀 Installation & Setup

1. Open your n8n dashboard.
2. Navigate to: **Workflows → Import from File**.
3. Upload the `workflow.json` file.
4. Set up your Telegram API credentials in n8n.
5. Open the `⚙️ Config` node and enter your Telegram **Chat ID**.
6. Toggle the workflow switch to **"Active"**.

---

## 🚫 Smart Spam Control (Dedup Logic)
Sends a new Telegram alert ONLY if one of these conditions is met:
1. The signal is brand new (or flipped LONG ↔ SHORT).
2. The score has increased by 10+ points.
3. **60 minutes** have passed since the last alert.
4. The Entry Price has changed by at least **1%**.

---
*Built with ❤️ using n8n by Az-CryptoBot*
