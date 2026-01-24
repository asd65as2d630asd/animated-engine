# Visual Strategy Guide

This guide uses ASCII diagrams to illustrate exactly what the "No Close Sweep + Rejection" strategy looks like on a chart.

## 📊 Understanding the Setup

### What is a "Sweep"?

A sweep (also called a liquidity grab, stop hunt, or fake breakout) occurs when price briefly moves beyond a key level to trigger stops, then quickly reverses.

## SHORT Setup (Bearish) - Step by Step

### Step 1: Identify Swing High
```
     SwingHigh ───┐
                  │
                  ├─ ◄── This is our key level
                  │       (Liquidity rests above)
        │         │
    ────┼─────────┘
        │
        │
        │
    ────┴────
    Previous bars form a swing high
```

### Step 2: Price Wicks Above (Sweep)
```
                    │ ◄── Wick sweeps ABOVE swing high
     SwingHigh ─────┼──── (grabs liquidity)
                    │
                    ┌──┐
                    │  │ ◄── BUT candle closes BELOW
                    │  │      swing high (rejection!)
                    └──┘
        │
    ────┴────
    Bar[1]: Swept but didn't close above
```

### Step 3: Rejection Candle Forms
```
                    │
     SwingHigh ─────┼────
                    │
                    ┌──┐     ┌──┐
                    │  │     │  │ ◄── ANY bearish candle
                    │  │     │▓▓│     (close < open)
                    └──┘     │▓▓│
                             └──┘
    Bar[1]          Current Bar (ENTRY HERE)
                       ▼
                    SIGNAL!
```

### Step 4: Target is Previous Swing Low
```
                    │
     SwingHigh ─────┼────
                    │
                    ┌──┐     ┌──┐
                    │  │     │▓▓│ ◄── Entry (close of this bar)
                    └──┘     └──┘
                             
                                    TAKE PROFIT
    ────────────────────────────── ◄── Previous swing low
        │
        SwingLow
```

### Complete SHORT Setup Diagram
```
Price moves up
│
│                    WICK SWEEPS ──┐
│     SwingHigh ────────────┐      │
│                           │      │
│                           ├──────┘
│         │                 │      
│     ────┴─────────────────┘      
│         │                 ┌──┐   ┌──┐
│         │                 │  │   │▓▓│ ◄── ENTRY: Close of
│         │                 │  │   │▓▓│     rejection candle
│         │                 └──┘   └──┘     (SHORT signal)
│         │                 Bar[1] Current
│         │                 (Sweep) (Reject)
│         │
│         │
│         │                        ─────────
│         │                         TARGET ◄── Previous swing low
│         │
└─────────┴───────────────────────────────────> Time
```

## LONG Setup (Bullish) - Step by Step

### Step 1: Identify Swing Low
```
    ────┬────
        │
        │
        │
    ────┼─────────┐
        │         │
                  ├─ ◄── This is our key level
                  │       (Liquidity rests below)
                  │
     SwingLow ────┘
    
    Previous bars form a swing low
```

### Step 2: Price Wicks Below (Sweep)
```
    Bar[1]: Swept but didn't close below

    ────┬────
        │
                    ┌──┐
                    │  │ ◄── BUT candle closes ABOVE
                    │  │      swing low (rejection!)
                    └──┘
                    │
                    ┌──── (grabs liquidity)
      SwingLow ─────┼
                    │ ◄── Wick sweeps BELOW swing low
```

### Step 3: Rejection Candle Forms
```
                    SIGNAL!
                       ▲
                    Current Bar (ENTRY HERE)
    
                             ┌──┐
                             │▓▓│ ◄── ANY bullish candle
                    ┌──┐     │▓▓│     (close > open)
                    │  │     │  │
                    │  │     └──┘
                    └──┘
                    │
      SwingLow ─────┼────
                    │

    Bar[1]          Current Bar
```

### Step 4: Target is Previous Swing High
```
        SwingHigh
        │
    ────────────────────────────── ◄── Previous swing high
                                    TAKE PROFIT
                                    
                             ┌──┐
                    ┌──┐     │▓▓│ ◄── Entry (close of this bar)
                    │  │     │  │
                    └──┘     └──┘
                    │
      SwingLow ─────┼────
```

