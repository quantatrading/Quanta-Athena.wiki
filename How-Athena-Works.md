# How Athena Works

Welcome to Quanta Athena’s inner workings. This guide explains how Athena analyses markets, derives signals and executes trades using live option data, volatility regimes and structural pricing models.  
The goal is to understand not just what Athena is doing but how and why it makes each decision.

---

## Risk, Responsibility and Safety

Trading requires careful planning, responsibility, and an understanding of the associated risks. While tools like Quanta's algorithms are designed to assist your trading, they do not guarantee specific results. Past performance is not indicative of future outcomes, and trading involves significant risk, including the potential loss of all invested capital. Technical issues such as software bugs, API errors, hardware failures, or downtime in third-party platforms and exchanges may also impact performance. Traders must be aware that these dependencies, including data accuracy and latency, are beyond Quanta’s control.

As a trader, you are fully responsible for the setup, configuration, and monitoring of the algorithm. Quanta provides the strategy as a tool, but all trading decisions remain at your discretion and risk. To minimise potential issues, it is strongly recommended to test the algorithm in a simulation, backtest or demo environment before using it with live funds. This testing phase ensures that the configuration aligns with your trading strategy and allows you to identify potential issues. Additionally, Quanta does not provide financial, investment, tax, or legal advice, and you should consult qualified professionals before making any investment decisions. Always trade responsibly and ensure compliance with the laws and regulations in your jurisdiction.

The digital currency market is the most volatile market in the world, managing your risk is as crucial as seeking profit.

---

## Core Concept: Option-Informed Market Structure

Athena’s foundation is the integration of option chain data into live trading.  
It continuously analyses the envelopes options expiry and computes real-time structural levels from option prices.  
Where most algorithms react to price action, Athena interprets *probability distributions* derived from implied volatility.

Each cycle, Athena:
1. Pulls call and put marks for the nearest strike to spot.  
2. Calculates implied volatility, delta, theta, gamma and vega for both sides.  
3. Runs Black Scholes models to calculate theoretical prices and probabilities.  
4. Derives volatility regime (Normal, High, Extreme).  
5. Adjusts order offsets, weights and refresh cadence based on regime.  
6. Applies capital, timer and BEP gating before posting orders.  

---

## The Black Scholes Layer

Athena’s analytical core uses the Black Scholes model to interpret the probability surface implied by option pricing.

The model uses:
- Spot price `S`
- Strike price `K`
- Time to expiry `T` (in years)
- Risk-free rate `r` (fixed at 0.04)
- Volatility `σ` from live mark data

From these inputs Athena computes:

\[
d_1 = \frac{\ln(S/K) + (r + 0.5\sigma^2)T}{\sigma\sqrt{T}}, \quad d_2 = d_1 - \sigma\sqrt{T}
\]

Then:

\[
C = S\Phi(d_1) - K e^{-rT}\Phi(d_2), \quad P = K e^{-rT}\Phi(-d_2) - S\Phi(-d_1)
\]

- **Call ITM Probability:** \( \Phi(d_2) \)  
- **Put ITM Probability:** \( 1 - \Phi(d_2) \)

Athena extends this to estimate expected move and expiry boundaries:

- **Call IV Expiry Level:** \( S \cdot e^{\sigma_{call}\sqrt{T}} \)  
- **Put IV Expiry Level:** \( S \cdot e^{-\sigma_{put}\sqrt{T}} \)  
- **Upper Straddle:** \( S + (C + P) \)  
- **Lower Straddle:** \( S - (C + P) \)

These derived levels define structural zones that guide target selection and inform volatility-driven spacing.

---

## Signal Generation Process

Athena’s trade logic is modular and adaptive. Each decision is made through layered analysis.

### Confluence Scoring

Athena generates a confluence score combining:
- Put to call mark ratio  
- Implied volatility skew (put IV minus call IV)  
- Delta imbalance  
- Break-even distance  

This score classifies sentiment as **Bullish**, **Bearish**, or **Neutral**, setting the trade direction.

### Timing Gates and Cooldowns

To avoid overtrading, Athena enforces timers:
- `BUY_TRADE_TIMER` limits how often new buys can post.  
- `SELL_TRADE_TIMER` controls sell frequency.  
- Backtesting and simulation modes override timers for deterministic replay.  

