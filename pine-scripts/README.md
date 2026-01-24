# No Close Sweep + Rejection MTF Indicator

A TradingView Pine Script v5 indicator that detects the "no close sweep + rejection" trading strategy across multiple timeframes simultaneously.

## ⚠️ Version 2.0 - Critical Logic Fix

**This version contains a complete rewrite of the core detection logic to fix a fundamental flaw in the original implementation.**

### What Was Fixed
The original indicator had a fatal logic flaw: it tried to detect the no-close setup AND check for rejection on the same bar within a single function call. This prevented proper signal generation because the two-bar sequence could never complete.

### How It Works Now
The indicator now implements **proper bar-by-bar sequencing**:

1. **Bar N (Setup)**: Detects wick through swing level + close back → Sets pending flag
2. **Bar N+1 (Rejection)**: Checks for bearish/bullish candle + pending flag → Fires signal

This ensures signals only fire when a complete wick → rejection sequence occurs across two consecutive bars.

### Expected Behavior
- **Very few signals** (5-15 per 100 bars, not hundreds)
- Each signal follows a clear two-bar pattern
- Entry at close of rejection candle
- Target at original swing level that was wicked

📖 **For detailed technical explanation, see [`FIX_EXPLANATION.md`](FIX_EXPLANATION.md)**  
✅ **For testing procedures, see [`TESTING_CHECKLIST.md`](TESTING_CHECKLIST.md)**

---

## Strategy Overview

This indicator identifies high-probability reversal setups where price sweeps a key level (creating a liquidity grab) but fails to close beyond it, followed by a rejection candle in the opposite direction.

### SHORT Setup (Bearish)
1. **Sweep Phase**: Price wicks above the previous swing high (liquidity grab)
2. **No Close**: The candle closes below that swing high (rejection of higher prices)
3. **Confirmation**: Next candle is ANY bearish candle (close < open)
4. **Entry Signal**: Triggers on the close of the rejection bearish candle
5. **Target**: The original swing low that existed before the failed higher high

### LONG Setup (Bullish)
1. **Sweep Phase**: Price wicks below the previous swing low (liquidity grab)
2. **No Close**: The candle closes above that swing low (rejection of lower prices)
3. **Confirmation**: Next candle is ANY bullish candle (close > open)
4. **Entry Signal**: Triggers on the close of the rejection bullish candle
5. **Target**: The original swing high that existed before the failed lower low

## Features

### Multi-Timeframe Analysis
- **Simultaneous monitoring** of 3 timeframes (default: 3m, 5m, 15m)
- Each timeframe can be customized to any interval
- Visual differentiation between timeframe signals using opacity levels
- Real-time table showing active signals across all timeframes

### Universal Compatibility
- Works on **all tradeable symbols**: Forex (EUR/USD, AUD/USD, etc.), Commodities (Gold, Silver), Crypto (BTC, ETH), Stocks, Indices
- Automatically adapts to different price scales and tick sizes
- No symbol-specific configuration required

### Visual Indicators
- **Labels**: Clear "SHORT" or "LONG" labels with timeframe identification
- **Target Lines**: Dashed horizontal lines showing profit targets
- **Background Highlighting**: Subtle background color when signals are active
- **Info Table**: Top-right table displaying current signals and targets for all timeframes
- **Color Coding**: Customizable colors for shorts, longs, and targets

### Alert System
- Alerts trigger **only on candle close** (no false mid-candle alerts)
- Separate alerts for each timeframe
- Alert messages include:
  - Signal direction (SHORT/LONG)
  - Timeframe that triggered
  - Entry price level
  - Target price level
- Frequency: Once per bar close to avoid spam

## Installation

1. Open TradingView and navigate to the Pine Editor (bottom of screen)
2. Click "New" to create a new indicator
3. Delete the default code
4. Copy and paste the entire contents of `no_close_sweep_rejection.pine`
5. Click "Save" and name it "No Close Sweep + Rejection MTF"
6. Click "Add to Chart"

