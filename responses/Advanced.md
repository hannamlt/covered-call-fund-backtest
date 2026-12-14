# PS5 Advanced responses

**Central question:** Does a covered call fund beat holding the shares, and
what does it give up?

Write a few sentences for each lettered part, and label each part with its
letter. Cite numbers from `results/Report.md`, and give growth rates in 1/yr.
Put your answer between each question's `<!-- answer-N:start -->` and
`<!-- answer-N:end -->` markers, in place of the TODO.

## 1. What does the model predict?

**a. What do you predict?** Answer before you write any code; accuracy is not
graded. On how many of the 29 tickers will the fund grow faster than holding
the shares over the seven months? Will the market premiums (the calls' mid
prices in the data) be larger or smaller than the model's premiums at the
historical volatility? Will the collar fund
grow faster or slower than the covered call fund? Why?

**b. What does the fund give up in the model?** In **The fund and holding the
shares in the model**, use the row **Fund, implied volatility**. Compare this
row with the row for holding the shares: the average mean growth rate and the
average probability of a negative growth rate. What is the average probability
that the fund beats holding the shares? Then use **Strike choice in the model**:
how do these numbers change as the target strike rises from 1.00 to 1.10 times
the share price, and why?

**c. Which volatility gives premiums closer to the market premiums?** In
**Premiums: model and market**, which volatility gives premiums closer to the
market premiums, on average? Name one ticker where the premium at the historical
volatility is far from the market premium. Explain the difference using that
ticker's historical volatility and implied volatility.

<!-- answer-1:start -->
**a. Prediction (written before any code).** I predict that the fund will grow
faster than holding the shares on about 10 of the 29 tickers. A call with delta
near 0.25 is exercised roughly one month in four, and the training data show
strong upward drifts, so I expect the market to rise over the seven months. In a
rising market, the gains given up above the strike should outweigh the premiums
on most tickers; the fund should win mainly on tickers that move sideways or
fall. I expect the market premiums to be larger than the model's premiums at
the historical volatility, because implied volatility usually exceeds realized
volatility (buyers of options pay for protection). I expect the collar fund to
grow more slowly than the covered call fund: a 0.10-delta put pays only after a
large fall, which should be rare in a rising market, so most months the put's
cost is a pure drag on the premium income.

**b. What the fund gives up in the model.** With the calls priced at the
implied volatility, the fund's average mean growth rate is 0.348 1/yr against
0.435 1/yr for holding the shares, so the model expects the fund to give up
about 0.09 1/yr of growth. In exchange, the fund's average probability of a
negative growth rate is slightly lower, 17.6% against 19.1%, because the
premiums cushion small falls. The average probability that the fund beats
holding the shares is only 38.7%. In **Strike choice in the model**, as the
target strike rises from 1.00 to 1.10 times the share price, the average
difference in growth rate (fund minus holding) shrinks from -0.197 to -0.077
1/yr, the probability of beating holding rises from 29.2% to 45.7%, and the
probability of negative cash falls from 74.2% to 43.1%. A higher strike brings
in a smaller premium but is exercised less often and caps less of the upside.
Because the simulated drifts are large (the training data come from a strong
year), the upside the fund gives up is worth more than the premium, so the
fund gives up less when it sells further out of the money. The probability of a
negative growth rate rises slightly (16.4% to 17.6%), because the smaller
premium cushions less of a fall.

**c. Which volatility matches the market.** The implied volatility does: on
average the model premium is 1.42% of the share price at the implied volatility
against a market premium of 1.43%, while the historical volatility gives 1.31%
(average absolute gap of about 0.05 versus 0.47 percentage points). This is
expected, because the implied volatility is by definition the volatility at
which a pricing model reproduces the market price. UNH is far off: the model
premium at the historical volatility is 3.20% of the share price against a
market premium of 1.34%. UNH's historical volatility, 0.541, reflects the large
fall in its share price during the training year, while the market priced the
call at an implied volatility of only 0.355; the market expected the stock to be
much calmer than its past year. (CVX shows the opposite gap: 0.36% at a
historical volatility of 0.237 versus 0.81% at an implied volatility of 0.306.)
<!-- answer-1:end -->

## 2. What happened?

**a. Why did the fund beat holding the shares on some tickers but not on
others?** On how many tickers did the fund beat holding the shares, and on how
many did the model expect the fund to beat holding the shares? The sentence
above the **Simulation versus real** table gives both numbers. Using **Each
ticker**, how do the tickers where the fund beat holding the shares differ from
the tickers where the fund did not? Cite the holding growth rates and the months
called away (the months the calls were exercised).

**b. On which tickers was the result far from the simulated results?** In
**Simulation versus real**, name the two tickers whose model percentile is
nearest 0% or 100%. Using their holding growth rates in **Each ticker**, how did
the share prices of those two tickers differ from what the model's drift and
volatility would produce? What does that say about the drift and volatility
estimated from the training data? The model prices each simulated
call at the call's implied volatility, not at the mid price in the data. Could
the difference between those two premiums also explain those percentiles?

<!-- answer-2:start -->
**a. Where the fund won.** The fund beat holding the shares on 10 of the 29
tickers; adding the model's probabilities gives 10.9, so the count is close to
what the model expected. The winners are the tickers whose shares went
sideways or fell: their average holding growth rate is 0.045 1/yr against 0.540
1/yr for the 19 losers, and their calls were exercised on 1.4 months on
average against 2.4. AVGO (holding -0.340 1/yr, 0 months called away) and GOOG
(holding -0.319 1/yr, 1 month called) are typical winners: the fund kept every
premium and gave up no gains. The losers include the strongest rallies, MRNA
(holding 2.624 1/yr, 3 months called) and AMD (holding 1.263 1/yr, 3 months
called), where the gains above the strike far exceeded the premiums. The size
of the move above the strike matters as much as the count: QCOM was called
away only once but lost 0.334 1/yr to holding, because its share price rose
from 133.02 to 201.57 USD/share in the first month against a 145 USD/share
strike.

