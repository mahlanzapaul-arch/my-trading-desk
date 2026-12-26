# My Trading Desk — Stage 2 preview

Mobile-first trading analysis web app.

## What's implemented
- Responsive iPhone-first dashboard and navigation.
- XAUUSD, Nasdaq and US30 chart selector.
- Embedded TradingView Advanced Chart widgets (internet connection required).
- Africa/Johannesburg chart timezone.
- Analysis, signals and settings sections ready for later modules.

## Important data limitations
- TradingView widgets are an external chart display, not an XM MT5 connection.
- Their quotes, symbol names, trading sessions and real-time/delayed status may differ from XM.
- MT5 iPhone does not provide the desktop terminal interface used by the standard MetaTrader5 Python package.
- Direct XM integration will require a supported broker data/API route or a separately hosted MT5 desktop terminal/bridge, if available and permitted by XM.
- No live XM data, AI-generated signals, indicator calculations, or order execution are implemented yet.
- Never put broker passwords or API secrets in frontend files.

## Use
Open `index.html` with internet access. For installability, host the folder on an HTTPS static host, open it in iPhone Safari, then Share → Add to Home Screen.

## Next
Stage 3: implement our own rule-based market-structure and liquidity analysis using reliable candle data, with clear source labels and no fabricated quotes.
