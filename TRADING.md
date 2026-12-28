# Trading system - Don + Claude

Goal: improve paper trading proof before real money.

Markets: stock futures (long/short), crypto scalping, forex top 4 XAUUSD priority EURUSD GBPUSD USDJPY.
Capital paper: Rs 5,00,000 each bot. SL risk 1% normal, 0.5% half, 2% only score 90+.
Daily loss cap -5%, profit target +5% no cap, never force.

Hard gates:
- Level first, no mid-range, no entry into opposing support/resistance.
- Strong bias same direction (BTC for crypto, HTF/DXY for forex).
- Timeframes: Daily bias, 1H target, 15M level, 5M close+retest, 1M entry.
- Fake breakout filter: 5m close beyond + retest hold/reject + volume/order flow.
- Early exit if bias/flow flips against trade.
- Proper setup can be taken even if score low. Weak setup WAIT.

Claude task: review this system, suggest code/backtest improvements in this repo. Don will verify with paper results.
