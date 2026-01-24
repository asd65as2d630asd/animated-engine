# Code Examples & Customizations

This document provides practical code examples for customizing the indicator to match your specific trading style and requirements.

## Basic Customizations

### Example 1: Change Default Timeframes

**Use Case:** You're a scalper and want faster timeframes

```pine
// Find these lines near the top of the script:
tf1_input = input.timeframe("3", "Timeframe 1", group="Multi-Timeframe Settings")
tf2_input = input.timeframe("5", "Timeframe 2", group="Multi-Timeframe Settings")
tf3_input = input.timeframe("15", "Timeframe 3", group="Multi-Timeframe Settings")

// Change to:
tf1_input = input.timeframe("1", "Timeframe 1", group="Multi-Timeframe Settings")
tf2_input = input.timeframe("3", "Timeframe 2", group="Multi-Timeframe Settings")
tf3_input = input.timeframe("5", "Timeframe 3", group="Multi-Timeframe Settings")
```

**Use Case:** You're a swing trader and want daily/weekly timeframes

```pine
// Change to:
tf1_input = input.timeframe("D", "Timeframe 1", group="Multi-Timeframe Settings")
tf2_input = input.timeframe("W", "Timeframe 2", group="Multi-Timeframe Settings")
tf3_input = input.timeframe("M", "Timeframe 3", group="Multi-Timeframe Settings")
```

### Example 2: Adjust Default Swing Lookback

**Use Case:** You're trading highly volatile crypto and need larger swings

```pine
// Find this line:
swing_lookback = input.int(5, "Swing High/Low Lookback", minval=2, maxval=50, group="Strategy Settings")

// Change to:
swing_lookback = input.int(10, "Swing High/Low Lookback", minval=2, maxval=50, group="Strategy Settings")
```

### Example 3: Change Signal Colors

**Use Case:** You prefer blue/orange color scheme

```pine
// Find these lines:
color_short = input.color(color.new(color.red, 0), "Short Signal Color", group="Display Settings")
color_long = input.color(color.new(color.green, 0), "Long Signal Color", group="Display Settings")

// Change to:
color_short = input.color(color.new(color.orange, 0), "Short Signal Color", group="Display Settings")
color_long = input.color(color.new(color.blue, 0), "Long Signal Color", group="Display Settings")
```

## Advanced Customizations

### Example 4: Add Minimum Candle Body Size Filter

**Use Case:** You want to filter out tiny rejection candles

Add this code after the input settings section:

```pine
// Add new input
min_body_pct = input.float(30, "Minimum Body Size %", minval=0, maxval=100, group="Strategy Settings", tooltip="Rejection candle must have body at least this % of total candle range")

// Modify the helper functions section - add this new function:
f_body_size_pct() =>
    candle_range = high - low
    body_size = math.abs(close - open)
    candle_range > 0 ? (body_size / candle_range) * 100 : 0
```

Then in the `f_detect_setup()` function, modify the signal detection:

```pine
// Find this section for SHORT setup:
if prev_wicked_above and prev_closed_below and current_bearish
    short_signal := true
    short_entry := close
    short_target := swing_low_before_high

// Replace with:
if prev_wicked_above and prev_closed_below and current_bearish
    if f_body_size_pct() >= min_body_pct
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

// Do the same for LONG setup:
if prev_wicked_below and prev_closed_above and current_bullish
    if f_body_size_pct() >= min_body_pct
        long_signal := true
        long_entry := close
        long_target := swing_high_before_low
```

### Example 5: Add Trend Filter

**Use Case:** Only take signals aligned with the 200 EMA trend

Add after input settings:

```pine
// Add inputs
use_trend_filter = input.bool(true, "Use Trend Filter", group="Strategy Settings")
trend_ma_length = input.int(200, "Trend MA Length", minval=10, maxval=500, group="Strategy Settings")

// Calculate trend MA
trend_ma = ta.ema(close, trend_ma_length)
is_uptrend = close > trend_ma
is_downtrend = close < trend_ma

// Plot the MA
plot(use_trend_filter ? trend_ma : na, "Trend MA", color=color.new(color.white, 50), linewidth=2)
```

