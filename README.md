# Crypto Terminal Demo

[![Live demo](https://img.shields.io/badge/live-demo-E8761F)](https://episode-lab.github.io/Crypto-terminal-demo/)
![Platform: Telegram Mini App](https://img.shields.io/badge/Platform-Telegram_Mini_App-26A5E4)
![Markets: futures | spot](https://img.shields.io/badge/Markets-futures_%7C_spot-lightgrey)
![Languages: EN | RU](https://img.shields.io/badge/languages-EN_%7C_RU-blue)

**Crypto Terminal is a SaaS tool for crypto traders.** You enter a ticker, choose a time horizon and press **SCAN**. The terminal calculates a ready trade setup with entry zone, targets, stop and a second scenario, and shows it on a chart. It runs inside Telegram. You install nothing.

**Ready setups for communities.** Crypto Terminal gives ready trade setups. It can be integrated into any community as a daily bot or as a bot that posts on a schedule. Integration is by agreement.

**Platform:** Telegram Mini App + server backend (Python, FastAPI, PostgreSQL, Docker) + client code (JavaScript, HTML, CSS). Details are in [Built with](#built-with). The full version is available only by agreement. Contact: **epiai.lab [at] gmail.com**.

**[▶ Open the terminal: go to the chart](https://episode-lab.github.io/Crypto-terminal-demo/)**

**English** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

Part of [Episode Lab](https://episode-lab.github.io)

> **Disclaimer.** Crypto Terminal is an analysis tool. Its output is not financial advice and not a promise of profit. Trading crypto carries high risk, including loss of capital. The live demo on this page uses **random data**, not real signals. You use the product at your own risk.

[![Crypto Terminal: result card and chart. Click to open the terminal.](docs/img/terminal-results.png)](https://episode-lab.github.io/Crypto-terminal-demo/)

## Screenshots

Screenshots of the working terminal (test mode, phone size): input form, chart, analysis and algorithmic summary.

<p><img src="docs/img/real-1-form.png" width="24%" alt="Terminal form"> <img src="docs/img/real-2-chart.png" width="24%" alt="Chart"> <img src="docs/img/real-3-analysis.png" width="24%" alt="Analysis"> <img src="docs/img/real-4-summary.png" width="24%" alt="Algorithmic summary"> </p>

The live demo page uses random data. These screenshots show the real terminal interface.

## What kind of product it is

Crypto Terminal is a **self-sufficient SaaS product**. It lives fully inside Telegram as a Telegram App (Mini App). It sells itself:

- It accepts payments automatically, in **cryptocurrency** and in **Telegram Stars**.
- It keeps its own user accounts: balance, top-ups and scan history.
- It needs no manual work from the owner to sell access and to serve users.

## Goal

Reading charts, order books and indicators by hand takes hours. Crypto Terminal puts this routine into one scan. The goal is to save a trader's time and to give a clear, structured trade plan with the risk shown, so the trader can make the decision.

## How to use it

1. Open the terminal in Telegram.
2. Type a ticker, for example BTC.
3. Choose Quick analysis or Deep analytics.
4. Choose Scalp, Intraday, Swing or long-term.
5. Press **SCAN** and read the setup on the chart: entry zone, targets, stop, alternative scenario.
6. Switch between **Lines** and **Box** view if you need it.

## What it does

| Step | What you do | What you get |
|---|---|---|
| 1. Asset | Type a ticker, for example BTC, XRP, SUN. The terminal adds USDT itself. | A futures or spot market for the asset. All futures and spot modes are available. |
| 2. Mode | Quick analysis (0.5 credit, about 50 cents) or Deep analytics (1.0 credit, about 1 dollar). | Quick: a short summary for the cryptocurrency. Deep: the full summary with chart, setup and a written explanation. |
| 3. Horizon | Scalp (1–5 min), Intraday (15 min–1 h), Swing (4 h–1 day) or long-term. | Setup that fits your style. |
| 4. Scan | Press **SCAN**. | Entry zone, three targets, stop, probability, alternative scenario. |

## Main parts

| Part | Details |
|---|---|
| Quant core | Multi-timeframe analysis, volume and flow, oscillator divergences, liquidity zones, volatility (ATR), Hurst exponent, fear and greed index. |
| Macro filter | The result takes the Bitcoin and Ethereum context into account. |
| Two views | **Lines** for limit orders. **Box** shows the risk and reward ratio at a glance. |
| Ticker check | The terminal checks the ticker against USDT markets of large exchanges. A wrong ticker costs no credits. |
| Credits | You pay only for scans that finished. Balance and top-up are in the profile. |
| Payment | Automatic. Telegram Stars or cryptocurrency. |
| User accounts | The terminal keeps balance and history for every user. |
| Support | AI assistant inside the app. |
| Languages | English and Russian. |

## Live demo

The [demo page](https://episode-lab.github.io/Crypto-terminal-demo/) shows how the terminal works and what its output looks like: the form, the chart, the analysis and the summary. The **backend is not connected**. The demo has no strategy logic, no unique strategy development and no assessment of the probability of asset moves. All data is **random** and built around the current BTC price. The page was made for a YouTube stream. The EN and RU switch is in the top right corner.

## Built with

| Layer | Technology |
|---|---|
| Client | Telegram Mini App (HTML, CSS, JavaScript), TradingView charts |
| Backend | Python, FastAPI |
| Data | PostgreSQL |
| Deployment | Docker, nginx |
| Payments | Telegram Stars and crypto payments (automatic) |
| AI | Language model through OpenRouter for the written explanation and the assistant |
| Market data | Public exchange APIs |

## Status: open for discussion

The code is **ready and in active work**. It is **not published yet**. We invite specialists to discuss it with us. Together we can improve the product and launch it.

We look for:

- developers (Python, Telegram Mini Apps);
- quant and trading specialists;
- partners who want to buy, license or co-develop the product.

## Contact

This page is a short overview. Full details are **not published here**: the Telegram bot, the server, the source code, access and prices. To discuss, write to **epiai.lab [at] gmail.com**.

## License

All rights reserved. The demo page is published for viewing.
