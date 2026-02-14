# 6 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Feb 06].en

*Summary generated from transcript*

---

# NQ Futures Live Scalping Session Summary: Feb 06

## 1. Overview
Live day trading session on NQ (Nasdaq Futures) focusing on scalping using **order flow + price action**. Session starts pre-open with daily/hourly/weekly analysis after a sharp drop to the **200-day MA (Mr. 200 Day)** (~24,000), first visit in 9 months. Objective complete: failed breakout from prior week highs, trapped volume left behind, big downside move achieved. Expect **relief rally in waves** (not straight down), liquidity build-out, range rotation (D-shape profile). Main bias: **bearish trend with pullback/relief longs**; avoid heavy sizing on Friday after volatile week. Live trades: 2-3 longs on trapped shorts at lows (100-180pt squeezes), 1 short in rotation (20pts). Choppy range day post-lunch; emphasized patience in rotation vs. expansion.

Key price levels: 
- Support: 24,000 (200-day), 24,530s (PD POC/VAL), 24,640s-700s (nodes).
- Resistance: 24,780s (PD VAH), 24,800s, 24,910s, 24,963s (weekly node), 25,000, 25,040s, 25,162s (weekly POC).
- Range: ~300pts high-low, rotational between gray boxes (high-volume nodes).

## 2. Key Concepts & Technical Details
- **Volume Profile & Nodes**:
  - **Developing weekly profile** (from Sunday open): Thin above/below thick nodes; no acceptance below low-volume areas. PC shifted lower (~25,162).
  - **PD/Previous levels**: VAH (24,780s), POC (24,650s), VAL (24,530s); reclaim VAH = bullish relief.
  - **Gray boxes**: High-volume nodes (drawn manually); trade **level-to-level** (gray-to-gray). Edge of clusters = key (e.g., 24,800s, 24,740s).
  - **Trapped volume bias**: Shorts trapped at lows (14s, 530s) → squeeze long; buyers trapped at highs (944s+) → short. Failed breakout leaves trapped longs above 26,000.

- **Order Flow & Biases**:
  - **Delta/Imbalances**: Positive delta = aggressive buying (bullish); negative = selling pressure. Watch bubbles (>25-50 lots) for trapped players (e.g., 700lot buyer at 24,980s, spoofers at 25,030s).
  - **Spoofing/Traps**: Large lots flash/pull (e.g., 700lot seller at 25k spoofed); trap shorts in gaps/lows for squeezes (e.g., morning trap at PD gap → 180pt rip).
  - **Auction Theory**: Market pairs aggressive (market orders) vs. passive (limit orders). Stops hunted for liquidity (e.g., hourly stops at 24,960s). Rotation = D-shape (flat POC, poor highs/lows); expansion = trend.
  - **3 Drives**: Avoid adding on 3rd drive (overextended); backside fade only.
  - **Measured Moves**: Hourly bull flag → 24,950s target; port-a → 25,040s.
  - **Biases**: Main trend down (relief only); ES/QQQ/SPY divergence (ES stronger, tech weak); VIX basing ~20s (fear low → potential spike).

- **Strategies/Techniques**:
  - **Relief Longs**: Trap shorts at lows/gaps (e.g., PD VAL reclaim → squeeze to VAH/nodes). Trim into gray boxes/resistance.
  - **Shorts**: Backside only (e.g., 3-drive failure at highs, trapped buyers). Fade into trapped longs (944s+).
  - **Scalps**: 20-40pts in rotation; 100+pts in squeezes. No trade between zones/thin areas.
  - **Multi-TF**: Daily (200-day target hit), hourly (stops run), 1min/footprint for entry (delta shift).
  - **No-Go Zones**: Thin profiles, between nodes; front-run setups (wait for trap confirmation).

- **Math/Stats**: No explicit formulas; implicit in VP (POC = mode volume), Bollinger Bands (2-3sigma extension), std dev extremes (~3sigma low at 200-day).

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algos**:
  - **Volume Profile**: Use `pandas` + `numpy` to bin volume by price (TPO/POC calc); anchor to sessions (Sunday open for weekly).
  - **Order Flow**: Simulate delta/imbalances with tick data (buy/sell volume diff); bubble size = abs(delta) > threshold (25-50 lots).
  - **Gray Boxes/Nodes**: Cluster high-volume bins (e.g., k-means or fixed-width); detect traps via sudden delta flips (>100lot shifts).
  - **Trap Detection**: Monitor cumulative delta divergence from price; long on negative delta exhaustion at lows.
  - **Entry/Exit**: Long on reclaim + delta flip; TP at next node (volume-weighted); SL below low-volume node.

- **Best Practices**:
  - **Level-to-Level**: Trade only zones 1-2-3 (high-volume); ignore thin areas.
  - **Sizing/Trimming**: Scale in on confirmation; trim 50-70% at TPs (e.g., VAH/nodes); runners <20-30%.
  - **Patience**: Wait for traps (no front-side); 3-drives = reduce size.
  - **Pitfalls**: Overtrading rotation (BC setups); ignoring HTF trend (relief ≠ reversal); no hard stops (use structure).
  - **Optimization**: Backtest VP nodes (winrate on reclaim); optimize delta threshold (ROC on flips); paper trade rotation vs. expansion.

## 4. Tools & Technologies
- **Platforms**: NinjaTrader (primary; City footprint via Twin Peaks provider), TradingView (VP/anchored VP free).
- **Order Flow**: Bookmap (tick-by-tick, heatmaps, spoof detection); Footprint charts (delta bubbles).
- **Libraries/Frameworks**: No code mentioned; for Python: `numpy/pandas` (VP), `mplfinance` (plots), `zipline/backtrader` (backtest), `cqg/ibapi` for live data.
- **Data Sources/APIs**: CME data (NT8), Rithmic (bookmap); free anchored VP on TV/NT.
- **Other**: Flowzone Pro/Momos (custom indicators, Discord access via course).

## 5. Actionable Insights
- **Implementation Steps**:
  1. Anchor VP: Daily (200-day), weekly (Sunday), PD (9:30-16:00).
  2. Mark gray boxes: High-volume clusters (>avg vol).
  3. Monitor book: Delta >|50lots| = alert; trap if price rejects.
  4. Entry: Reclaim node + delta flip (long); 3-drive high fail (short).
  5. Params: SL = low-volume node below (~15-30pts); TP1=next node (50%), TP2=imbalance (30%), runners=20%.
  6. Test: Replay session (NT Market Replay); validate on ES/QQQ correlation.

- **Config**: NT footprint (City/Twin Peaks); Bookmap Global CME; VP rows=24-48hr sessions.
- **Validation**: Forward-test rotation (D-shape <50% winrate, high RR); live paper on traps.

## 6. Important Notes & Warnings
- **Risks**: **Main trend down** – relief only (no continuation longs); Friday options burn premiums → traps/squeezes. Size small post-big moves.
- **Limitations**: Rotation days low-edge (scalp 20-40pts); spoofing common (700lot fakes). Data glitches (TV/CME).
- **Caveats/Edge Cases**: Traps at round numbers (25k); news (consumer sentiment/Fed); thin overnight → gaps. Avoid shorts at 200-day. Over-reliance on HTF ignores intraday liquidity build.
- **General**: Not financial advice; use hard stops; mental health – screens off weekends. Newsletter free for bias/levels.