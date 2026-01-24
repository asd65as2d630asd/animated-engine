# Testing Checklist: Proper Bar-by-Bar Logic

## Pre-Test Setup

1. **Load the indicator on TradingView:**
   - Copy the contents of `no_close_sweep_rejection.pine`
   - Open TradingView Pine Editor
   - Paste and click "Add to Chart"

2. **Choose a liquid instrument:**
   - Examples: BTC/USD, ES futures, EUR/USD
   - Use an instrument with clear swing highs/lows
   - Avoid choppy, low-volume markets

3. **Select an appropriate base timeframe:**
   - Use 1-minute or 2-minute chart
   - This lets you see 3min, 5min, 15min signals clearly
   - Avoid using 5min or higher (hard to see sub-signals)

4. **Load historical data:**
   - Scroll back 500-1000 bars
   - Let indicator calculate on full history
   - Wait for all calculations to complete

## Critical Test #1: Signal Frequency

### What to Check
Count the total number of signals across all timeframes over 100 bars.

### Expected Result ✅
- **Very few signals** (typically 5-15 per 100 bars across all 3 timeframes combined)
- Most bars have NO signals
- Signals are sparse and meaningful

### Red Flag 🚩
- **Hundreds of signals** = Logic still broken
- **Signal on every 5th bar** = Setup detection without rejection check
- **Clusters of signals every bar** = Flag reset issue

### How to Test
1. Find a 100-bar section with clear price action
2. Count labels manually or use the info table
3. Compare to expected range

**Pass Criteria:** < 20 signals per 100 bars total

## Critical Test #2: Two-Bar Sequence

### What to Check
For each signal, manually verify the two-bar pattern:

**Bar N (Setup):**
- Has a wick above/below a swing level
- Closes back below/above that level

**Bar N+1 (Rejection):**
- Is bearish (for short) or bullish (for long)
- Has the signal label

### Expected Result ✅
- Signal appears on the bar AFTER the wick
- Setup and rejection are on consecutive bars
- No signals on the same bar as the initial wick

### Red Flag 🚩
- Signal on same bar as wick = Not waiting for next bar
- Signal 2+ bars after wick = Flag persistence issue
- Signal with no prior wick = Setup detection broken

### How to Test
1. Click on a signal label
2. Look at the previous bar
3. Verify it has wick through swing level
4. Verify current bar is opposite color

**Pass Criteria:** 100% of signals follow proper two-bar sequence

## Critical Test #3: Entry Price Accuracy

### What to Check
Entry price should be the close of the rejection candle (bar with signal).

### Expected Result ✅
- Entry price matches close of signal bar
- Short entry is typically near the low of rejection bar
- Long entry is typically near the high of rejection bar

### Red Flag 🚩
- Entry price is from previous bar = Using wrong bar
- Entry price is outside bar range = Calculation error
- Entry price matches open instead of close = Wrong OHLC value

### How to Test
1. Hover over a signal label
2. Read entry price from label or alert
3. Compare to close price of that bar
4. Use TradingView's data window to verify

**Pass Criteria:** Entry = Close of rejection bar (exact match)

## Critical Test #4: Target Price Accuracy

### What to Check
Target price should be the swing level that was wicked on the setup bar.

**For SHORT signals:**
- Target = swing LOW that existed before the swing HIGH that was wicked

**For LONG signals:**
- Target = swing HIGH that existed before the swing LOW that was wicked

### Expected Result ✅
- Target line extends from signal bar
- Target price aligns with a visible swing point
- Target is in the direction of the trade (below entry for shorts, above for longs)

### Red Flag 🚩
- Target above entry for short = Wrong swing level
- Target below entry for long = Wrong swing level
- Target nowhere near a swing = Swing detection broken
- No target line shown = Target storage issue

### How to Test
1. Find a signal with target line visible
2. Follow target line to price level
3. Look left to find the swing point at that level
4. Verify it's the correct swing (low for short, high for long)

**Pass Criteria:** Target aligns with swing level from setup bar

## Critical Test #5: Multi-Timeframe Independence

### What to Check
Signals on different timeframes should be independent.

### Expected Result ✅
- 3min signals don't always coincide with 5min or 15min
- Each timeframe maintains its own setup/rejection tracking
- Possible to have signal on one TF but not others
- Possible to have signals on multiple TFs at different bars

### Red Flag 🚩
- All three timeframes always signal together = MTF logic broken
- Signals synchronized across timeframes = Not using separate security calls
- Same entry/target across all TFs = Not calculating per timeframe

### How to Test
1. Scan for instances where only 1 TF has signal
2. Scan for instances where 2+ TFs signal on different bars
3. Compare entry prices across TFs (should differ)

**Pass Criteria:** Clear independence between timeframes

## Critical Test #6: No False Positives

### What to Check
Places where there SHOULD NOT be signals:

