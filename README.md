# SignalForge — OKX Crypto Signal Dashboard

A static, signals-only dashboard for OKX USDT perpetual markets: BTC, ETH and SOL.

## Features
- OKX public market data (no API key): tickers, 5m/15m candles, order book, funding and open interest.
- 5m signal calculation with 15m trend confirmation.
- Early setup vs confirmed LONG/SHORT; WAIT when conditions are mixed.
- ATR-based illustrative stop and three take-profit levels.
- EMA, RSI, MACD, VWAP and ADX-style trend-strength readout.
- Responsive dark interface and session signal journal.
- No order placement, account access or API secrets.

## Run locally
Open `index.html` in a modern browser. If browser restrictions block requests, serve the folder:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Deploy online
1. Create a GitHub repository and upload `index.html`, `vercel.json`, and this README.
2. Import the repository at https://vercel.com/new.
3. Deploy with the default static settings. No environment variables are needed.
4. Open the generated HTTPS URL on your phone or computer.

## Important limitations
- Public API reachability and browser CORS/region access depend on network and OKX availability. The dashboard displays a data error instead of inventing prices when requests fail.
- Liquidation heatmaps are not supplied by these OKX public endpoints. This build intentionally does not fabricate liquidation data.
- Signal scoring is a transparent heuristic, not a validated predictive model. Test with paper trading/backtesting before relying on it. No signal guarantees profit.
- Funding and open-interest refresh cadence can be slower than ticker updates. The page refreshes its data snapshots every 10 seconds.
- This is a front-end static site; the user's PC does not need to stay on after deployment.
