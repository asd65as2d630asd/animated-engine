# Quick Reference Guide

## Signal Recognition

### SHORT Signal (Bearish)
```
Visual: RED label with "SHORT" + timeframe
Setup: 
  ├─ Previous bar: High > Swing High, Close < Swing High
  ├─ Current bar: Close < Open (bearish candle)
  └─ Target: Previous swing low (dashed line)
```

### LONG Signal (Bullish)
```
Visual: GREEN label with "LONG" + timeframe
Setup:
  ├─ Previous bar: Low < Swing Low, Close > Swing Low
  ├─ Current bar: Close > Open (bullish candle)
  └─ Target: Previous swing high (dashed line)
```

## Quick Setup

### Installation (30 seconds)
1. TradingView → Pine Editor (Alt+E)
2. New indicator → Paste code → Save
3. Add to Chart

### Basic Configuration
```
Default Settings (Recommended for beginners):
├─ Timeframe 1: 3 minutes
├─ Timeframe 2: 5 minutes
├─ Timeframe 3: 15 minutes
└─ Swing Lookback: 5
```

### Alert Setup (1 minute)
1. Click "⋯" on indicator → Add Alert
2. Condition: "Any alert() function call"
3. Options: "Once Per Bar Close"
4. Create

## Settings at a Glance

| Setting | What it Does | Adjust When |
|---------|--------------|-------------|
| **Swing Lookback** | How far back to find swing highs/lows | Too many signals: Increase (7-10)<br>Too few signals: Decrease (3-4) |
| **Timeframe 1/2/3** | Which timeframes to monitor | Match your trading style:<br>Scalping: 1m, 3m, 5m<br>Intraday: 5m, 15m, 30m<br>Swing: 15m, 1H, 4H |
| **Show TF Signals** | Toggle each timeframe on/off | Focus on one timeframe when learning |
| **Show Target Lines** | Display target levels | Turn off to reduce clutter |
| **Enable Alerts** | Master alert toggle | Turn off during optimization |

## Reading the Chart

### On-Chart Elements
```
┌─────────────────────────────────────┐
│  [Table: TF | Signal | Target]      │ ← Info table (top-right)
│                                     │
│              ▼ SHORT                 │ ← RED label (short signal)
│           ─────────────────         │ ← Dashed target line
│                                     │
│                                     │
│           ─────────────────         │ ← Dashed target line
│              ▲ LONG                  │ ← GREEN label (long signal)
│                                     │
└─────────────────────────────────────┘
     Background tint shows active signal
```

### Label Opacity
- **Solid color**: Timeframe 1 signal
- **30% transparent**: Timeframe 2 signal
- **60% transparent**: Timeframe 3 signal

## Common Workflows

### Workflow 1: Active Trading
```
1. Open chart with indicator
2. Set up alerts (if not done)
3. Wait for alert notification
4. Open chart to verify setup visually
5. Check context (trend, key levels)
6. Enter trade at current price (close of rejection candle)
7. Set target at marked level
8. Set stop beyond sweep high/low
```

### Workflow 2: Scanning Multiple Symbols
```
1. Create TradingView watchlist (EUR/USD, Gold, BTC, etc.)
2. Add indicator to each symbol
3. Enable alerts for all
4. Wait for notifications to tell you which symbol has setup
5. Focus on the symbol that alerted
```

### Workflow 3: Multi-Timeframe Confluence
```
1. Wait for signal on TF1 (fastest timeframe)
2. Check info table: Are TF2 or TF3 also signaling?
3. If 2+ timeframes align: Higher probability trade
4. If only 1 timeframe: More cautious or skip
```

## Interpretation Guide

### Info Table
| Timeframe | Signal | Target | Meaning |
|-----------|--------|--------|---------|
| 3 | SHORT | 1.0935 | 3-min TF has active SHORT signal, target at 1.0935 |
| 5 | - | - | 5-min TF has no signal |
| 15 | LONG | 1.0960 | 15-min TF has active LONG signal, target at 1.0960 |

**Conflicting Signals:** If one TF says SHORT and another says LONG, this is normal - different timeframes have different swing levels. Trade your preferred timeframe or wait for confluence.

