# Quanta Athena Configuration Settings

Quanta Athena is designed to have very few operational parameters so that it operates effectively with minimal configuration. This document explains each setting available for Athena, describing its **Purpose** and **Impact** so traders can understand how to adapt the algorithm for their style and risk preferences.

---

## Pair Name

Before starting Athena, you must define the trading pair.

- **Pair Name (`PAIR_NAME`) - Default: USDT-BTC**  
  **Purpose:** Defines which pair Athena will trade. Gunbot uses the `BASE-QUOTE` format for consistency across exchanges.  
  **Impact:** Determines which asset balance grows.  
  - Example: `USDT-BTC` increases USDT balance.  
  - Example: `BTC-ETH` increases BTC balance.

---

## Basic Strategy Settings

These parameters define core elements of Athena’s strategy such as trade size, timeframe, and capital limits.

- **Trade Limit (`TRADE_LIMIT`) - Default: 0**  
  **Purpose:** Specifies the amount of base asset to allocate. Athena allocates this value to up three different orders, scaling in size.  
  **Impact:** Controls position size. Larger limits increase potential return but also raise exposure. Lower limits reduce risk but limit gains.

- **Max Capital Limit (`MAX_CAPITAL_LIMIT`) - Default: 5000**  
  **Purpose:** Sets the total capital that can be allocated to the trading pair.  
  **Impact:** When total allocation exceeds this value, Athena stops placing buy orders. Helps prevent overexposure.

- **Min Notional (`MIN_VOLUME_TO_SELL`) - Default: 11**  
  **Purpose:** Sets the minimum notional trade size allowed.  
  **Impact:** Ensures orders meet exchange requirements. Higher values reduce trade frequency. Lower values allow more frequent trades but risk rejections.

- **Ignore Trades Before (`IGNORE_TRADES_BEFORE`) - Default: 0**  
  **Purpose:** Ignores trades before a specified timestamp.  
  **Impact:** Excludes older data to focus analysis on recent market conditions. Use [currentmillis.com](https://currentmillis.com) to obtain the correct epoch timestamp.

---

## Athena Behaviour

These settings define Athena’s trade logic and how it reacts to market conditions.

- **Sell High (`SELL_HIGH`) - Default: true**  
  **Purpose:** Places sell orders only when the price is higher than the last sell.  
  **Impact:** Helps ensure profitable sells and avoids early exits during consolidations.

- **Buy Low (`BUY_LOW`) - Default: true**  
  **Purpose:** Places buy orders only when the price is lower than the last buy.  
  **Impact:** Maintains disciplined averaging and prevents clustering near the same price.

- **Allow Buys Above Break Even (`BUY_ABOVE_BEP`) - Default: false**  
  **Purpose:** Determines if Athena can buy above the current break-even price.  
  **Impact:** When disabled, Athena avoids accumulating at higher prices. This prevents increasing the average cost per unit.

---

## Back Testing

Backtesting allows traders to validate Athena’s performance on historical data. It can be used to fine tune parameters before live trading.

- **Starting Epoch (`BF_SINCE`) - Default: 1704067200000**  
  **Purpose:** Defines the starting point for backtesting using an epoch timestamp.  
  **Impact:** Controls the earliest date of data used in simulations. Useful for focusing on specific periods.

- **Ending Epoch (`BF_UNTIL`) - Default: 4070908800000**  
  **Purpose:** Defines the end point for backtesting.  
  **Impact:** Restricts testing to a chosen time window. Prevents future or irrelevant data from affecting results.

- **Deep Testing (`DEEP_TESTING`) - Default: false**  
  **Purpose:** Enables tick-level simulation using full trading history.  
  **Impact:** Produces higher accuracy but requires more time and system resources. Ideal for detailed strategy analysis.

Learn more in the [Gunbot Backtesting Guide](https://www.gunbot.com/support/guides/trading-logic-and-optimization/running-backtests/).

---

## Various

These options manage operational control, logging, and balance output.

- **Buy Enabled (`BUY_ENABLED`) - Default: true**  
  **Purpose:** Toggles buy operations.  
  **Impact:** When disabled, Athena will not place buy orders.

- **Sell Enabled (`SELL_ENABLED`) - Default: true**  
  **Purpose:** Toggles sell operations.  
  **Impact:** When disabled, Athena will not execute sell orders.

- **Stop After Full Sell (`STOP_AFTER_FULL_SELL`) - Default: false**  
  **Purpose:** Stops trading once all quote balance has been sold.  
  **Impact:** Prevents immediate re-entry after selling the entire position. Reactivate to resume trading.

- **Store Balances (`BALANCE_OUTPUT`) - Default: false**  
  **Purpose:** Saves account balance information on every cycle.  
  **Impact:** Produces JSON files in the `json` folder such as `binance-USDT-BTC-quanta-balances.json`. Useful for external analytics.

- **Verbose Mode (`VERBOSE`) - Default: false**  
  **Purpose:** Enables additional console logging for debugging.  
  **Impact:** Provides detailed output for troubleshooting. May increase console load.

---

## Quick Setup Checklist

1. Set `PAIR_NAME` to your desired trading pair (example: USDT-BTC).  
2. Define a `TRADE_LIMIT` that fits your portfolio.  
3. Set `MAX_CAPITAL_LIMIT` for safety.  
4. Enter the correct `MIN_VOLUME_TO_SELL` for your exchange.  
5. Enable both `BUY_ENABLED` and `SELL_ENABLED`.  
6. Optionally enable `BALANCE_OUTPUT` for balance logs.  
7. Use `VERBOSE: true` only when testing or diagnosing.

---

## Summary

| Category | Parameters |
|-----------|-------------|
| **Core Settings** | `TRADE_LIMIT`, `PERIOD`, `MIN_VOLUME_TO_SELL`, `MAX_CAPITAL_LIMIT`, `IGNORE_TRADES_BEFORE` |
| **Behaviour** | `BUY_LOW`, `SELL_HIGH`, `BUY_ABOVE_BEP` |
| **Testing** | `BF_SINCE`, `BF_UNTIL`, `DEEP_TESTING` |
| **Control** | `BUY_ENABLED`, `SELL_ENABLED`, `STOP_AFTER_FULL_SELL` |
| **Advanced** | `BALANCE_OUTPUT`, `VERBOSE` |

---

## Related Links

- [Quanta Athena Wiki Home](https://github.com/quantatrading/Quanta-athena/wiki)  
- [FAQ: General](https://github.com/quantatrading/Quanta-athena/wiki/FAQ:-General)  
- [Gunbot Backtesting Guide](https://www.gunbot.com/support/guides/trading-logic-and-optimization/running-backtests/)