### Complete LONG Setup Diagram
```
         ┌──────────────────────────────────────> Time
         │
         │
         │                        ─────────
         │                         TARGET ◄── Previous swing high
         │
         │
         │                 Bar[1] Current
         │                 (Sweep) (Reject)
         │                 ┌──┐   ┌──┐
         │                 │  │   │▓▓│ ◄── ENTRY: Close of
         │                 │  │   │  │     rejection candle
         │                 └──┘   └──┘     (LONG signal)
         │         │                 
         │     ────┴─────────────────┐      
         │         │                 │      
         │                           ├──────┐
         │                           │      │
         │      SwingLow ────────────┘      │
         │                    WICK SWEEPS ──┘
         │
Price moves down
```

## 🎯 What Indicator Shows on Chart

### Chart View with SHORT Signal
```
═══════════════════════════════════════════════════════════
                                   [TF|Signal|Target] ◄── Info Table
                                   [3m|  -   |  -   ]
                                   [5m|SHORT |1.0935]
                                   [15m| -   |  -   ]

               ┌─ SHORT ◄── Red label
               │    5m
               ▼
Price    │          │      │
    ─────┴──────────┴──────┴──────
         │          │      │
         │          │      │
         │          │      │      ─ ─ ─ ─ ─ ─ ◄── Target line
         │          │      │      T: 1.0935      (dashed blue)
         │          │      │
═══════════════════════════════════════════════════════════
                         Time ──────>
```

### Chart View with LONG Signal
```
═══════════════════════════════════════════════════════════
                                   [TF|Signal|Target]
                                   [3m|  -   |  -   ]
                                   [5m| LONG |1.0965]
                                   [15m| -   |  -   ]

         │          │      │      ─ ─ ─ ─ ─ ─ ◄── Target line
         │          │      │      T: 1.0965      (dashed blue)
         │          │      │
         │          │      │
Price    │          │      │
    ─────┴──────────┴──────┴──────
         │          │      │
               ▲
               └─ LONG ◄── Green label
                   5m

═══════════════════════════════════════════════════════════
                         Time ──────>
```

## 📈 Real Trading Example - EUR/USD SHORT

### Before Setup
```
EUR/USD 5-Minute Chart
1.0960 ├────────────────────────────────────
       │
       │        ╱╲              SwingHigh @ 1.0955
1.0955 ├───────╱──╲─────────────────────────
       │      ╱    ╲
       │     ╱      ╲
1.0950 ├────╱        ╲───────────────────────
       │   ╱          ╲    ╱╲
       │  ╱            ╲  ╱  ╲
1.0945 ├─╱              ╲╱    ╲──────────────
       │                       │
1.0940 ├───────────────────────┴─────────────
       │                    SwingLow @ 1.0940
       └────────────────────────────────────>
           Bar: -10  -5   -1   Now
```

### The Sweep Occurs (Bar[1])
```
EUR/USD 5-Minute Chart
1.0960 ├────────────────────────────────────
       │                    │ ◄── Wick to 1.0958
       │                    │     (SWEEPS 1.0955 high)
1.0955 ├─────────────────── │ ──────────────
       │                    │
       │                  ┌─┴─┐
1.0950 ├──────────────────│   │──────────────
       │                  │   │ ◄── Closes at 1.0952
       │                  └───┘     (BELOW 1.0955!)
1.0945 ├────────────────────────────────────
       │
1.0940 ├────────────────────────────────────
       │                    
       └────────────────────────────────────>
                          Bar[1]

✅ Sweep condition met: High > 1.0955, Close < 1.0955
```