Then modify signal detection in `f_detect_setup()`:

```pine
// For SHORT setup, add trend check:
if prev_wicked_above and prev_closed_below and current_bearish
    if not use_trend_filter or is_downtrend  // Only signal if in downtrend (or filter disabled)
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

// For LONG setup:
if prev_wicked_below and prev_closed_above and current_bullish
    if not use_trend_filter or is_uptrend  // Only signal if in uptrend (or filter disabled)
        long_signal := true
        long_entry := close
        long_target := swing_high_before_low
```

### Example 6: Add Volume Filter

**Use Case:** Only take signals on above-average volume bars

Add after input settings:

```pine
// Add inputs
use_volume_filter = input.bool(false, "Use Volume Filter", group="Strategy Settings")
volume_ma_length = input.int(20, "Volume MA Length", minval=5, maxval=200, group="Strategy Settings")
volume_multiplier = input.float(1.2, "Volume Multiplier", minval=1.0, maxval=3.0, step=0.1, group="Strategy Settings", tooltip="Rejection candle volume must be this multiple of average volume")

// Calculate average volume
avg_volume = ta.sma(volume, volume_ma_length)
is_high_volume = volume >= (avg_volume * volume_multiplier)
```

Then modify signal detection:

```pine
// Add volume check to SHORT setup:
if prev_wicked_above and prev_closed_below and current_bearish
    if not use_volume_filter or is_high_volume
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

// Add volume check to LONG setup:
if prev_wicked_below and prev_closed_above and current_bullish
    if not use_volume_filter or is_high_volume
        long_signal := true
        long_entry := close
        long_target := swing_high_before_low
```

### Example 7: Add Time-of-Day Filter

**Use Case:** Only trade during specific sessions (e.g., London/NY overlap)

Add after input settings:

```pine
// Add inputs
use_session_filter = input.bool(false, "Use Session Filter", group="Strategy Settings")
session_start = input.int(12, "Session Start Hour (UTC)", minval=0, maxval=23, group="Strategy Settings")
session_end = input.int(16, "Session End Hour (UTC)", minval=0, maxval=23, group="Strategy Settings")

// Check if current bar is within session
current_hour = hour(time, "UTC")
is_in_session = current_hour >= session_start and current_hour < session_end

// Highlight session on chart
bgcolor(use_session_filter and is_in_session ? color.new(color.yellow, 95) : na)
```

Then modify signal detection:

```pine
// Add session check to both SHORT and LONG setups:
if prev_wicked_above and prev_closed_below and current_bearish
    if not use_session_filter or is_in_session
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

if prev_wicked_below and prev_closed_above and current_bullish
    if not use_session_filter or is_in_session
        long_signal := true
        long_entry := close
        long_target := swing_high_before_low
```

### Example 8: Add Risk/Reward Filter

**Use Case:** Only signal when R:R ratio is at least 2:1

Add after input settings:

```pine
// Add input
min_risk_reward = input.float(1.5, "Minimum Risk:Reward Ratio", minval=0.5, maxval=10.0, step=0.5, group="Strategy Settings")
```

Then modify signal detection - this requires calculating R:R before signaling:

```pine
// For SHORT setup, add R:R calculation:
if prev_wicked_above and prev_closed_below and current_bearish
    potential_entry = close
    potential_stop = high[1] + (high[1] - low[1]) * 0.1  // Stop 10% above sweep high
    potential_target = swing_low_before_high
    
    risk = math.abs(potential_entry - potential_stop)
    reward = math.abs(potential_entry - potential_target)
    risk_reward_ratio = risk > 0 ? reward / risk : 0
    
    if risk_reward_ratio >= min_risk_reward
        short_signal := true
        short_entry := potential_entry
        short_target := potential_target

// For LONG setup:
if prev_wicked_below and prev_closed_above and current_bullish
    potential_entry = close
    potential_stop = low[1] - (high[1] - low[1]) * 0.1  // Stop 10% below sweep low
    potential_target = swing_high_before_low
    
    risk = math.abs(potential_entry - potential_stop)
    reward = math.abs(potential_entry - potential_target)
    risk_reward_ratio = risk > 0 ? reward / risk : 0
    
    if risk_reward_ratio >= min_risk_reward
        long_signal := true
        long_entry := potential_entry
        long_target := potential_target
```

