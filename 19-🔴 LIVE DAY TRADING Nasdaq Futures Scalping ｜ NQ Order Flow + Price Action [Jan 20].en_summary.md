# 19 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 20].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: "19 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 20]"

## 1. Overview
Live scalping session on **NQ Futures** (Nasdaq E-mini Futures) using **order flow + price action**. Market gapped down from weekend geopolitical tensions (Trump tariffs on Europe, Greenland threats), leaving a **4-week balance range** (high-volume node ~25,650s). Session analyzes multi-timeframe structure (weekly/daily/5m/1m), cross-assets (ES, QQQ, MAG7 stocks, VIX, Treasuries, DIX), and executes **2 short scalps**:
- **Trade 1**: Early fade from 25,300-320s (opening drive) to VWAP/opening print (~100 points profit).
- **Trade 2**: IB high rejection (400s) to VWAP/POC (~50-150 points targeted, covered into key levels).
Overall: **Short-biased rotational day** in discount (no acceptance below weekly value), building D-shaped profile. Heavy chop post-lunch due to relentless institutional bids; bias for deeper downside if structure breaks (e.g., lose 25,170s).

## 2. Key Concepts & Technical Details
- **Trading Strategies/Techniques**:
  - **Fade trapped liquidity**: Short pops into resistance (e.g., previous day VAH 25,380s, weekly VAL 25,750s, IB highs) where buyers get stuck (e.g., 25,300s, 400s). Target VWAP/POC/VAL.
  - **Pro-trend scalping**: Short momentum bias from discount (deep discount post-gap, trapped buyers above 25,700s balance). Avoid shorts near LOD without rejection.
  - **Rotational trading**: Trade edges of value areas (e.g., current day VA low/high, previous day POC 25,325-380). Ignore mid-range (e.g., 25,275-340).
  - **Order flow reading**: Tape aggression (passive sellers at 360s/400s/75s, relentless bids at 60s/70s absorbing sells). Look for absorption (no follow-through) vs. snaps (e.g., under 25,170 → 100pt drive).
  - **IB/VWAP plays**: Fade IB highs to VWAP (e.g., Tyson trade). Cover into POC/VWAP.
  - **Cross-asset confirmation**: ES pivot 5,890s (NY open/VWAP), QQQ 50-day/50% gap retrace (~145-616), MAG7 gaps (AAPL/Amazon sells), VIX gaps (19.24-20.75, watch 19.25/21.80 breakout), Treasuries breakout signaling weakness.

- **Technical Implementations (Algo-Relevant)**:
  - **Volume Profile**: Anchored to 9:30 open (width 20%, right placement, ticks/row=2, row size=2). Identify naked POC (untested ~25,325), low-volume nodes (LVNs: 24,800s target), value areas (current week 25,250-750, previous day VAL 25,750).
  - **Pivots/Structure**: Look left for edges (Dec 15th low ~25,170-275), over/unders (25,300). Rejection → 100pt drives; acceptance → rotation.
  - **MAs/Bands**: 5/20/50/200-day MAs (lower volume node ~25,650s), contracting daily lower Bollinger Band (target below for weakness).
  - **Gaps/Trapped**: Gapped below balance (trapped 1-4 week buyers above); fill targets 24,800s/200-day.
  - **Biases/Order Flow Insights**: Momentum short (Asia sideways → London attack); ideal shorts at highs (not LOD). Hourly trend down; avoid deep discount shorts (poor structure). VIX grind-up unsustainable (gap to 21s → market weakness).

- **Mathematical/Statistical Concepts**:
  - **Acceptance/Rejection**: No acceptance inside prior value → bias continuation (e.g., reject PD VAL twice → downside).
  - **Delta/Outliers**: Buy-side delta trapped above IB highs (e.g., 400s delta caught → flush).
  - **Projections**: Measure gaps (50% retrace on QQQ), Bollinger hugs/expansions (daily lower band → wait for crosses).
  - No explicit stats/code, but implies backtesting trapped liquidity fades (e.g., look above/fail → lower).