## Troubleshooting (30-Second Fixes)

| Problem | Instant Fix |
|---------|-------------|
| No signals appearing | Lower swing lookback to 3 |
| Too many signals | Raise swing lookback to 10 |
| Signals too late | Use faster timeframes (1m, 3m) |
| Targets too far | Lower swing lookback |
| Targets too close | Raise swing lookback |
| Alert not firing | Check: Alerts enabled in settings? |
| Can't see labels | Check: Show TF signals enabled? |

## Keyboard Shortcuts (TradingView)

| Action | Shortcut |
|--------|----------|
| Open Pine Editor | Alt + E |
| Add indicator | / then type name |
| Settings | Click gear icon on indicator name |
| Alert | Alt + A |
| Replay mode | Alt + H |
| Screenshot | Alt + S |

## Strategy Cheat Sheet

### What Makes a Valid Setup?

**SHORT Setup Checklist:**
- [ ] Previous bar high ABOVE last swing high (sweep)
- [ ] Previous bar close BELOW last swing high (no close above)
- [ ] Current bar is bearish (close < open)
- [ ] There is a clear previous swing low (target exists)

**LONG Setup Checklist:**
- [ ] Previous bar low BELOW last swing low (sweep)
- [ ] Previous bar close ABOVE last swing low (no close below)
- [ ] Current bar is bullish (close > open)
- [ ] There is a clear previous swing high (target exists)

### When to Take the Trade

**Take if:**
- ✅ Setup is textbook (all checklist items)
- ✅ Signal aligns with higher timeframe trend
- ✅ Not in middle of news event
- ✅ Risk/reward is at least 1:1.5
- ✅ Key level nearby supports the direction

**Skip if:**
- ❌ In middle of major news (NFP, FOMC, etc.)
- ❌ Against strong trend
- ❌ Target is too close (less than 1:1 R:R)
- ❌ Multiple conflicting signals
- ❌ Market about to close (forex Friday afternoon)

## Risk Management Quick Rules

### Position Sizing
```
Risk per trade: 1-2% of account
Stop loss: Beyond sweep high/low (add buffer)
Target: Marked by indicator

Example:
  Account: $10,000
  Risk: 1% = $100
  Entry: 1.0950
  Stop: 1.0965 (15 pips above sweep high)
  Target: 1.0935 (marked by indicator)
  
  Position size = $100 / 15 pips = $6.67 per pip
```

### Stop Loss Placement
- **SHORT**: Stop 5-10 pips/points above sweep high
- **LONG**: Stop 5-10 pips/points below sweep low
- Adjust based on symbol volatility (ATR)

### Profit Taking
- **Conservative**: Full exit at target
- **Aggressive**: Hold for next major level beyond target
- **Balanced**: 50% at target, 50% trail stop

## Symbol-Specific Quick Settings

### Forex (EUR/USD, GBP/USD, etc.)
```
Chart: 1-minute
TF1: 3m, TF2: 5m, TF3: 15m
Swing Lookback: 5
Best Time: London/NY session
```

### Gold (XAUUSD)
```
Chart: 5-minute
TF1: 5m, TF2: 15m, TF3: 30m
Swing Lookback: 7
Best Time: London open, NY open
```

### Bitcoin (BTCUSD)
```
Chart: 15-minute
TF1: 15m, TF2: 30m, TF3: 1H
Swing Lookback: 8
Best Time: 24/7 (avoid low volume weekends)
```

### Stock Indices (ES, NQ)
```
Chart: 5-minute
TF1: 5m, TF2: 15m, TF3: 30m
Swing Lookback: 5
Best Time: Market open (9:30-11am ET), Close (3-4pm ET)
```

## Performance Tracking (Simple)

### Daily Log (2 minutes per trade)
```
Date: _________
Symbol: _________
Timeframe: _________
Direction: SHORT / LONG
Entry: _________
Target: _________
Stop: _________
Result: HIT / STOPPED / BREAKEVEN
Notes: _________________________________
```