### Example 9: Display Stop Loss Levels

**Use Case:** Show recommended stop loss levels on chart

Add after the target line plotting:

```pine
// Add input for stop loss display
show_stop_loss = input.bool(true, "Show Stop Loss Lines", group="Display Settings")
stop_buffer_pct = input.float(10, "Stop Loss Buffer %", minval=5, maxval=50, step=5, group="Display Settings", tooltip="Place stop this % beyond sweep level")

// Add stop loss plotting in the visual plotting section:
if show_tf1 and short_sig_tf1 and show_stop_loss
    stop_level = high[1] + (high[1] - low[1]) * (stop_buffer_pct / 100)
    line.new(bar_index, stop_level, bar_index + 10, stop_level, color=color.new(color.red, 30), width=1, style=line.style_dotted)
    label.new(bar_index + 10, stop_level, text="SL: " + str.tostring(stop_level, format.mintick), style=label.style_label_left, color=color.new(color.red, 30), textcolor=color.white, size=size.tiny)

if show_tf1 and long_sig_tf1 and show_stop_loss
    stop_level = low[1] - (high[1] - low[1]) * (stop_buffer_pct / 100)
    line.new(bar_index, stop_level, bar_index + 10, stop_level, color=color.new(color.green, 30), width=1, style=line.style_dotted)
    label.new(bar_index + 10, stop_level, text="SL: " + str.tostring(stop_level, format.mintick), style=label.style_label_left, color=color.new(color.green, 30), textcolor=color.white, size=size.tiny)
```

### Example 10: Add Consecutive Candle Confirmation

**Use Case:** Require 2 consecutive bearish/bullish candles for confirmation

Modify the signal detection logic:

```pine
// For SHORT setup, check previous 2 candles:
if prev_wicked_above and prev_closed_below and current_bearish
    second_confirmation = close < open and close[1] < open[1]  // Both current and previous are bearish
    if second_confirmation
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

// For LONG setup:
if prev_wicked_below and prev_closed_above and current_bullish
    second_confirmation = close > open and close[1] > open[1]  // Both current and previous are bullish
    if second_confirmation
        long_signal := true
        long_entry := close
        long_target := swing_high_before_low
```

## Combining Multiple Filters

### Example 11: Complete Filtered Version

Combining trend filter, volume filter, and R:R filter:

```pine
// Inputs
use_filters = input.bool(true, "Enable All Filters", group="Filter Settings")
use_trend_filter = input.bool(true, "Use Trend Filter", group="Filter Settings")
use_volume_filter = input.bool(true, "Use Volume Filter", group="Filter Settings")
use_rr_filter = input.bool(true, "Use Risk:Reward Filter", group="Filter Settings")
min_risk_reward = input.float(1.5, "Minimum R:R", group="Filter Settings")

// Calculations
trend_ma = ta.ema(close, 200)
is_uptrend = close > trend_ma
is_downtrend = close < trend_ma
avg_volume = ta.sma(volume, 20)
is_high_volume = volume >= avg_volume * 1.2

// Modified signal detection
if prev_wicked_above and prev_closed_below and current_bearish
    // Calculate R:R
    risk = math.abs(close - high[1])
    reward = math.abs(close - swing_low_before_high)
    rr_ratio = risk > 0 ? reward / risk : 0
    
    // Apply filters
    pass_trend = not use_trend_filter or is_downtrend
    pass_volume = not use_volume_filter or is_high_volume
    pass_rr = not use_rr_filter or rr_ratio >= min_risk_reward
    
    if not use_filters or (pass_trend and pass_volume and pass_rr)
        short_signal := true
        short_entry := close
        short_target := swing_low_before_high

// Similar for LONG...
```

