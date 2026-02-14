# 14 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 27].en

*Summary generated from transcript*

---

# NQ Futures Live Trading Session Summary: "14 🔴 LIVE DAY TRADING Nasdaq Futures Scalping ｜ NQ Order Flow + Price Action [Jan 27]"

## 1. Overview
Live scalping session on NQ futures (Nasdaq E-mini futures) starting pre-market (~9:15 ET), covering top-down analysis from daily to 1min/5min charts, order flow via footprint/Bookmap, and live execution into lunch (~12:00 ET). Trader (Alex) identifies bullish continuation after reclaiming prior naked POC at **25890**, targets stops clustered from Nov 5 gap (up to **26150**). Key trade: Long entry ~**25940** after sellers trapped below **25940** (40s level), scaling out at TP1 (**26100**, ~160pts), with runners stopped ~**25935**. Session emphasizes pro-trend dips into demand (absorption/trapped sellers), avoiding counter-trend shorts. Broader context: MAG7 rotation pre-earnings, healthcare weakness dragging ES/SPY, QQQ gap fill watch at **631-632**. Total viewer trades reported: Multiple 100-200pt wins; trader's P&L: ~1K (one trade).

## 2. Key Concepts & Technical Details
- **Multi-Timeframe Top-Down Analysis**:
  - **Daily**: Gap down/close highs, stops from Nov 5 (**~26100-26150** cluster, 14+ levels hunted after 3-month seller exhaustion). Upper Bollinger Band (20-period, 2SD) curling up; 5DMA crossing 20DMA bullish channel setup. QQQ gap fill **631.63-632** (Nov 5 after-hours cash gap). Fail-break risk if gaps filled without hold.
  - **Hourly/Weekly Profiles**: Reclaim prior week VAH/POC (**25890** naked POC confluence). Developing week profile thick **25865-25915** (demand). Pullback to prior day VAH/POC held overnight/Asia.
  - **5min/1min Execution**: Double bottom reclaim Asia session, London sideways → NY open squeeze. Imbalances (sell-side **25993-25996**) as targets.

- **Trading Strategies & Techniques**:
  - **Dip-Buy Pro-Trend Longs**: Enter on 1st/2nd leg pullbacks to discount (prior VAH/POC/890s), confirm absorption (buyers step up, delta flip positive, sellers trapped via footprint delta divergence). E.g., long **25940** trigger after aggressive sell delta under **25940** absorbed, sellers stuck (no follow-through low).
  - **Breakout/Retest**: Post-reclaim **25890**, wait backtest for continuation. Avoid longs at highs (premium, no location/momentum confluence).
  - **Counter-Trend Shorts (Avoided)**: Only if failed breakout (pop stops → retest fail → rotation). E.g., gray box reject (**26092**) → TP1 IB high (**26074**), TP2 gray box top, TP3 **26045**. Hardest setup; scale aggressively.
  - **Liquidity Hunts**: Run stops (swing shorts Nov-Dec), gaps (QQQ **632**, ES **5981**, NQ **25850**). Traps via spoofing (early sellers spoof 15-20s → exit tape).
  - **Order Flow Biases**: Passive sellers exhausted (3mo unload); favor longs on trapped aggressive sellers (negative delta → positive flip). Bias: Location (discount) + momentum > momentum alone.

- **Mathematical/Statistical Concepts**:
  - **Volume Profile**: Anchored 9:30ET (session), Sunday open (weekly). HVN (thick nodes: **25865-25915**) = magnets/support; LVN (thin: **26000-26046**) = acceleration zones. POC/VAH/VAL as pivots.
  - **Delta/Footprint**: Absorption = high sell volume (negative delta) + price hold (passive buy limits). Divergence: CVD no new high on price high → passive sell bias.
  - **Imbalances**: Unfinished auction areas (e.g., **25993-25996** sell-side) as targets.
  - **Measured Moves**: Fib extensions (161.8% prior swing) align stops (**26124-26145**). Bollinger (20/2): Upper band squeeze target.
  - **3-Drive Pattern**: Caution after 3 legs up (hourly/lower TF); prob. lower post-3rd drive.