### Weekly Review (10 minutes)
```
Total Signals: _____
Trades Taken: _____
Winners: _____
Losers: _____
Win Rate: _____%
Best Setup: _________________________________
Worst Setup: _________________________________
Adjustment for Next Week: _________________________________
```

## One-Page Setup Summary

```
═══════════════════════════════════════════════════
   NO CLOSE SWEEP + REJECTION - SETUP SUMMARY
═══════════════════════════════════════════════════

1. INSTALL INDICATOR
   └─ TradingView → Pine Editor → Paste code → Save

2. CONFIGURE (Start with defaults)
   └─ TF: 3m, 5m, 15m | Lookback: 5

3. SET UP ALERTS
   └─ Add Alert → "Any alert()" → Once per bar close

4. WAIT FOR SIGNAL
   └─ RED label = SHORT | GREEN label = LONG

5. VERIFY SETUP
   └─ Check: Wick sweeps level, close stays inside

6. ENTER TRADE
   └─ Entry: Current close
   └─ Target: Marked level
   └─ Stop: Beyond sweep high/low

7. MANAGE TRADE
   └─ Let it hit target or stop
   └─ No micromanaging

8. LOG RESULT
   └─ Track wins/losses

9. REVIEW & OPTIMIZE
   └─ Weekly: Adjust settings if needed

10. REPEAT
    └─ Consistency is key

═══════════════════════════════════════════════════
```

## FAQ Lightning Round

**Q: Does it repaint?**
A: No. Signals are final on bar close.

**Q: Works on all symbols?**
A: Yes. Forex, commodities, crypto, stocks, indices.

**Q: Best timeframe?**
A: Depends on trading style. Start with 5m, 15m, 30m.

**Q: How many trades per day?**
A: Varies. 5-15 signals across all timeframes typically.

**Q: Need other indicators?**
A: No, but combining with trend indicator is recommended.

**Q: Stop loss required?**
A: Yes, always. Place beyond sweep level.

**Q: Can I use on higher timeframes?**
A: Yes. Works on daily, weekly, monthly.

**Q: Mobile alerts?**
A: Yes, if TradingView mobile app is configured.

**Q: Exact entry price?**
A: Close of rejection candle (marked by label).

**Q: What if target not reached?**
A: Use stop loss. Not all trades hit target.

## Print This Card

```
┌─────────────────────────────────────────────┐
│         TRADE EXECUTION CHECKLIST           │
├─────────────────────────────────────────────┤
│ SIGNAL APPEARS                              │
│  ├─ [ ] Label shows direction + timeframe  │
│  └─ [ ] Target line is visible             │
│                                             │
│ VERIFY SETUP                                │
│  ├─ [ ] Previous bar wicked beyond level   │
│  ├─ [ ] Previous bar closed back inside    │
│  ├─ [ ] Current bar is bearish/bullish     │
│  └─ [ ] Context supports direction         │
│                                             │
│ RISK MANAGEMENT                             │
│  ├─ [ ] Position size = 1-2% risk          │
│  ├─ [ ] Stop placed beyond sweep           │
│  ├─ [ ] Target at marked level             │
│  └─ [ ] Risk:Reward > 1:1.5                │
│                                             │
│ EXECUTE                                     │
│  ├─ [ ] Enter at current close             │
│  ├─ [ ] Set stop loss order                │
│  ├─ [ ] Set target order                   │
│  └─ [ ] Log trade in journal               │
│                                             │
│ MANAGE                                      │
│  ├─ [ ] Don't move stop closer             │
│  ├─ [ ] Don't exit early                   │
│  ├─ [ ] Let system work                    │
│  └─ [ ] Record outcome                     │
└─────────────────────────────────────────────┘
```

## Support & Resources

- **Pine Script Documentation**: [TradingView Pine Script Reference](https://www.tradingview.com/pine-script-reference/v5/)
- **Indicator Files**: `/pine-scripts/` directory
  - `no_close_sweep_rejection.pine` - Main indicator
  - `README.md` - Full documentation
  - `TESTING_GUIDE.md` - Comprehensive testing instructions
  - `QUICK_REFERENCE.md` - This file

---

**Remember:** This is a tool, not a magic system. Success comes from proper testing, risk management, and disciplined execution.