## Strategy Version (For Backtesting)

### Example 12: Convert to Strategy for Automated Backtesting

```pine
//@version=5
strategy("No Close Sweep + Rejection Strategy", overlay=true, default_qty_type=strategy.percent_of_equity, default_qty_value=10)

// [Keep all the indicator code but replace the alert and plotting sections with strategy.entry and strategy.exit]

// After detecting signals, instead of plotting labels:
if short_sig_tf1
    strategy.entry("Short TF1", strategy.short, comment="Short " + tf1_input)
    strategy.exit("Exit Short TF1", "Short TF1", limit=short_target_tf1, stop=high[1] * 1.001)

if long_sig_tf1
    strategy.entry("Long TF1", strategy.long, comment="Long " + tf1_input)
    strategy.exit("Exit Long TF1", "Long TF1", limit=long_target_tf1, stop=low[1] * 0.999)

// Repeat for TF2 and TF3...
```

## Visual Enhancements

### Example 13: Add Signal Counter

```pine
// Track signal counts
var int short_count = 0
var int long_count = 0

if short_sig_tf1 or short_sig_tf2 or short_sig_tf3
    short_count += 1

if long_sig_tf1 or long_sig_tf2 or long_sig_tf3
    long_count += 1

// Display in table
var table counter_table = table.new(position.bottom_right, 2, 3, bgcolor=color.new(color.black, 80))

if barstate.islast
    table.cell(counter_table, 0, 0, "Signal Type", bgcolor=color.gray, text_color=color.white)
    table.cell(counter_table, 1, 0, "Count", bgcolor=color.gray, text_color=color.white)
    table.cell(counter_table, 0, 1, "SHORT", bgcolor=color.new(color.red, 70), text_color=color.white)
    table.cell(counter_table, 1, 1, str.tostring(short_count), bgcolor=color.new(color.red, 70), text_color=color.white)
    table.cell(counter_table, 0, 2, "LONG", bgcolor=color.new(color.green, 70), text_color=color.white)
    table.cell(counter_table, 1, 2, str.tostring(long_count), bgcolor=color.new(color.green, 70), text_color=color.white)
```

### Example 14: Add Win Rate Tracker (Simplified)

```pine
// Track outcomes (simplified - assumes target hit if price reaches within 5 bars)
var int total_signals = 0
var int successful_signals = 0
var float last_short_entry = na
var float last_short_target = na
var float last_long_entry = na
var float last_long_target = na
var int bars_since_signal = 0

// Track signals
if short_sig_tf1
    total_signals += 1
    last_short_entry := close
    last_short_target := short_target_tf1
    bars_since_signal := 0

if long_sig_tf1
    total_signals += 1
    last_long_entry := close
    last_long_target := long_target_tf1
    bars_since_signal := 0

// Check if target hit
bars_since_signal += 1
if bars_since_signal <= 20
    if not na(last_short_target) and low <= last_short_target
        successful_signals += 1
        last_short_target := na
    if not na(last_long_target) and high >= last_long_target
        successful_signals += 1
        last_long_target := na

// Calculate win rate
win_rate = total_signals > 0 ? (successful_signals / total_signals) * 100 : 0

// Display
var label win_rate_label = na
if barstate.islast
    label.delete(win_rate_label)
    win_rate_label := label.new(bar_index, high, text="Win Rate: " + str.tostring(win_rate, "#.##") + "%\nSignals: " + str.tostring(total_signals), style=label.style_label_down, color=color.new(color.blue, 50), textcolor=color.white)
```

## Symbol-Specific Optimizations

### Example 15: Auto-Adjust Lookback Based on Volatility (ATR)

