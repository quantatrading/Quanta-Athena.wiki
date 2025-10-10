# Quanta Athena Algorithm Metrics


The **Quanta Athena Algorithm Metrics** page provides a full overview of the data displayed in the GUI sidebar.  
These metrics represent real-time telemetry that captures how Athena interprets and adapts within the market environment.

Each value shown in the sidebar reflects a direct component of Athena’s internal state or external analytical layer.  
Profit metrics measure realised and unrealised returns. Projection metrics translate options-derived probabilities into trading context. Chain metrics provide a transparent readout of the active option chain used for volatility and bias calculations. Operational metrics record system responsiveness, timing precision and data freshness.

Together, these metrics form a comprehensive picture of Athena’s ongoing decisions — showing not only *what* the algorithm is doing but *why* it is doing it.  
By reviewing these values, traders gain visibility into trade cadence, volatility conditions, structural probabilities and capital performance in one unified display.

---

## Profit Metrics

These metrics show realised results, open position performance and efficiency of capital utilisation.

### Realised Profit
- **Purpose:** Displays the total profit from completed trades after fees.  
- **Impact:** Confirms how much net profit has been secured and booked.

### Unrealised Profit
- **Purpose:** Shows the current profit or loss on open positions based on live mark prices.  
- **Impact:** Helps gauge whether to hold or reduce existing positions.

### Total Profit
- **Purpose:** Combines realised and unrealised profit into a single figure.  
- **Impact:** Provides an overall snapshot of the pair’s performance.

### Daily Profit per $1,000 (DP1k)
- **Purpose:** Measures realised profit per day normalised to $1,000 of average capital used.  
- **Impact:** Allows comparison between pairs or strategies on a like-for-like basis.

### Adjusted Daily Profit per $1,000 (DP1k Adj)
- **Purpose:** Scales DP1k based on actual average capital deployed.  
- **Impact:** More accurate reflection of live performance relative to utilised funds.

### Annualised Return on Capital (ROC)
- **Purpose:** Annualises realised profit versus the normalised capital window.  
- **Impact:** Useful for comparing Athena’s performance to other investment returns.

### Monthly Earnings
- **Purpose:** Projects monthly realised profit from the current DP1k Adj value.  
- **Impact:** Aids short-term planning and expected cash flow estimation.

### Earnings to Capital Ratio (ECR)
- **Purpose:** Shows yearly profit divided by normalised capital.  
- **Impact:** Indicates the velocity of capital turnover within the strategy.

### Yearly Earnings
- **Purpose:** Projects yearly profit based on current daily averages.  
- **Impact:** Helps in long-term forecasting and capital planning.

---

## Projections

These metrics show Athena’s option-informed forward view of market structure.

### Volatility
- **Purpose:** Identifies the current volatility regime based on call and put implied volatility.  
- **Impact:** Adjusts order density and refresh rate in volatile conditions.

### Price Bias
- **Purpose:** Measures directional skew using the relationship between call and put marks.  
- **Impact:** Indicates whether sentiment leans bullish, neutral, or bearish.

### Skew State
- **Purpose:** Classifies IV delta as Normal, High, or Extreme.  
- **Impact:** High skew reduces order size and increases offset to control exposure.

### Call ITM Probability
- **Purpose:** Probability that price will finish above the call strike by expiry.  
- **Impact:** Used to inform confidence in upward targets.

### Expected Move Percent (EPM%)
- **Purpose:** Expresses the probabilistic move range between current spot and expiry.  
- **Impact:** Helps position sizing and defines expected volatility corridor.

### Put ITM Probability
- **Purpose:** Probability that price will finish below the put strike by expiry.  
- **Impact:** Helps assess downside risk and potential drawdown.

### Order Offset
- **Purpose:** Percentage distance from target reference used when posting orders.  
- **Impact:** Widens during volatility to avoid adverse fills.