**b. Results far from the simulation.** The two tickers with percentiles
nearest 0% and 100% are QCOM (about 0.0%; model probability of beating holding
96.3%) and AVGO (99.7%; model probability 26.9%). QCOM's training data gave a
drift of only 0.041 1/yr and a volatility of 0.326, yet its holding growth rate
was 0.379 1/yr, driven by a 52% rise in one month, a move of roughly four
standard deviations for that volatility. AVGO's training data gave a drift of
0.884 1/yr, but its shares fell, a holding growth rate of -0.340 1/yr, so its
calls were never exercised. Both cases show that a drift estimated from one
year of past prices is a very noisy guess of the next seven months' drift (its
standard error is about the size of the volatility itself), and that the GBM
volatility understates the jumps a single stock can make. The premium
difference cannot explain these percentiles: the model premiums at the implied
volatility are within a few hundredths of a percent of the mid prices on
average, a gap worth less than 0.01 1/yr of growth, while the
real fund-minus-holding differences were -0.334 and +0.260 1/yr. The share
prices, not the premiums, put these tickers in the tails.
<!-- answer-2:end -->

## 3. What can we conclude?

**a. Did the fund beat holding the shares?** In **Growth rates and benchmarks**,
compare the fund with holding the shares, SPY, and cash: the average, median,
lowest, and highest growth rate. What did the fund give up by selling calls,
and what did the fund receive? How much lower is the fund's average growth rate
when the fund sells at the bid instead of the mid price? Was your prediction in
part 1a right?

**b. Why are seven months weak evidence?** All 29 funds ran over the same
seven months. Using the SPY row, describe how the stock market moved over these
dates. Give two reasons why one seven-month period shared by all 29 funds is
weaker evidence than 29 separate seven-month periods would be.

**c. Did buying the puts raise the fund's growth rate?** In **Advanced: the
collar fund**, how many months did a put pay in total over the tickers, and what
was the average put cost? Compare the collar fund's growth rates with the growth
rates of the covered call fund and of holding the shares, and with the row
**Collar fund, implied volatility** in **The fund and holding the shares in the
model**. In what kind of seven-month period would the collar fund have a higher
growth rate than the covered call fund?

<!-- answer-3:start -->
**a. Did the fund beat holding?** No, not on average. At mid prices the
fund's growth rate averaged 0.247 1/yr (median 0.179, lowest -0.505 for INTC,
highest 1.731 for MRNA), against 0.369 1/yr for holding the shares (median
0.197, lowest -0.340 for AVGO, highest 2.624 for MRNA), 0.165 1/yr for SPY
(median 0.177), and 0.037 1/yr for cash. The fund beat holding on 10 of 29
tickers and grew faster than SPY on average. By selling calls, the fund gave up
the gains above the strikes, which were large in this rising market; in return
it received premiums of about 1.4% of the share price per month, which narrowed
its spread of outcomes (its highest growth rate is far below holding's) but did
not protect it from falls (INTC's -0.505 1/yr is below holding's 0.018). Selling
at the bid lowers the average growth rate by about 0.020 1/yr, to 0.226 1/yr,
and the fund then beats holding on only 7 tickers. My prediction was right on
all three counts: the fund beat holding on 10 tickers, exactly my guess; the
market premiums (1.43% on average) were larger than the model's at the
historical volatility (1.31%), although not on every ticker (UNH, AMD, NVDA, QQQ,
and SPY go the other way); and the collar fund grew more slowly (below).

**b. Why seven months are weak evidence.** SPY rose over these dates, from
686.0 USD on April 13 to 755.7 USD on October 30 (a growth rate of 0.177 1/yr,
about 10% in seven months), with a peak of 779.1 USD on October 6 and a small
pullback by November 6 (0.089 1/yr for the rolls that started April 15 and
ended November 6). First, all 29 funds share this one market path: their share
prices are correlated through the common market factor, so the 29 results are
not 29 independent draws, and a covered call strategy tested in one bull market
is really one observation of how the strategy does in a bull market. Second,
one seven-month window samples only one level of volatility and one market
regime, and outcomes are driven by a few large monthly moves (QCOM, MRNA, AMD);
29 separate periods would include falling, flat, and volatile markets, where
covered calls tend to look better, and would let us estimate how often the
fund wins rather than how it did once.

**c. Did buying the puts help?** The puts paid in only 11 of the 203 months in
total (WFC twice, nine other tickers once), while costing on average 0.58% of
the share price per month, about 40% of the call premium. The collar fund's
average growth rate was 0.225 1/yr, below the covered call fund's 0.247 1/yr
and holding's 0.369 1/yr; it beat the covered call fund on only 4 tickers (BAC,
GOOG, INTC, WFC) and beat holding on 9. This matches the model, where the row
**Collar fund, implied volatility** has an average mean growth rate of 0.306
1/yr, below the covered call fund's 0.348, with a lower probability of beating
holding (28.1%). The collar wins when the floor matters: INTC, whose crash month
the put absorbed, grew at 0.109 1/yr in the collar fund against -0.505 1/yr in
the covered call fund. The collar fund would have a higher growth rate than the
covered call fund in a falling or crash-prone seven-month period, with several
monthly drops below the put strikes (about 10% below the share price), large
enough for the put payoffs to exceed the premiums paid for the puts.
<!-- answer-3:end -->