## 3. Development Tips & Best Practices
- **Coding Tips for Python**:
  - Implement **anchored VP** (e.g., `marketprofile` lib or custom TPO/volume bins anchored to 9:30 ET).
  - VWAP calc: Session VWAP (NY/24h/daily) via cumulative (price*volume)/volume.
  - Order flow sim: Cumulative delta (buy-sell volume diff), tape aggression (large lot thresholds, e.g., 100-lot bids).
  - Alerts: Price levels (e.g., 25,750 VAL rejection), VIX breaks (19.25).

- **Best Practices**:
  - **Patience**: Wait for 2-3 leg builds/trapped confirmation (e.g., IB look above/fail). Avoid mid-value (D-shape rotations).
  - **Position Management**: Size on swings/ATR (risk other side of node). Scale out: TP1 VWAP, TP2 POC, runners on snaps (cover majority early).
  - **Bias Confirmation**: Multi-TF (hourly downtrend + tape). Fade only with structure (not LOD).
  - **Avoid Pitfalls**: No chasing tops/bottoms; don't short deep discount (trapped buyers above). Oversize kills in volatility spikes (50pt/1m candles).
  - **Optimization**: Test protrend fades (short bias post-gap). Filter chop (e.g., ATR threshold >20pts). Backtest LVN breaks (e.g., 25,170 → targets).

## 4. Tools & Technologies
- **Platforms**:
  - **NinjaTrader**: Primary (execution, levels/VWAP; glitches noted—fix manually).
  - **TradingView**: Secondary charts (QQQ/ETFs/VIX).
- **Indicators/Libraries**:
  - **Flow Zones** (custom, algo-translate: VP-based supply/demand zones).
  - **Anchored Volume Profile** (930 open; Python: `mplfinance` or `volprofile`).
  - VWAP (24h/NY/daily; `ta` lib: `vwap`).
  - Ribbons: EMAs (13/21/34/45/72/89; `pandas_ta`).
  - Order Flow: Tape/domestic (large lots, delta; sim with `orderflow` libs like `finmarketpy`).
- **APIs/Data**:
  - Futures data feeds (CQG/Rithmic for Ninja; prop firms like Apex/TPT).
  - Cross: Yahoo/Alpha Vantage for ETFs/MAG7/VIX.
- **Dev Env**: Python (pandas/numpy for VP, backtrader/Zipline for strat testing). No ML mentioned.

## 5. Actionable Insights
- **Specific Steps to Implement**:
  1. Anchor VP to 9:30; plot daily/weekly/prev-day VA/POC/LVN.
  2. Bias: Short if reject pivots (25,750/300-380/890 ES); confirm tape (absorption → fade).
  3. Entry: Post-trap (e.g., IB high delta >0 → short, stop above node).
  4. Targets: Tiered (VWAP/POC/VAL; runners to LVN/BB lower).
  5. Exit: Cover 70% into TPs; trail runners on snaps/under value.

- **Configuration/Parameters**:
  | Level | Type | Action |
  |-------|------|--------|
  | 25,750 | PD VAL/Weekly VAL | Rejection → short (100pt) |
  | 25,300-380 | PD POC | Cover/target |
  | 25,170-275 | Pivot/LVN | Acceptance under → deeper (24,800) |
  | 25,250s | Key Pivot | Hold → rotate up; lose → downside |
  | 400s/360s | IB Highs | Fade traps |
  | VIX 19.25/21.80 | Pivots | Break → short bias |

- **Testing/Validation**:
  - Backtest: Fade post-gap rotations (winrate on LVN breaks).
  - Forward test: Paper on prop (Apex/TPT); validate delta divergence.
  - Metrics: R:R 1:1.5+ (scalps), Sharpe >1.5 on protrend.

## 6. Important Notes & Warnings
- **Risk Considerations**: High volatility (50pt/1m spikes)—**no oversizing**. Choppy rotations (D-shape) trap algos; relentless bids (institutional 100+ lots at 60s) cause whipsaws.
- **Limitations/Caveats**: Poor structure near LOD (avoid shorts); rotational post-gap (needs 1-2 days for MAs/BBs to catch up). No straight downside without panic/VIX break.
- **Edge Cases**: Counter-trend squeezes (e.g., IB hold → 450s); news (earnings Thu/Fri, tariffs). **Warning**: Deep discount = trapped buyers above (25,700s); lose bid → "good night market." Manage runners aggressively—50pt givebacks common.