### Rejection Candle Forms (Current Bar)
```
EUR/USD 5-Minute Chart
1.0960 ├────────────────────────────────────
       │
       │
1.0955 ├────────────────────────────────────
       │                    
       │                  ┌───┐  ┌───┐
1.0950 ├──────────────────│   │  │▓▓▓│
       │                  │   │  │▓▓▓│ ◄── Bearish candle
       │                  └───┘  └───┘     (Open 1.0951, Close 1.0948)
1.0945 ├────────────────────────────────────
       │                         ▲
       │                      🔴 SHORT
1.0940 ├────────────────────────────────────
       │                    
       └────────────────────────────────────>
                          Bar[1]  Now

📊 SIGNAL TRIGGERED!
   Entry: 1.0948
   Target: 1.0940 (previous swing low)
   Risk: 10 pips (stop at 1.0958)
   Reward: 8 pips
```

### Trade Plays Out
```
EUR/USD 5-Minute Chart
1.0960 ├────────────────────────────────────
       │
       │
1.0955 ├────────────────────────────────────
       │                         ENTRY
       │                  ┌───┐  ┌───┐
1.0950 ├──────────────────│   │  │▓▓▓│ ◄── 1.0948
       │                  │   │  │▓▓▓│
       │                  └───┘  └───┘     
1.0945 ├─────────────────────────────╲──────
       │                             ╲
       │                              ╲ ╱╲
1.0940 ├───────────────────────────────╲╱──
       │                              TARGET ✅
       │                              Hit!
       └────────────────────────────────────>
                          Entry  +3  +6  +10 bars

💰 Result: +8 pips in 10 bars (50 minutes)
```

## 🔍 What Makes a VALID vs INVALID Setup

### ✅ VALID SHORT Setup
```
                    │
    SwingHigh ──────┤      Clear swing high
                    │
                    ├──┐   Wick goes ABOVE
                    │  │
                  ┌─┘  │   Close BELOW
                  │    │
                  └────┘   
                         ┌──┐
                         │▓▓│  Bearish candle follows
                         └──┘
                         
✓ All conditions met
```

### ❌ INVALID - No Sweep
```
                    
    SwingHigh ──────┐     
                    │     
                    │   ┌──┐  Didn't wick above!
                    │   │  │
                  ┌─┘   │  │
                  │     │  │
                  └─────┘  │
                         
✗ Must sweep ABOVE swing high
```

### ❌ INVALID - Closed Above
```
                  ┌──────┐
                  │      │  Closed ABOVE swing high!
    SwingHigh ────┤      │
                  │      │
                  └──────┘   
                         ┌──┐
                         │▓▓│
                         └──┘
                         
✗ Must close BELOW swing high
```

### ❌ INVALID - No Rejection Candle
```
                    │
    SwingHigh ──────┤
                    │
                    ├──┐
                  ┌─┘  │
                  │    │
                  └────┘
                       │    Doji - no clear direction
                       ├──
                       │
                         
✗ Need clear bearish candle
```

## 📊 Multi-Timeframe View

### How Different Timeframes See Same Price Action

**1-Minute View:**
```
Price
  │    │ │  │   │ ││ │  │   │
──┴────┴─┴──┴───┴─┴┴─┴──┴───┴──
Many small candles, lots of noise
```

**5-Minute View:**
```
Price       Sweep
  │          │
  │        ┌─┴─┐  ┌──┐
──┴────────┤   │  │▓▓│ ◄── SHORT Signal!
           └───┘  └──┘
Cleaner structure, signal appears
```

**15-Minute View:**
```
Price
  │
  │      ╱╲
──┴─────╱──╲────────
       ╱    ╲
Still forming, no signal yet
```

### Confluence Example
```
═══════════════════════════════════════════════════════════
When 2+ timeframes signal at same time = HIGH PROBABILITY

                    [TF|Signal|Target]
                    [3m|SHORT |1.0938]  ◄─┐
                    [5m|SHORT |1.0935]  ◄─┼── All bearish!
                    [15m|SHORT|1.0930]  ◄─┘

                    🔴 🔴 🔴
                    TRIPLE CONFLUENCE
                    
This setup has 3x the confirmation!
═══════════════════════════════════════════════════════════
```

## 💡 Pro Tip Visualizations