---

## Dynamic Volatility Regimes

Athena measures IV delta (difference between call and put implied volatility).  
This defines how aggressively it will post orders and how fast it refreshes option data.

| Regime | IV Delta | Refresh Interval | Order Weight | Offset Width |
|---------|-----------|------------------|---------------|---------------|
| Normal | ≤ 0.02 | ~60 minutes | 100% | Tight |
| High | > 0.02 | ~3 minutes | 50% | Moderate |
| Extreme | > 0.05 | ~1 minute | 25% | Wide |

Volatility regime influences three key systems:
1. **Layer Weights:** Capital distribution per target.  
2. **Order Offsets:** Distance from structural levels.  
3. **Refresh Cadence:** How often option marks are updated.

When the regime changes, Athena cancels open orders, resets timers and rebuilds targets using the new volatility parameters.

---

## Real-Time Adjustments

### Offsets
Offsets define the distance between spot and order price.  
They expand or contract dynamically based on volatility regime and implied skew.

- In calm conditions, offsets are narrow for precision fills.  
- Under stress, they widen to reduce adverse selection risk.  

### Weights
Weights determine the percentage of the trade limit allocated per order layer.  
They are scaled in real time by regime-based multipliers.  
Athena continuously shifts these weights to maintain risk symmetry between long and short exposure.

---

## Order Placement Workflow

1. **Proximity Filter:** Ensures new orders respect `PROXIMITY_PERC` around recent fills.  
2. **BEP Gating:** Prevents buys above break-even when bags exist (unless `BUY_ABOVE_BEP` is true).  
3. **Capital Check:** Stops buys when total exposure exceeds `MAX_CAPITAL_LIMIT`.  
4. **Timer Check:** Blocks rapid reposts based on configured cooldowns.  
5. **Venue Constraints:** Enforces minimum notional per trade.  
6. **Post Mode:** Uses post-only when enabled.  
7. **Overlap Guard:** Avoids stacking orders too closely across layers.

---

## Safety and Capital Discipline

Athena includes several controls to protect against excessive exposure.

- **Max Capital Limit:** Caps per-pair allocation.  
- **Soft Reduction:** Gradual trimming when exposure is high.  
- **Stop After Full Sell:** Pauses strategy after all quote has been sold.  
- **Buy/Sell Toggles:** Manual controls to suspend one side.  
- **Min Notional Validation:** Prevents small or invalid orders.  

---

## Cycle Structure

Each strategy loop follows a precise sequence:

1. Load market and account data.  
2. Fetch latest option chain marks.  
3. Compute Black Scholes levels and ITM probabilities.  
4. Determine volatility regime and update dynamic parameters.  
5. Apply safety filters and timers.  
6. Post new buy and sell orders.  
7. Update sidebar metrics and chart targets.  
8. Save updated state JSON for persistence.

---

## Sidebar Telemetry and Visual Outputs

Athena’s sidebar presents key runtime metrics for situational awareness:

- **Profit:** Realised, unrealised, daily and annualised returns.  
- **Projections:** Volatility regime, bias, expected move, order offset and weight.  
- **Chain:** Option mark data, IVs, deltas, thetas, gammas and vegas.  
- **Operational:** Cycle timing, refresh speed, and last API call timestamp.  

Chart overlays display:
- Option expiry bounds and straddle bands.  
- Black Scholes derived price corridors.  
- Estimated spot from put-call parity.  
- Current break-even and order targets.  

---

## Persistence and Recovery

Athena maintains continuity across cycles using state files:

- Last option mark refresh time.  
- Last buy and sell post times.  
- Active volatility regime and offset multipliers.  
- Break-even price and realised PnL.  

If data becomes stale or API requests fail, Athena pauses order posting, logs the issue and resumes once fresh data arrives.  
On regime change, it cancels and rebuilds all open orders for consistency.

---

## Recommended Reading Path

1. Review [Configuration Settings](https://github.com/quantatrading/Quanta-athena/wiki/Configuration) to understand key parameters.  
2. Study [Algorithm Metrics](https://github.com/quantatrading/Quanta-athena/wiki/Algorithm-Metrics) for telemetry interpretation.  
3. Backtest using varied market conditions to confirm expected behaviour.  
4. Observe verbose output to verify logic and order spacing in real time.

---