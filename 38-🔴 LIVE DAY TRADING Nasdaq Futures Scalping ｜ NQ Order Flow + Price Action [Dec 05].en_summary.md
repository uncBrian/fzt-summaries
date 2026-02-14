# 38 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Dec 05].en

*Summary generated from transcript*

---

# NQ Futures Live Scalping Session Summary: Dec 05

## 1. Overview
Live day trading session focused on scalping NQ Futures using **order flow + price action**. The trader analyzes a choppy, low-volume market in a multi-week balance range (~67500-69700), characterized by pre-market flushes, failed breakouts, and rotations driven by **options gamma levels** (SPY 80/82/85). No trades taken during stream due to "trappy" conditions, "no-man's land" pricing, and poor structure. Emphasis on caution (cautiously bullish bias), relative weakness vs SPY/ES, and waiting for confirmation. Session highlights cumulative delta clues (no aggressive selling), volume profile absorption, and MAG7 stock influences. Ends in frustration with options dealer dominance; no-trade day declared.

## 2. Key Concepts & Technical Details
- **Market Structure & Ranges**:
  - Weekly/monthly balance range: NQ 67500-69700 (100-90pt dance); no acceptance under 20500.
  - Daily/Intraday: Tight value areas (e.g., prior day VAL 560/VAH 620, POC tested/reclaimed); RTH gap unfilled above.
  - Higher timeframe: Hourly holding higher lows/pivots; channel tightening from pin high (key absorption level).
  - Failed breakouts: Multiple pokes above/below value rejected; Globex high (65757-830s target if reclaimed).
  - **Imbalances**: Sell-side gaps (e.g., 7720-715, 850-840, 720-700); poor PA with low volume drift higher.

- **Order Flow & Cumulative Delta (CVD)**:
  - **Bias Insight**: Higher highs/lows on delta despite price lower lows = **no aggressive selling**, only passive; absorption on flushes.
  - Divergences: Price higher high but delta lower = passive sellers; aggressive buying without price lift = hidden/passive sellers trapping buyers.
  - Tape reads: Pre-market flushes absorbed (delta recovers); no aggression until 500 break; strong buying at lows (e.g., 692/696/706 absorbed).

- **Volume Profile & Auction Theory**:
  - Profiles: Developing single prints/nuggets (thin areas risky); trapped volume at highs (e.g., 890/900 liquidity).
  - Key Levels: POC flips (814->higher), VAH/VAL retests; RBS (responsive buy/sell) zones (HTF RBS ~820s).
  - Rotation: Inside prior day value/IB; no reclaim = poor buy location.

- **Options Gamma & Biases**:
  - SPY gamma walls: Put walls (80/82/85 absorbing downside); call wall 85 (failed upside = no squeeze).
  - Positive gamma above 85/SPY = potential squeeze if base holds; market "only cares about options".
  - 0DTE dominance: Dealers hedging moves price edge-to-edge.

- **Correlations & External**:
  - NQ weak vs SPY/ES (failing breakouts); MAG7 mixed (Nvidia/Apple drags, Tesla squeeze).
  - VIX: 15.19/16 key (higher low = caution); divergences signal traps.
  - News: PCE in-line (no reaction); Trump tariffs chatter.

- **Strategies/Techniques**:
  - Scalps: Long pre-market reclaim PD POC/VA (e.g., bottom trap); short defend 69700/720s.
  - Traps: Pre-open flushes (4 days running); bear traps on delta highs.
  - No entries in "exuberant" drives without pullback/structure.

No mathematical models (e.g., no stats/vol calcs); discretionary via footprint/delta.

## 3. Development Tips & Best Practices
- **Coding for Algo Translation**:
  - **Delta/CVD Logic**: Track cumulative delta divergences (price HH vs delta LL = sell; compute session resets).
  - **Volume Profile**: Anchor VP (rows=1000); detect POC/VAH/VAL shifts, single prints, imbalances via unfinished auctions.
  - **Order Flow**: Footprint charts for absorption (strong bid/ask exhaustion); passive seller detection (aggressive buy + no lift).
  - **Gamma Integration**: Pull SPY gamma levels (call/put walls) as over/under filters; avoid trades opposing.

- **Best Practices**:
  - Wait for multi-TF alignment (HTF RBS + LTF delta confirm); no FOMO on low-volume drifts.
  - Risk: Stops = normal range size (~60pts); scale out at liquidity (e.g., TP1 833s, TP2 900s).
  - Pitfalls: Avoid "no-man's land" (outside value, no structure); Friday traps; buying highs/ selling lows without retest.
  - Optimization: Backtest low-vol squeezes (declining vol + updrift = reversal risk); filter by SPY gamma breaks.

- **Common Pitfalls**:
  - Forcing trades in chop (e.g., ignore ICT "power of 3" without delta); over-reliance on PA sans order flow.
  - Traps: Pre-market fakeouts; options pinning (e.g., SPY 85 defend).

## 4. Tools & Technologies
- **Platforms**: **NinjaTrader** (primary: footprint, CVD, anchored VP, order flow; complains of freezing).
- **Charts/Indicators**:
  - Volume Profile (anchored, session); Cumulative Delta; Imbalances; VWAP/POC.
  - Multi-symbol: SPY/ES/NQ correlation; MAG7 (AAPL/AMZN/GOOG/META/MSFT/NVDA/TSLA).
  - VIX, gamma exposure (not specified, but implied external tools).
- **Data/APIs**: CME data (via prop/broker); TradingView (pro + CME feed ~$8/mo for VP/levels).
- **Brokers/Props**: Apex/Topstep (payouts shown); AMP/TradeStation for futures; Thinkorswim/IBKR for stocks/options.
- **No Python/Code**: Discretionary; for algo: Use `ninjatrader-py` wrappers or `zipline`/`backtrader` for backtests; `py_vollib` for gamma.

## 5. Actionable Insights
- **Implementation Steps**:
  1. Fetch real-time CME NQ/SPY data; compute session CVD, VP (POC/VA 70%/POC).
  2. Gamma filter: Query SPY levels (80/82/85); long above put walls, short below call walls.
  3. Entry: Long reclaim PD VAH/POC + delta HH; short defend HTF supply + delta div.
  4. Params: Range 90-100pts; delta threshold > prior bar; imbalance >3 bars unfinished.
  5. Exit: Scale at liquidity (e.g., 833/900); stop at VA edge.

- **Testing/Validation**:
  - Backtest 2-week low-vol regimes; validate delta div + gamma predict traps (80%+ accuracy claimed).
  - Forward test: Paper on Ninja; monitor SPY corr (>0.9 threshold).
  - Config: VP rows=1000; CVD reset RTH open.

## 6. Important Notes & Warnings
- **Risks**: Low vol = thin book, fast flushes (200-500pt reversals possible); options pinning traps retail; Friday close wonky (0DTE expiry).
- **Limitations**: Discretionary bias (no trades); market "crooked" (hedge manipulation suspicions); ignore if no structure/alignment.
- **Caveats/Edges**: Choppy "dance" (IB rotations); pre-Xmas Santa rally risk (giveback Jan-Mar); no aggressive selling until 20500 break.
- **Edge Cases**: News (PCE/Trump) ignores techs; MAG drags (Nvidia PDC fail = weakness); VIX >16 + SPY <685 = flush. **Always hard stops; no revenge in traps.**