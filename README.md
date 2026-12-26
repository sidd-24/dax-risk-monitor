# DAX Risk Monitor

![tests](https://github.com/sidd-24/dax-risk-monitor/actions/workflows/tests.yml/badge.svg)
![refresh](https://github.com/sidd-24/dax-risk-monitor/actions/workflows/refresh.yml/badge.svg)

How much can a portfolio of German blue chips lose in a bad week, and which risk model would have told you in time? This project forecasts the weekly 99 % Value-at-Risk of a portfolio of 15 DAX stocks with four models. It backtests them over 20 years, including the 2008 crisis, the euro crisis, COVID and the 2022 energy shock, with the tests a bank regulator uses.

## Current risk

<!-- SNAPSHOT:START -->
*Week ending 2026-12-23. Updated automatically every week.*

| Next week's 99 % VaR | Loss on a EUR 1m portfolio |
|---|---:|
| Historical simulation | EUR 78,391 (7.8%) |
| EWMA (RiskMetrics) | EUR 54,334 (5.4%) |
| GARCH(1,1), Student-t | EUR 65,971 (6.6%) |
| Filtered historical simulation | EUR 64,967 (6.5%) |

| Stock | Sector | Volatility | Beta | Share of risk | Sharpe | Max drawdown |
|---|---|---:|---:|---:|---:|---:|
| Infineon | Semiconductors | 50% | 1.49 | 10.0% | 0.42 | -97% |
| Deutsche Bank | Banks | 34% | 1.48 | 9.9% | 0.17 | -92% |
| Siemens | Industrials | 29% | 1.40 | 9.3% | 0.46 | -63% |
| BMW | Autos | 31% | 1.39 | 9.2% | 0.36 | -61% |
| Bayer | Pharma | 44% | 1.33 | 8.8% | 0.34 | -82% |
| Mercedes-Benz | Autos | 26% | 1.32 | 8.8% | 0.31 | -76% |
| Adidas | Consumer | 32% | 1.27 | 8.5% | 0.41 | -68% |
| BASF | Chemicals | 26% | 1.11 | 7.4% | 0.36 | -58% |
| Allianz | Insurance | 21% | 0.88 | 5.8% | 0.50 | -73% |
| SAP | Software | 41% | 0.82 | 5.5% | 0.45 | -50% |
| Henkel | Consumer | 24% | 0.69 | 4.6% | 0.41 | -54% |
| Deutsche Telekom | Telecom | 26% | 0.54 | 3.6% | 0.38 | -39% |
| Munich Re | Insurance | 19% | 0.53 | 3.5% | 0.60 | -44% |
| RWE | Utilities | 29% | 0.44 | 2.9% | 0.29 | -84% |
| E.ON | Utilities | 24% | 0.32 | 2.1% | 0.27 | -75% |
<!-- SNAPSHOT:END -->

## Backtest: which model would have been right?

Every model forecasts next week's 99 % VaR using only the data available at the time. A loss larger than the forecast is an *exception*. A correct 99 % model should have about 1 exception per 100 weeks.

<!-- BACKTEST:START -->
*2007-01-19 to 2026-12-23: 1,041 weeks, so a correct model has about 10.4 exceptions. Updated automatically every week.*

| Model | Exceptions | Kupiec test (5 %) | Time in Basel green zone | Average VaR | Loss in exception weeks |
|---|---:|---|---:|---:|---:|
| Historical simulation | 25 | ❌ rejected (p < 0.001) | 45% | 7.3% | 1.65× VaR |
| EWMA (RiskMetrics) | 21 | ❌ rejected (p = 0.004) | 77% | 6.7% | 1.60× VaR |
| GARCH(1,1), Student-t | 21 | ❌ rejected (p = 0.004) | 70% | 6.7% | 1.49× VaR |
| Filtered historical simulation | 17 | ✅ not rejected (p = 0.060) | 95% | 7.8% | 1.58× VaR |
<!-- BACKTEST:END -->

![Backtest](docs/backtest.png)

**What the backtest showed** (data to 18 December 2026; the table above updates every week, this text does not):
- **Every model underestimates risk to some degree.** All four have more exceptions than expected. Weekly stock returns have fatter tails than the models assume, and all four were caught out in 2007–08.
- **Historical simulation fails worst.** A two-year window forgets the last crisis: by 2014 its window held only calm weeks, and it spent less time in the regulator's green zone than any other model.
- **The normal distribution is too thin.** EWMA reacts quickly to rising volatility but assumes normally distributed returns, so it still has far more exceptions than expected.
- **Filtered historical simulation passes, but only just.** It combines EWMA's fast reaction with the real, fat-tailed shape of past shocks. It is the only model the Kupiec test does not reject (p = 0.060, close to the 5 % limit), and it spends the most time in the green zone. The price: the highest average VaR, so a bank using it would hold the most capital.
- **When VaR is exceeded, the loss goes well beyond it** (last column of the table). That's why regulators moved from VaR to Expected Shortfall.

![Exceptions per year](docs/exceptions_by_year.png)

The fourth model was added after the first three failed the backtest. Its result therefore comes from the same 20 years it was chosen on, not from a separate test period.

## The portfolio

An equal-weight portfolio of 15 DAX companies with full history back to 2005, rebalanced weekly:
- **Tech and industrials:** SAP, Siemens, Infineon.
- **Financials:** Allianz, Munich Re, Deutsche Bank.
- **Autos and chemicals:** Mercedes-Benz, BMW, BASF.
- **Pharma and consumer:** Bayer, Adidas, Henkel.
- **Telecom and utilities:** Deutsche Telekom, RWE, E.ON.

<!-- PORTFOLIO:START -->
| 2005-01-21 to 2026-12-23 | |
|---|---:|
| Return per year | 10.8% |
| Volatility per year | 21.5% |
| Sharpe ratio (vs ECB rate) | 0.52 |
| Maximum drawdown | -58% |
| Worst week | -24.9% (week to 2008-10-10) |
<!-- PORTFOLIO:END -->

## Data

- **Prices:** [Alpha Vantage](https://www.alphavantage.co), weekly closes on XETRA, adjusted for dividends and splits, from January 2005. The free tier gives full weekly history (daily history is a paid feature) and 25 requests a day, so every response is cached.
- **Risk-free rate:** the ECB main refinancing rate from the [Deutsche Bundesbank](https://www.bundesbank.de/en/statistics) statistics API, series [`BBIN1.M.D0.ECB.ECBMIN.EUR.ME`](https://api.statistiken.bundesbank.de/rest/data/BBIN1/M.D0.ECB.ECBMIN.EUR.ME), used for the Sharpe ratios.
- **One row per week:** the source splits some weeks around New Year in two and dates others differently per stock. `data.py` puts them back together. Before this fix (December 2026), nine half weeks counted as full weeks, and filtered historical simulation had 16 exceptions instead of 17.
- **Checks:** every week where a stock moved more than 25 % was traced to a real event, such as October 2008, Infineon during the Qimonda crisis, the COVID crash, SAP's October 2020 profit warning, and Deutsche Bank when the war in Ukraine began. None came from a data error. Spin-offs like Daimler Truck are correctly adjusted.

## Methods

| Model | How it forecasts |
|---|---|
| Historical simulation | 1 % quantile of the last 104 weekly returns |
| EWMA (RiskMetrics) | Exponentially weighted volatility (λ = 0.97) × the normal 99 % quantile |
| GARCH(1,1), Student-t | Volatility clustering and fat tails; re-estimated every quarter on all data up to then |
| Filtered historical simulation | Today's EWMA volatility × the 1 % quantile of all past returns divided by their volatility at the time |

| Test | Question |
|---|---|
| Kupiec (proportion of failures) | Is the number of exceptions consistent with 99 %? |
| Christoffersen (independence) | Do exceptions come in clusters? |
| Basel traffic light | In every window of 250 weeks: green up to 4 exceptions, yellow 5–9, red 10 or more |

**Also reported:**
- each stock's share of portfolio risk (Euler allocation);
- beta against the portfolio, volatility, Sharpe ratio and maximum drawdown.

## Running it

```bash
python -m venv .venv
.venv\Scripts\activate             # source .venv/bin/activate on Mac/Linux
pip install -r requirements.txt
copy .env.example .env             # add a free Alpha Vantage key

python data.py                     # 15 requests; cached for a week
python report.py                   # backtest, charts, summary, README tables
pytest                             # 16 tests, no key needed
```

A [GitHub Actions workflow](.github/workflows/refresh.yml) runs every Saturday. It fetches the new week, re-runs the backtest and commits the updated snapshot, backtest and portfolio tables. It needs the key as a repository secret named `ALPHAVANTAGE_API_KEY`.

## Project structure

```
data.py          Alpha Vantage prices (cached), Bundesbank ECB rate, returns, portfolio
risk.py          four VaR models, Kupiec, Christoffersen, traffic light, drawdown, risk contributions
report.py        backtest, charts, summary.json, README tables
tests/           no-look-ahead check for every model, statistical tests against known values
```

## Limitations

- **Survivorship bias.** The portfolio holds 15 companies that are still in the DAX today. Companies that fell out (Commerzbank for years, Wirecard, Lufthansa) are missing, so past returns look better than an investor would have experienced.
- **Weekly, not daily.** Banks report 1-day and 10-day VaR on daily data, which needs a paid data plan. Weekly data still covers every crisis since 2005.
- **No transaction costs or currency effects.** The portfolio is in euros and rebalanced for free.
