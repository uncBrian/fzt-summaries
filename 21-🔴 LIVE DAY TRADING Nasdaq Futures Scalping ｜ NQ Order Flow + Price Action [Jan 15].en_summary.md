# 21 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 15].en

*Summary generated from transcript*

---

# NQ Futures Live Day Trading Session Summary: Scalping with Order Flow + Price Action [Jan 15]

## 1. Overview
Live scalping session on **NQ Futures** (Nasdaq E-mini) during a **rotational, range-bound market** within the weekly range (no acceptance outside prior 2-week balance area since mid-Dec). Session focused on **pre-market prep, NY open execution, and intraday management**. Trader identified **bullish bias** from GlobeX rally (300+ pt off lows on SMCI earnings/chip rotation), but emphasized caution due to liquidity build, no momentum, and rotation risks. Key trades: **3 long scalps** (50-60 pts each) on dips to value areas/previous week VAL/POC, trimming into resistance (e.g., 890s-925s). Total ~150-200 pts captured across attempts. Market ended flat in **D-shaped NY profile** (111-pt initial balance, rotation 890-925), no breakouts. Broader context: MAG7 mixed (Nvidia/AMD strong on chips, Google/Apple weak), ES/RTY supportive, VIX crushed to 15.50s.

## 2. Key Concepts & Technical Details
- **Volume Profile & Auction Theory**:
  - **Developing weekly profile**: Stuck in massive liquidity build (POC ~890-900s, VAL ~830-860s, VAH ~920-925s). No acceptance outside prior week POC/VAH/VAL → rotation until break.
  - **Daily/NY session profiles**: D-shaped (high volume at POC ~890s, thin tails). LVNs (gray boxes) as magnets/support (e.g., break LVN for continuation; false breaks common).
  - **Key levels** (all NQ pts): 
    | Timeframe | Support (Dip Buy Zones) | Resistance (Trim/Sell Zones) |
    |-----------|--------------------------|------------------------------|
    | Pre-Mkt/Weekly | 830s (shelf edge), 860-870s, 800s (POC test) | 890-900s (POC), 920s (NY open), 12526 (stops) |
    | NY Open/IB | 878-887 (low of day/GlobeX pivot), 856s (VAL) | 925s (IB high/PDH), 26125 (weekly high) |
    | Intraday | 890s (delta pivot), 903s (VAH) | 912-920s (NY open), 26104 (old VAH) |
  - **Imbalances**: Buy-side below 890s (fill for upside), sell-side 1040-1044/1415s (targets post-break).
  - **Market states**: Value-seeking (left prior day VAL → bullish), fair value rotation (no base above/below POC).

- **Order Flow & Tape Reading**:
  - **Delta analysis**: Outlier delta at 890-900s (key pivot; negative divergence = passive sellers winning). Absorption (limit bids eating aggressive sells), trapped traders (e.g., 197-lot seller @888, 190-lot @860s → fuel squeezes).
  - **Biases**: Bullish if reclaim NY open (920s)/base above POC (cash positive). Bearish if lose prior week VAH (~887s) → 740-775s. Passive selling @900s/925s traps buyers.
  - **Flow zones**: 5-min turning positive but extended (wait for reclaim). CVD divergence (aggressive buys losing → passive sellers control).

- **Price Action & Indicators**:
  - **EMAs (20/50 bundle)**: Close back to EMAs = bid zone.
  - **Bollinger Bands**: Desperate turns signal squeezes.
  - **Patterns**: False breaks (e.g., under LVN), wicks trapping (sellers under 820s/888s), inverse H&S (890-925 shoulders, 890 neckline).
  - **Sessions**: GlobeX reclaim VAL/POC bullish; Asia sideways → London rally on earnings.
  - **Strategies**:
    - **Dip buys**: Into VAL/LVN/prior week levels (830-870s), base + trap sellers → squeeze to VAH/PDH.
    - **Breakouts**: Base above NY open/POC (890-920s) + acceleration (no 2-leg pullbacks).
    - **Scalps**: 30-60 pts, trim 50% into nodes (e.g., long 878 → trim 890/903/912).
    - **No-chase rule**: FOMO kills; wait for structure (e.g., no buy extension 400 pts off close).

- **Broader Market Correlation**:
  - Earnings-driven (SMCI beat → chips bid: Nvidia +3%, AMD +5%; banks JP Morgan +5%).
  - MAG7 rotation: Google/Meta weak, Nvidia/Tesla strong. ES gamma @695, QQQ gap fill 1950s unlikely.
  - VIX crush (false break 18 → 15.50s) + DIX rally = upside bias unless lose bid.

