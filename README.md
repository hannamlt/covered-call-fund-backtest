# PS5: Does a Covered Call Fund Beat Holding Its Shares?

*CHEME 5660 · Cornell University · Fall 2026 · Advanced track · Julia*

A simulated covered-call fund on 29 tickers. Each month the fund sells a call at about 0.25 delta against its shares and collects the premium. The fund runs for seven months on real 2026 option prices (April–October) and is compared against holding the shares, SPY and cash. A collar variant also buys a 0.10-delta put. Black–Scholes model premiums, at historical and at implied volatility, are compared against market premiums.

## What I implemented (`src/Advanced.jl`)

| Function | What it does |
|:--|:--|
| `call_premium` | Black–Scholes call premium at a chosen volatility |
| `covered_call_month` | One month of the fund: sell the call, settle at expiry, roll |
| `growth_rate` | Annualized growth rate of a wealth path |
| `put_premium` | Black–Scholes put premium |
| `collar_month` | One month of the collar fund (short call + long put) |

## Key results

- **The model predicts a trade-off.** At implied volatility, the fund's expected growth rate is 0.35/yr against 0.44/yr for holding. In exchange the probability of a negative growth rate drops slightly (17.6% against 19.1%). The average probability of beating holding is only 38.7%.
- **The backtest agrees.** The fund beat holding on **10 of 29 tickers**, against 10.9 expected by the model. Winners were stocks that went sideways or fell (AVGO, GOOG). Losers were the strong rallies (MRNA, AMD), where the gains given up above the strike far exceeded the premiums.
- **On average, holding won.** Mean growth was 0.25/yr for the fund, 0.37/yr for holding, 0.17/yr for SPY and 0.04/yr for cash. Selling at the bid lowers the fund to 0.23/yr and 7 wins. The collar grew more slowly still.
- **Seven months is weak evidence.** SPY rose about 10% over the period, a regime that structurally favours holding.

My pre-registered predictions (10 winners, market premiums above the historical-volatility model, collar slower than covered call) all held. Full analysis in [`responses/Advanced.md`](responses/Advanced.md).

## Repository layout

```
src/Advanced.jl          my implementation
responses/Advanced.md    full written analysis (3 questions)
data/                    option trades, strike increments, parameters, benchmark
docs/                    the assignment's mathematical companion (PDF)
ASSIGNMENT.md            original assignment statement
```

## Run it

Requires Julia 1.12. The checker writes its results to `results/`.

```bash
julia --project=. --startup-file=no -e 'using Pkg; Pkg.instantiate()'
julia --project=. --startup-file=no check_submission.jl
```

## Credits

Assignment, data, support code, tests, mathematical companion and the `VLQuantitativeFinancePackage` are by Prof. Jeffrey Varner (Varner Lab, Cornell). My contribution is the implementation in `src/Advanced.jl` and the analysis in `responses/Advanced.md`.