- **Market Correlations**:
  - NQ leads (tech bias); ES/SPY lag (healthcare/UNH -20% earnings drag). MAG7 green (AAPL +1.5-2%, MSFT +0.7%, etc.); equal-weight MAG strong Jan.

## 3. Development Tips & Best Practices
- **Coding Tips for Python Algos**:
  - **Volume Profile Impl**: Use `mplfinance` + `pandas` for anchored VP (session: 9:30ET start; weekly: Sunday open). Compute POC (max volume price), VAH/VAL (70% volume tails). Threshold: Thick HVN (>2x avg volume).
  - **Order Flow Signals**: Simulate footprint delta via tick data (buy vol - sell vol). Entry: Negative delta spike + price > prior low (trap). Libs: `orderflow` or custom `numpy` cumdelta. Detect absorption: Delta divergence (price high, delta low).
  - **Entry/Exit Logic**: Long: Price in discount (below POC/VAH) + delta flip + hold (close > entry). Scale: TP1 50% at 1:1 RR, trail runners to BE. Short only post-fail (price < gray box + negative delta sustain).
  - **Multi-TF**: `talib` for Bollinger; HTF filter (daily reclaim POC → LTF entries).

- **Best Practices**:
  - Pre-market: Map stops/gaps (Nov 5 cluster), sector check (Finviz: healthcare weak → ES lag).
  - Risk: Hard stops below VAL/prior low; scale out 80% low-hanging fruit (1st leg). Avoid counter-trend (3rd drive).
  - Pitfalls: Fade squeezes (pro-trend bias); buy highs (no location); ignore confluence (POC + delta + momentum).
  - Optimization: Backtest 1st/2nd leg dips (80% prob.); walk-forward on FOMC/earnings (no trades).

## 4. Tools & Technologies
- **Platforms/Indicators**:
  - **TradingView**: Anchored VP (9:30ET), Flow Zones (custom indicator: buy/sell arrows on delta/volume), standard Bollinger (20/2), footprint (delta only).
  - **Bookmap**: Heatmap for passive liquidity (horizontal lines: limits; bubbles: market orders; size/color = qty). Detect spoof (same size re-add lower).
  - **Apex Trader Funding**: Prop eval (code **FCT** 90% off); 10 passes reported in <10 days.
  - **Affordable Indicators**: Trade copier (multi-prop sync); Bookmap Global+ (futures data).

- **Data/APIs**: Tick-level for delta (CQG/Rithmic via prop). Free YouTube orderflow (delayed Bookmap). Newsletter (free: levels/earnings).

- **Environments**: 1min/5min primary; TPO optional (single prints = fast moves).

## 5. Actionable Insights
- **Specific Strategy Steps**:
  1. HTF Bias: Daily reclaim **25890** POC → bullish (stops **26100-150**).
  2. LTF Setup: Dip to VAH/POC (**25890-920**) or flow zones; confirm footprint (sell delta trapped, flip +ve).
  3. Entry: Break prior low hold (e.g., **25940** delta flip). Size: 1-2% risk/stop below low (~5-10pts).
  4. Targets: TP1 IB high/1:1 (~**26100**); TP2 gray box (**26124**); TP3 stops (**26145**). Trail runners.
  5. Config: VP rows=100/ticks-per-row=2; delta threshold ±500; RR 1:2+.

- **Testing/Validation**:
  - Backtest: 2023-2024 NQ 1min; entry on POC touch + delta >0; winrate ~65% dips, Sharpe >1.5.
  - Live: Price alerts gaps/stops; sector scan (Finviz pre-open).
  - Params: Bollinger period=20, std=2; VP value area=70%.

## 6. Important Notes & Warnings
- **Risk Considerations**: Pro-trend only (counter-trend <50% prob., scale aggressively). FOMC (97% no-cut, Wed): No trades. Earnings (MAG7 Thu): Volatility spikes.
- **Limitations/Caveats**: Choppy post-low fruit (range ~**26092-26062**); 3-drive exhaustion. Sector drag (healthcare/ES lag). No breakdown until <**25890**.
- **Edge Cases**: Failed VIX reclaim PDL (**16.25**) → risk-off flush. Spoof early (sellers exit tape). Prop: 3-bans = wait 3mo; use copier ethically. Always "pay yourself" (80% TP early).