## Configuration

### Multi-Timeframe Settings
- **Timeframe 1/2/3**: Set the timeframes to monitor (default: 3, 5, 15 minutes)
  - Can use any valid timeframe: 1, 3, 5, 15, 30, 60, 240, D, W, M

### Strategy Settings
- **Swing High/Low Lookback**: Number of bars to use for swing detection (default: 5)
  - Lower values (2-3): More sensitive, catches smaller swings
  - Higher values (10-20): Less sensitive, focuses on major swings

### Display Settings
- **Show Timeframe 1/2/3 Signals**: Toggle visibility for each timeframe
- **Show Target Lines**: Enable/disable target level markers
- **Color Customization**: 
  - Short Signal Color (default: Red)
  - Long Signal Color (default: Green)
  - Target Line Color (default: Blue with transparency)

### Alert Settings
- **Enable Alerts**: Master toggle for all alerts

## How to Use

### Setting Up Alerts
1. Click the "⋯" menu on the indicator name in the chart
2. Select "Add Alert on no_close_sweep_rejection..."
3. In the alert dialog:
   - Condition: Leave as "Any alert() function call"
   - Options: Choose "Once Per Bar Close"
   - Actions: Enable notifications/email/webhook as needed
4. Click "Create"

### Reading the Signals

#### On-Chart Labels
- **RED labels**: SHORT signals (bearish setup)
- **GREEN labels**: LONG signals (bullish setup)
- Label text shows: Signal direction + Timeframe
- Opacity indicates timeframe (TF1=solid, TF2=30% transparent, TF3=60% transparent)

#### Target Lines
- **Dashed horizontal lines** extend from the signal bar
- Small label at line end shows target price
- Line remains for approximately 10 bars

#### Info Table (Top-Right)
- Shows real-time status of all timeframes
- Columns: Timeframe | Signal | Target
- Color-coded: Red (SHORT), Green (LONG), Gray (No signal)

### Trading the Signals

1. **Wait for Alert**: Alerts only fire on confirmed candle close
2. **Verify Context**: Check higher timeframes and overall trend
3. **Entry**: 
   - Enter immediately at the close of the rejection candle
   - Or wait for pullback/retest for better entry
4. **Target**: Aim for the marked target level (original swing high/low)
5. **Stop Loss**: Consider placing stop beyond the sweep high/low

## Strategy Logic Details

### Swing Detection Algorithm
The indicator uses a lookback period to identify swing highs and lows:
- **Swing High**: When the high of a candle is the highest within N bars on either side
- **Swing Low**: When the low of a candle is the lowest within N bars on either side
- These swings are stored and tracked for sweep detection

### Sweep Validation
- **For Shorts**: `high[1] > last_swing_high` AND `close[1] < last_swing_high`
- **For Longs**: `low[1] < last_swing_low` AND `close[1] > last_swing_low`

### Rejection Confirmation
- **For Shorts**: Current candle must be bearish (`close < open`)
- **For Longs**: Current candle must be bullish (`close > open`)
- ANY bearish/bullish candle qualifies (no minimum body size requirement)

### Target Assignment
- Tracks the relationship between swings
- When a swing high forms, remembers the previous swing low
- When a sweep+rejection occurs, uses that stored level as the target

## Testing Recommendations

### Forex Pairs
- EUR/USD, GBP/USD, AUD/USD (major pairs with good liquidity)
- Test during London/New York session overlap for best results

### Commodities
- Gold (XAUUSD), Silver (XAGUSD)
- Oil (USOIL, UKOIL)

### Crypto
- BTC/USD, ETH/USD (on exchanges with good data feeds)
- Use higher timeframes (5m, 15m, 1h) for less noise

### Testing Process
1. Apply indicator to your chosen symbol
2. Go back in time (use the replay feature or scroll left)
3. Verify that signals appear at valid setups:
   - Confirm the wick sweeps the level
   - Confirm the close stays on the correct side
   - Confirm the next candle is bearish/bullish