### Expected Move Price (EPM)
- **Purpose:** Projected price level based on EPM% applied to spot.  
- **Impact:** Reference for likely high or low boundaries before expiry.

### Order Weight
- **Purpose:** Scales the size of each order layer based on volatility regime.  
- **Impact:** Reduces exposure in high or extreme volatility phases.

---

## Option Chain Metrics

These values display key data extracted from the active option chain that Athena uses for its projections.

### Call Mark
- **Purpose:** Current mark price of the selected call option.  
- **Impact:** Used to derive expected move and parity conditions.

### Strike Price
- **Purpose:** Option strike closest to current spot.  
- **Impact:** Core anchor for implied probability and structural calculations.

### Put Mark
- **Purpose:** Current mark price of the selected put option.  
- **Impact:** Used alongside the call mark for volatility and bias measurements.

### Call Delta
- **Purpose:** Sensitivity of call price to spot movement.  
- **Impact:** Helps determine directional bias strength.

### Symbol
- **Purpose:** Shows the full contract code for the selected option.  
- **Impact:** Useful for audit and data verification.

### Put Delta
- **Purpose:** Sensitivity of put price to spot movement.  
- **Impact:** Indicates downside protection strength.

### Call IV
- **Purpose:** Implied volatility for the call option.  
- **Impact:** Feeds volatility regime and probability calculations.

### IV Delta
- **Purpose:** Absolute difference between call IV and put IV.  
- **Impact:** Quantifies volatility skew and regime classification.

### Put IV
- **Purpose:** Implied volatility for the put option.  
- **Impact:** Provides risk perspective for downside scenarios.

### Call Theta
- **Purpose:** Time decay value for the call option.  
- **Impact:** Assists timing of exits near expiry.

### Days to Expiry
- **Purpose:** Days remaining until the current option expiry.  
- **Impact:** Scales probability and influences aggressiveness of trade placement.

### Put Theta
- **Purpose:** Time decay for the put option.  
- **Impact:** Guides timing of new entries when decay is steep.

### Call Gamma
- **Purpose:** Rate of change of call delta.  
- **Impact:** Highlights areas of convexity risk.

### Sentiment
- **Purpose:** Discrete summary of the current market bias based on options data.  
- **Impact:** Quick indicator for algorithm direction preference.

### Put Gamma
- **Purpose:** Rate of change of put delta.  
- **Impact:** Highlights risk of acceleration in downside moves.

### Call Vega
- **Purpose:** Sensitivity of call price to changes in volatility.  
- **Impact:** Measures how volatility shocks affect upside trades.

### Mark Refresh
- **Purpose:** Timestamp of the latest options data update.  
- **Impact:** Confirms data freshness for calculations.

### Put Vega
- **Purpose:** Sensitivity of put price to changes in volatility.  
- **Impact:** Indicates potential volatility-driven shifts in downside pricing.

---

## Operational Metrics

These metrics verify the timing and responsiveness of Athena’s internal processes.

### Refresh Speed
- **Purpose:** Time taken for a full strategy loop including delays.  
- **Impact:** Detects slow cycles that may delay order posting.

### Code Processing Time
- **Purpose:** Duration of the core algorithm execution excluding API waits.  
- **Impact:** Helps identify optimisation opportunities.

### Last API Call
- **Purpose:** Timestamp of the most recent request to the exchange or options endpoint.  
- **Impact:** Confirms that Athena is polling data at expected intervals.

---

## Sidebar Data Source

Athena produces all sidebar metrics from live calculations and mark data:

- Profit metrics are derived from realised and unrealised PnL.  
- Projections come from Black-Scholes outputs using live option marks.  
- Option chain metrics come from the nearest strike of the next Friday expiry.  
- Operational metrics are recorded from internal timestamps and cycle timers.

---

## Related Pages

- [Configuration Settings](https://github.com/quantatrading/Quanta-Athena/wiki/Configuration)  
- [Athena Overview](https://github.com/quantatrading/Quanta-Athena/wiki)