### Stop Loss Placement
```
                         STOP LOSS
                    ─ ─ ─ ─ ─ ─ ─ ◄── 10% above sweep high
                    │
    SwingHigh ──────┤ ◄──── Sweep high (not here!)
                    │
                    ├──┐
                  ┌─┘  │
                  │    │  ◄──── ENTRY
                  └────┘   
                  
                    ─ ─ ─ ─ ─ ─ ─ ◄── TARGET (previous swing low)

Correct: Stop ABOVE the sweep, not AT the swing high
```

### Risk/Reward Visualization
```
                    │
                    │  STOP (risk = 10 pips)
                    │
    SwingHigh ──────┤
                    ├──┐
                  ┌─┘  │
                  │    │  ◄── ENTRY @ 1.0950
                  └────┘   
                         │
                         │  Reward = 15 pips
                         │
    ─────────────────────  ◄── TARGET @ 1.0935

R:R = 15:10 = 1.5:1 (Good!)
```

### Multiple Entries Strategy
```
                    │
    SwingHigh ──────┤
                    ├──┐
                  ┌─┘  │
                  │    │  ◄── ENTRY 1 (full position)
                  └────┘   
                         ┌─┐
                         │ │ ◄── ENTRY 2 (add to position)
                         └─┘     if pullback occurs

This allows for better average entry
```

## 🎯 Chart Reading Practice

### Can you spot the setup?

**Example 1:**
```
Price
  │          ┌──┐
  │      ┌───┤  │
  │  ┌───┤   └──┘
──┴──┤   │        ┌───┐
     └───┘        │▓▓▓│
                  └───┘

Answer: YES - Swing high swept, closed below, bearish rejection
```

**Example 2:**
```
Price
  │          ┌──────┐
  │      ┌───┤      │  
  │  ┌───┤   │      │
──┴──┤   └───┘      │
     └───┘          │
                  ┌─┘
                  │

Answer: NO - Closed above swing high, not a valid sweep
```

**Example 3:**
```
Price
  │
  │  ┌───┐   ┌──┐
──┴──┤   ├───┤  │
     └───┘   │  │
             └──┘
             │
           ┌─┘
           │

Answer: YES - Swing low swept, closed above, bullish rejection (LONG)
```

## 📱 Mobile App View

```
┌─────────────────────┐
│ EUR/USD     5m   ▼ │
├─────────────────────┤
│                     │
│   🔴 SHORT @ 1.0948│ ◄── Alert notification
│   Target: 1.0940   │
│   Timeframe: 5m    │
│                     │
│   [View Chart]     │
│   [Dismiss]        │
│                     │
└─────────────────────┘

Tap "View Chart" to see visual setup
```

## Summary Diagram

```
╔═══════════════════════════════════════════════════════════╗
║         NO CLOSE SWEEP + REJECTION STRATEGY               ║
╚═══════════════════════════════════════════════════════════╝

SHORT Setup:                      LONG Setup:
                                  
       │                                │
  ─────┤ Swing High              Swing Low ├─────
       │                                   │
       ├──┐ Sweep UP                  Sweep DOWN
     ┌─┘  │                                │
     │    │ Close Below              Close Above
     └────┘                          ┌────┐
        ┌──┐                         │    │
        │▓▓│ Bearish                 │  │ Bullish
        └──┘                         └──┴─┘
         ▼                               ▲
      ENTRY                          ENTRY
         │                               │
         │ Target:                       │ Target:
         ▼ Previous Low                  ▲ Previous High
      ─────                           ─────

╔═══════════════════════════════════════════════════════════╗
║  Key Elements:                                            ║
║  1. Identify swing high/low                               ║
║  2. Wait for price to sweep (wick beyond)                 ║
║  3. Confirm close stays inside (rejection)                ║
║  4. Next candle must be bearish/bullish                   ║
║  5. Enter on close of rejection candle                    ║
║  6. Target: Previous opposite swing                       ║
╚═══════════════════════════════════════════════════════════╝
```

---

## 📚 Next Steps

Now that you understand what the setups look like:

1. **Open TradingView** and add the indicator
2. **Scroll back in time** and find historical setups
3. **Verify each setup** matches the diagrams above
4. **Practice identifying** valid vs invalid setups
5. **Watch in real-time** as setups form

**Remember**: The indicator does the detection for you, but understanding the visual patterns helps you trade with confidence!
