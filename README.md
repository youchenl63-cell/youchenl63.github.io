# Crypto Top Radar

Binance USDⓈ-M USDT perpetual futures market scanner. This is a public-market-data research tool; it does not place orders and does not require an API key.

## Features
- Exchange metadata validation for active USDT-margined perpetual contracts.
- All-market 24-hour ticker feed using Binance WebSocket, with REST fallback endpoints.
- Configurable 24-hour pump threshold and market filters.
- Rotating indicator scan (35 symbols per cycle, about once per minute; up to three concurrent symbol jobs).
- 1-hour EMA20/EMA50 trend context, 15-minute RSI/divergence/liquidity-sweep/structure checks, and 5-minute momentum/ATR/volume ratio.
- 5-minute open-interest change, funding rate, and taker buy/sell ratio when Binance data endpoints provide them.
- Rule-based reversal observation score with reasons and ATR distance examples.
- Local signal journal with 5/15/30-minute forward price observations, CSV export, and optional browser notifications.
- Simplified 5-minute historical price backtest with configurable RSI threshold, holding bars, estimated fees, and slippage.
- Responsive PWA layout for Android and iOS home-screen installation.

## Data and calculation notes
- Live prices come from `!ticker@arr`; REST 24-hour ticker data is used when the WebSocket feed is unavailable.
- Technical analysis uses closed candles to reduce repainting.
- Indicator coverage is intentionally rotated to reduce API pressure. The full market price list is available before every symbol has indicator data; missing indicator fields mean “not analyzed / unavailable”, not zero.
- Open-interest history and taker ratio may be unavailable for some contracts or API regions. The UI leaves unavailable values blank.
- The structure labels are simplified rule-based approximations, not a full discretionary market-structure engine.
- The reversal score is a ranking heuristic, not a probability, forecast, or trading recommendation.
- The signal journal is browser-local and only observes prices while the page is open. It is not a server-side permanent database.
- The backtest uses a simplified RSI plus bearish upper-wick rejection setup. It enters at the next candle open, exits after the configured number of bars, and subtracts estimated round-trip costs. It does not model order-book depth, funding payments, liquidation, market impact, dynamic sizing, or portfolio concurrency. Treat results as exploratory only.

## Run locally
Serve this directory over HTTPS or localhost. Opening `index.html` directly as a file may prevent PWA features and some browser requests.

## Install
- Android: open the GitHub Pages site in Chrome and choose Install app / Add to Home screen.
- iPhone: open the site in Safari, tap Share, then Add to Home Screen.

## Safety
No API keys are requested or stored. No order placement or account access is implemented. Never interpret an alert score alone as a short entry signal; fast-rising contracts can continue squeezing higher.
