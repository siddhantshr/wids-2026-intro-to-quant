# Week 2 Task

**Due:** Sunday night. Submit your notebook using the link shared in the group.

This week is about patterns: how to spot them, and how to check whether they mean anything. By the end, you should have an opinion on how predictable your stock really is, with numbers to back it up.

If you haven't yet, work through `week2_starter.ipynb` first. Everything you need for this task is explained there.

## What to do

1. **Plot the moving averages.** Pick one stock, ideally one of yours from Week 1. Download at least 5 years of daily prices, and plot the closing price with its 20, 50 and 200-day moving averages.

2. **Describe the trends.** Find one uptrend, one downtrend and one sideways period, and write down the rough dates. Pick one point where the trend changed. Roughly how many days later did the 50-day average turn?

3. **Check whether the past helps.** Calculate the correlation between today's return and yesterday's return. Then do the same for the size of the returns, using `.abs()`. What is the difference telling you?

4. **Play "real or random?"** Create 3 fake stocks with the same average return and volatility as yours. Plot them next to the real one without labels, and ask a friend to pick the real one. Did they get it right?

5. **Try to predict tomorrow's price.** Compare two predictions: today's price, and the average of the last 20 days. Which one has the smaller average error? Remember to use `shift(1)`, so you never use information from the day you are predicting.

6. **Write it up.** In 4 or 5 sentences, answer:
   - What patterns did you see in your stock?
   - Which of them do you think are real, and which could be luck?
   - Would you bet your own money on any of them? Why or why not?

"I found nothing that predicts the price" is a perfectly good answer, as long as you show how you checked.

## Short on time?

If you are still catching up on Python or Week 1, do steps 1, 2 and 6 first. Come back to steps 3 to 5 before Week 3 if you can.

## If you want more

These are optional.

- Try an exponential moving average with `close.ewm(span=20).mean()`. It gives more weight to recent days. Does it react faster than the normal 20-day average?
- Check whether some days of the week have better average returns, using `returns.groupby(returns.index.dayofweek).mean()` (0 is Monday). Then split your data into two halves and check each one. Does the same day still win?
- Repeat step 3 for a few more stocks. Are any of them more predictable than the others?

## Stuck?

Ask in the group. Paste the full error message and the code that caused it. No question is too basic.