```pine
// Add inputs
use_dynamic_lookback = input.bool(false, "Use Dynamic Lookback", group="Strategy Settings")
atr_length = input.int(14, "ATR Length", group="Strategy Settings")

// Calculate ATR and adjust lookback
atr_value = ta.atr(atr_length)
avg_atr = ta.sma(atr_value, 50)
volatility_ratio = avg_atr > 0 ? atr_value / avg_atr : 1

// Adjust swing lookback based on volatility
dynamic_lookback = use_dynamic_lookback ? math.round(swing_lookback * volatility_ratio) : swing_lookback
dynamic_lookback := math.max(2, math.min(dynamic_lookback, 50))  // Keep within bounds

// Use dynamic_lookback instead of swing_lookback in swing detection:
[is_sh, sh_price] = f_swing_high(dynamic_lookback)
[is_sl, sl_price] = f_swing_low(dynamic_lookback)
```

## Alert Customizations

### Example 16: Add Webhook-Friendly Alert Messages

```pine
// Modify alert messages to JSON format for webhook integration:
if enable_alerts and short_sig_tf1
    alert_message = '{"direction":"SHORT","timeframe":"' + tf1_input + '","symbol":"' + syminfo.ticker + '","entry":' + str.tostring(short_entry_tf1) + ',"target":' + str.tostring(short_target_tf1) + ',"timestamp":"' + str.tostring(time) + '"}'
    alert(alert_message, alert.freq_once_per_bar_close)

// Similar for other signals...
```

### Example 17: Add Multiple Alert Conditions

```pine
// Create separate alert conditions
short_any = short_sig_tf1 or short_sig_tf2 or short_sig_tf3
long_any = long_sig_tf1 or long_sig_tf2 or long_sig_tf3
short_confluence = (short_sig_tf1 and short_sig_tf2) or (short_sig_tf2 and short_sig_tf3) or (short_sig_tf1 and short_sig_tf3)
long_confluence = (long_sig_tf1 and long_sig_tf2) or (long_sig_tf2 and long_sig_tf3) or (long_sig_tf1 and long_sig_tf3)

alertcondition(short_any, "Any SHORT Signal", "SHORT signal on any timeframe")
alertcondition(long_any, "Any LONG Signal", "LONG signal on any timeframe")
alertcondition(short_confluence, "SHORT Confluence", "SHORT signals on 2+ timeframes")
alertcondition(long_confluence, "LONG Confluence", "LONG signals on 2+ timeframes")
```

## Tips for Customization

1. **Test incrementally**: Add one customization at a time and test before adding more
2. **Keep backups**: Save working versions before making major changes
3. **Comment your code**: Add comments explaining what you changed and why
4. **Use groups**: Organize inputs into logical groups for better UI
5. **Validate inputs**: Use `minval` and `maxval` to prevent invalid settings
6. **Performance**: Be mindful of calculations - avoid complex loops
7. **Visual clarity**: Don't overcrowd the chart - toggle-able features are best

## Common Pitfalls to Avoid

❌ **Don't**: Look ahead into future bars (causes repainting)
✅ **Do**: Use `[1]` to reference previous bar, never `[negative number]`

❌ **Don't**: Use `security()` with `lookahead_on`
✅ **Do**: Always use `lookahead_off` or `lookahead_on` only when appropriate

❌ **Don't**: Create alerts inside `if barstate.islast`
✅ **Do**: Alert conditions should fire on every bar

❌ **Don't**: Over-optimize for past data (curve fitting)
✅ **Do**: Keep settings simple and test on out-of-sample data

❌ **Don't**: Display too many objects (labels, lines) on chart
✅ **Do**: Limit historical display or use tables instead

## Getting Help

If you run into issues while customizing:

1. Check Pine Script console for error messages
2. Read error carefully - Pine gives specific line numbers
3. Common errors:
   - Missing `)` or `]`
   - Variable used before declaration
   - Type mismatch (int vs float, etc.)
   - Too many plot/label/line objects

4. TradingView Pine Script documentation: https://www.tradingview.com/pine-script-docs/
5. TradingView Community: https://www.tradingview.com/community-scripts/

---

**Remember**: The best indicator is one that fits YOUR trading style. Don't be afraid to experiment and customize!
