# Nifty options algo on Angel One

Research for a rule-based Nifty 50 options algo on Angel One SmartAPI, to be paper-traded first. Gathered on 8 Dec 2026. These are test results, not advice to trade.

## Main findings

- The opening range breakout, Bollinger squeeze and previous-day high/low break made money from 8 Sep to 8 Dec 2026 but lost over the nine months before.
- Only the 5-minute SuperTrend 10/3 flip was profitable in both periods: +2,040 and +1,226 Nifty points after cost.
- Limiting entries to 9:25-13:00 kept most of that profit with 40% fewer trades.
- For option buying the edge is thin: an ATM option moved 0.54 points per Nifty point and lost about 2-3 points an hour with 8-14 days to expiry.

## Still to be added

The data (Nifty candles, option strike candles, India VIX), trade logs, analysis scripts and the full reference document are packaged in `nifty-options-algo-angel-one.zip` and have not been uploaded yet.