1. **Wick with no close-back** (wick above high, close also above)
2. **Close-back with no rejection** (wick, close back, but next bar is same color)
3. **Rejection with no setup** (bearish bar but no prior wick)
4. **Setup 2+ bars ago** (wick happened several bars before rejection)

### Expected Result ✅
- None of the above patterns generate signals
- Only proper two-bar sequence generates signals

### Red Flag 🚩
- Signals on any of the above patterns = Logic leak

### How to Test
1. Manually find examples of each false pattern
2. Verify no signal appears
3. Document any false positives found

**Pass Criteria:** Zero false positives on above patterns

## Critical Test #7: Visual Consistency

### What to Check
All visual elements should work correctly:

- Labels appear on signal bars
- Labels show correct direction (SHORT/LONG)
- Labels show correct timeframe (3/5/15)
- Target lines extend from signal bar
- Target labels show correct price
- Background highlighting on signal bars
- Info table shows current signals

### Expected Result ✅
- All visual elements present and correct
- Labels readable and properly positioned
- Lines don't overlap excessively
- Colors match settings

### Red Flag 🚩
- Missing labels = Display logic issue
- Wrong timeframe in label = Variable mixup
- No target lines = Show targets setting or storage issue
- Lines extending from wrong bar = Bar index issue

### How to Test
1. Scroll through chart looking for visual issues
2. Toggle show_targets setting
3. Toggle individual timeframe displays
4. Check info table updates on latest bar

**Pass Criteria:** All visual elements work as expected

## Critical Test #8: Alert Accuracy

### What to Check
If alerts are enabled:

1. Alert message contains correct information
2. Alert fires once per signal
3. Alert includes entry and target prices
4. Alert specifies timeframe

### Expected Result ✅
```
"SHORT signal detected on 5 timeframe at 49600. Target: 48500"
```

- Accurate prices
- Correct timeframe
- One alert per signal
- `alert.freq_once_per_bar_close` prevents spam

### How to Test
1. Enable alerts in settings
2. Watch for alert notifications
3. Verify message format and accuracy
4. Check no duplicate alerts on same bar

**Pass Criteria:** Alerts accurate and not duplicated

## Manual Verification Procedure

### Step-by-Step for Each Signal

1. **Identify signal bar** (has label)
2. **Check previous bar** (setup):
   - Has wick above/below swing level? ✓
   - Closes back below/above swing level? ✓
3. **Check current bar** (rejection):
   - Is bearish (for short) or bullish (for long)? ✓
   - Has signal label? ✓
4. **Verify entry**:
   - Entry = close of current bar? ✓
5. **Verify target**:
   - Target = swing level from setup? ✓
   - Target line extends to correct price? ✓

### Document Results

For each test session, record:
- Instrument and timeframe tested
- Date/time range
- Total bars analyzed
- Number of signals found
- Number of signals verified correct
- Any false positives or issues
- Overall pass/fail status

## Expected Outcomes Summary

| Test | Expected Result | Pass Threshold |
|------|----------------|----------------|
| Signal Frequency | 5-15 per 100 bars | < 20 total |
| Two-Bar Sequence | 100% valid | 100% |
| Entry Accuracy | Exact match to close | 100% |
| Target Accuracy | Aligns with swing | 100% |
| MTF Independence | Clear independence | Observable |
| No False Positives | Zero false signals | 0 false |
| Visual Consistency | All elements work | No issues |
| Alert Accuracy | Correct info | No errors |

## Troubleshooting

### If signals still too frequent:
- Check swing_lookback setting (try increasing)
- Verify candle color functions (bearish/bullish checks)
- Check if flags are resetting properly

### If no signals appearing:
- Verify swing detection is working (check swing_lookback)
- Check if swing levels are being stored
- Verify bar[0] vs bar[1] indexing
- Check boolean logic in if statements

### If signals on wrong bars:
- Verify STEP 1 happens before STEP 2
- Check flag reset timing
- Verify pending_* variables are var declared
- Check if using bar[0] vs bar[1] correctly

## Final Validation

Before considering testing complete:

- ✅ Test on at least 3 different instruments
- ✅ Test on at least 500 bars per instrument
- ✅ Verify at least 10 individual signals manually
- ✅ Document pass/fail for each critical test
- ✅ No red flags identified
- ✅ Overall signal behavior matches expectations

**If all above pass: The fix is working correctly.**

## Real-World Usage Notes

Once testing passes:

1. **Signal rarity is normal** - This is a high-precision setup
2. **Patience required** - May go hours without signal on higher TFs
3. **Quality over quantity** - Few signals is the goal
4. **Manual confirmation recommended** - Still verify key levels
5. **Adjust swing_lookback** - Based on your timeframe and volatility

The fix ensures the indicator only fires when the proper wick → rejection sequence occurs, making it a precision tool rather than a spray-and-pray indicator.
