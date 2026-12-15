# Week 1 Task

**Due:** Sunday night. Submit your notebook using the link shared in the group.

This week is about getting comfortable with real market data. By the end, you should be able to download stock prices, plot them, and say something sensible about how risky each stock was.

If you haven't yet, work through `week1_starter.ipynb` first. Everything you need for this task is explained there.

## What to do

1. **Pick your stocks.** Choose 3 to 5 stocks from different sectors, plus one market index (`^NSEI` for the Nifty 50, or `^GSPC` for the S&P 500). Try some we didn't use in the starter notebook. You can find tickers by searching on [Yahoo Finance](https://finance.yahoo.com).

2. **Get the data.** Download about 5 years of daily prices.

3. **Plot the prices.** Make one chart with the raw closing prices, and another with the normalised prices (the growth of ₹1 or $1) so you can compare the stocks fairly.

4. **Look at returns.** Compute daily returns and plot a histogram for one of your stocks. Find its best and worst days, then search the news to see if you can work out what happened on those days.

5. **Summarise.** Make a small table with the annual return and annual volatility of each stock.

6. **Write it up.** In 3 or 4 sentences, answer:
   - Which stock was the riskiest, and which was the calmest?
   - Did the stock with the highest return also have the highest risk?
   - How did your stocks behave during a big market event, like March 2020?

There are no right or wrong answers here. We care more about your reasoning than about the numbers.

## If you want more

These are optional. Try them if you finish early and are enjoying it.

- Plot the 30-day rolling volatility for all your stocks. When do they spike together?
- Find out which stocks move together. Compute the correlation of their returns with `returns.corr()` and show it as a heatmap.
- Compare Indian and US stocks. They trade on different holidays, so watch out for missing days when you combine them.

## Stuck?

Ask in the group. Paste the full error message and the code that caused it. No question is too basic.
