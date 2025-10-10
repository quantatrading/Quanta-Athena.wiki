# Frequently Asked Questions (FAQ) for Quanta Athena

Welcome to the comprehensive FAQ section for Quanta Athena. This section aims to assist new and existing users by providing detailed answers to a range of common questions about setting up, configuring, and effectively using Quanta Athena in cryptocurrency trading.

## General Setup

### What is Quanta Athena?
Quanta Athena is an advanced cryptocurrency trading algorithm designed to optimise trading through automation and detailed technical analysis, suitable for novice traders.

### How do I obtain a Quanta Athena license?
Licenses can only be obtained on the [offical Quanta Trading website](https://www.quantatrading.co.uk).

## Configuration and Customisation

### How can I configure the trade limit to match my investment preferences?
Adjust the `TRADE_LIMIT` parameter within the basic strategy settings to set the amount of the base asset you wish to allocate. This helps manage risk and customise the trading size according to your investment strategy.

### How much capital should I use as the trade limit?
This is a difficult question to answer because the ideal trade limit depends on your trading style, goals, risk tolerance, and market conditions. However, understanding your trading persona and backtesting Athena with realistic settings can help you identify the optimal trade limit while managing drawdowns effectively.

The best approach is to **simulate Athena** over a representative period of data to evaluate how different trade limits impact performance, drawdown, and risk. By understanding the algorithm’s behaviour in various market conditions, you can set a trade limit that aligns with your financial goals.

### Can I start Quanta Athena with only quote balance?
It is best that you manage your quote balance before starting Athena. Quanta Athena should start with base balance only as it creates a wide ranging price averageing over time.

## Safety Features

### What is the impact of enabling Trend Protection?
Enabling `TREND_PROTECTION` helps prevent purchasing during a bearish trend, which can protect against significant losses during market downturns. It's especially useful in volatile markets. This means that no buy orders will be placed if active and price is in a macro down trend. Sell orders will continue to be posted at profitable opportunities.

## Performance and Troubleshooting

### Why aren't my trades executing?
Check the following:
- Ensure your API keys are correctly configured and have trading permissions.
- Verify that your `TRADE_LIMIT` and `MIN_VOLUME_TO_SELL` settings comply with the exchange's minimum trade requirements.
- Ensure there are no active safety settings preventing trades under current market conditions.
- Check your console logs for any exchange returns which typically contain codes or descriptions of why the exchange did not post your order - you can search or grep for `Posting`.

![image](https://github.com/user-attachments/assets/556aad51-c0b4-416d-a68b-d35f90f14419)
**Example of PM2 logs where `Posting` was searched for in a different strategy posting the order and the exchange returning a descriptive error.**

### What should I do if refresh speed is slow?
Cycle speed is complex and depends on variables such as how many pairs you are trading, how much order history do you have, what exchange delay and rate limit are you running.

Consider the following steps to understand cycle performance:

- The right hand side bar has [3 metrics](https://github.com/quantatrading/Quanta-Athena/wiki/5.-Algorithm-Metrics#operational-metrics) - `Refresh Speed`, `Code Proc Time` and `Last API Call`. `Code Proc Time` is the end to end time in seconds that Quanta Athena code took to run.
- `Refresh Speed` will naturally be much longer, this is normal and is the round trip for Gunbot core to get to the exchange, gather and process the data.
- Check your `DELAY` and `RATELIMIT` in Gunbot exchange settings.
- Websockets are in beta and will help with overall refresh speed. **Do your research before activating websockets, beta can come with unintended consequences.**

## Bugs & Features

### How do I request a new feature?
Features can be requested by completing the `Feature Request` [report](https://github.com/quantatrading/Quanta-Athena/issues/new/choose). Please include all supporting information with a clear and concise description of what the feature is, how it would work etc.

### How do I raise a bug fix?
Bug fixes can be raised by completing the `Bug Report` [report](https://github.com/quantatrading/Quanta-Athena/issues/new/choose). Bug reports must contain a concise description of what the observed problem is and must also contain a safeconfig, state file (both state.json and Athena-state.json) and logs (pm2 or whatever your favourite log capture is). **Bug reports raised without supporting information will not be progressed.**