- **Math/Stats**: No explicit formulas, but implied vol profile (TPO/volume at price), delta (aggressive/passive vol diff), probability (67% new high → test low same day, context-dependent).

## 3. Development Tips & Best Practices
- **Coding for Algos**:
  - **Volume Profile Impl**: Anchor to sessions (e.g., NY 9:30-16:00). Python: Use `mplfinance` or custom POC/VAH/VAL calc (70% volume range). Detect LVNs (low vol bins < threshold).
  - **Order Flow**: Cumulative Volume Delta (CVD) = ∫(bid vol - ask vol). Outlier delta: Z-score >2σ. Track absorption (vol spikes w/o price move).
  - **Key Level Detection**: Multi-TF S/R (weekly/daily/IB). EMAs: `talib.EMA(close, 20/50)`. Traps: Volume spikes + reversal (e.g., >avg vol + wick > ATR).
  - **Entry/Exit Logic**: Long if price > POC & delta >0 & reclaim flow zone. Stops: Tight (5-10 pts initial, trail to VAH). Scale out: 50% at R:R 1:1, trail rest.

- **Best Practices**:
  - **Pre-Mkt Prep**: Mark weekly/daily profiles, 2-3 dip zones. Mental checklist: Size proper, no chase, breath work.
  - **Risk Mgmt**: Aggressive stops in low momentum (e.g., lose base → cut). Position size: ATR-based (e.g., 2-3 micros/50k acct for 20-pt stops).
  - **Pitfalls**: Chasing extension (400 pts off close), trading mid-range/no base, ignoring rotation (D-shape = fade extremes). Oversizing → blowouts.
  - **Optimization**: Backtest dips to VAL in uptrends (winrate ~60% per session). Avoid music/FOMO; patience > volume.

## 4. Tools & Technologies
- **Platforms**: **NinjaTrader** (primary: Order Flow Vol Profile, anchored VWAP 9:30, EMAs, custom trading hours 9:30-16:00).
- **Visualizers**: **Bookmap** (default settings; L2 heat/liquidity). Flow Zone Pro (custom indicator: flow zones, NY VWAP, IB).
- **Data/APIs**: Futures data (likely Rithmic/CQG via NT). No specific APIs; repl in Python: `yfinance`/`ccxt` for ES/NQ, `orderflow` libs (e.g., `pyorderflow`).
- **Libs for Python Algo**:
  | Purpose | Libraries |
  |---------|-----------|
  | Vol Profile/POC | `pandas`, `numpy`, `matplotlib` (bin vol), `volprofile` pkg |
  | TA (EMAs/BB) | `ta-lib`, `pandas_ta` |
  | Order Flow/Delta | `py-market-profile`, custom tick data parser |
  | Backtest | `backtrader`, `vectorbt`, `zipline` |
- **Environments**: NT for live; TradingView/Ninja for charts. No code snippets; manual DOM/tape reading emphasized.

## 5. Actionable Insights
- **Impl Steps**:
  1. Compute session profiles (Sun open/9:30-16:00): POC/VAH/VAL/LVNs.
  2. Scan for dips: Price test VAL/LVN + positive delta + reclaim EMA/flow zone → long.
  3. Entry: Limit at base (e.g., 878s), stop 10 pts below, targets: POC (TP1), VAH (TP2), PDH (runner).
  4. Config: ATR filter (>20 pts/day), R:R >1:2, max 3 trades/day.
- **Parameters**:
  - Delta threshold: >100-lot outlier.
  - Base confirm: 2-min close above level + vol >1.5x avg.
  - Trim: 50% at 1:1 RR.
- **Testing**: Replay NT sessions; backtest 100 days (focus rotation bias). Validate: Winrate 55%+, PF >1.5. Live: Paper trade 1 wk.

## 6. Important Notes & Warnings
- **Risks**: **Rotation traps** (messy liquidity → whipsaws); no momentum = sit out. Oversize/chase = account blow (e.g., 111-pt range nukes minis).
- **Limitations**: Manual tape reading (algos lag L2); Bookmap "shows inside candles" but no settings needed. Profiles "messy" in thin mkt.
- **Edge Cases**: False breaks (e.g., under VAL → instant reclaim); earnings gaps (avoid pre-news); EOD drawdown (Lucid/Topstep auto-fail if breach min).
- **Caveats**: Bullish overnight but "mess" → no FOMO. Mental health: Size down if unfit. "Market here tomorrow" → discipline > greed. No adult/offensive restrictions applied.