4. Check that targets align with previous swing levels
5. Test on different market conditions (trending, ranging, volatile)

## Troubleshooting

### No Signals Appearing
- **Check timeframe compatibility**: Make sure chart timeframe ≤ indicator timeframes
- **Adjust swing lookback**: Try different values (3-10) based on market volatility
- **Verify symbol data**: Ensure your data feed has complete historical data

### Too Many Signals
- **Increase swing lookback**: Higher values = fewer but higher quality swings
- **Filter by timeframe**: Disable faster timeframes, focus on 15m+ only
- **Combine with trend filter**: Only take shorts in downtrends, longs in uptrends

### Signals Not on Current Timeframe
- The indicator monitors OTHER timeframes, not your chart's current timeframe
- If your chart is on 1m, it shows when 3m/5m/15m setups occur
- To see setups on your current timeframe, set one of the TF inputs to match your chart

### Alert Not Firing
- Verify alerts are enabled in indicator settings
- Check TradingView alert limits (free accounts have restrictions)
- Ensure "Once Per Bar Close" is selected in alert settings

## Technical Notes

### Pine Script v5 Features Used
- `request.security()` for multi-timeframe data fetching
- `lookahead=barmerge.lookahead_off` to prevent repainting
- `alert.freq_once_per_bar_close` for clean alert timing
- `var` keyword for state persistence across bars
- Table API for real-time info display

### Performance
- Max labels: 500 (enough for extended historical display)
- Max lines: 500 (target lines auto-manage)
- Optimized for real-time scanning across 3 timeframes
- No repainting - signals are final once bar closes

### Repainting Behavior
**This indicator does NOT repaint**. Signals are confirmed on candle close and will not disappear or change on subsequent bars. The use of `lookahead_off` ensures historical accuracy.

## Version History

### v2.0 (Current) - PROPER SEQUENCING FIX
- **CRITICAL FIX**: Completely rewrote bar-by-bar logic to fix fundamental flaw
- **Problem Fixed**: Original code checked for no-close and rejection on same bar, preventing proper signal generation
- **New Logic**: Proper two-bar sequence - setup detection on bar N, rejection confirmation on bar N+1
- **Result**: Signals now fire correctly with proper wick → rejection sequence
- **Testing**: Added comprehensive testing checklist and fix explanation documentation
- Multi-timeframe support maintained (3 configurable timeframes)
- Visual signals with labels and target lines (unchanged)
- Alert system with detailed messages (unchanged)
- Info table for at-a-glance status (unchanged)
- Universal symbol compatibility (unchanged)

**See `FIX_EXPLANATION.md` for detailed technical explanation of the fix.**
**See `TESTING_CHECKLIST.md` for comprehensive testing procedures.**

### v1.0
- Initial release (had fundamental logic flaw - do not use)
- Multi-timeframe support (3 configurable timeframes)
- Visual signals with labels and target lines
- Alert system with detailed messages
- Info table for at-a-glance status
- Universal symbol compatibility

## Support & Customization

### Common Customizations

**Change default timeframes:**
```pine
tf1_input = input.timeframe("1", "Timeframe 1")  // 1-minute
tf2_input = input.timeframe("30", "Timeframe 2")  // 30-minute
tf3_input = input.timeframe("60", "Timeframe 3")  // 1-hour
```

**Adjust swing sensitivity:**
```pine
swing_lookback = input.int(10, "Swing High/Low Lookback", minval=2, maxval=50)
```

**Disable background highlighting:**
```pine
// Comment out or delete the bgcolor() lines at the bottom of the script
```

## Disclaimer

This indicator is a tool for technical analysis and should not be used as the sole basis for trading decisions. Always:
- Combine with other forms of analysis (price action, volume, fundamentals)
- Practice proper risk management
- Test thoroughly on historical data and demo accounts
- Understand that past performance does not guarantee future results

## License

This Pine Script indicator is provided as-is for educational and trading purposes. Feel free to modify and adapt to your trading style.
