# Statistical Arbitrage on NSE Equities, from Scratch to Advanced

A brutally honest, in-depth **learning** series. It teaches the research mechanics of
statistical arbitrage first, using NSE equity prices as the reference data, and then is
honest at every step about what it would take to actually trade the idea in Indian markets.
Data comes from **OpenAlgo**; everything else is the **standard open-source Python
scientific stack**. No proprietary toolbox, no framework that hides the assumptions.

---

## 1. What this series is, and what it is not

This is a course about the *ideas and the honest evaluation* of statistical arbitrage, not a
live-trading manual. We use long and short equity price series because they are the
cleanest way to learn the statistics. We are equally clear that a long/short equity backtest
is a **research abstraction**: in real Indian markets the short leg needs an implementable
vehicle (intraday cash short, SLB-borrowed stock, or a stock-futures proxy), and every such
choice changes costs, margin, borrow availability, taxes, tracking error and risk.

So the series keeps two threads visible throughout:
- **Research model:** "we use equity prices to learn the statistical idea."
- **Real-life implementation note:** "here is what a live version would actually require."

We never call the result a working market-neutral equity book. The honest description is
**a research-grade, cost-aware market-neutral stat-arb model on NSE equity data, with
practical notes on what is required to make it tradable.**

### The brutally-honest doctrine (every notebook)
- **Gross vs net, always.** No P&L without realistic NSE costs subtracted.
- **In-sample vs out-of-sample, always.** The in-sample curve is a hypothesis, not a result.
- **Computed, never hardcoded.** Every statistic (cointegration p-values, half-lives,
  Sharpes) is recomputed in the notebook and described as true "in this data window," because
  these results are sample-window sensitive.
- **We show losers.** Failed pairs, broken cointegration and negative net Sharpe stay in.
- **A "statistical relationship exists" is not "a tradable edge exists."** The gap between
  the two is a recurring theme.
- Every notebook ends with "Where this breaks", the assumption that kills it in production.
- Educational only, not investment advice.

---

## 2. Tools and conventions

### Libraries (no auquan, no proprietary backtester)
The standard open-source Python scientific stack (these are third-party packages, not the
Python standard library):
- **Data:** the `openalgo` SDK (`client.history`, NSE equity and index), `python-dotenv`
  for credentials.
- **Numerics:** `numpy`, `pandas`.
- **Econometrics / statistics:** `statsmodels` (`coint` Engle-Granger, `adfuller`, `kpss`,
  `OLS`, `AutoReg`, `coint_johansen`, `acf`/`pacf`); `scipy` (`stats`, `optimize`, `odr`
  for total-least-squares hedge ratios).
- **ML / validation:** `scikit-learn` (`LinearRegression`, `PCA`, scaling, walk-forward and
  purged cross-validation), used sparingly and only where it earns its keep.
- **Kalman filter:** hand-rolled in `numpy` for the dynamic hedge ratio, so the series needs
  no extra dependency (`pykalman` noted only as optional).
- **Plotting:** `matplotlib`, `seaborn`.
- **Python standard library:** `datetime`, `itertools`, `os`, `warnings`, `pathlib`.

Backtests are written explicitly in `pandas`/`numpy`. A framework would hide exactly the
assumptions this series exists to expose.

### Data layer (OpenAlgo DuckDB)
- Source: OpenAlgo `client.history(symbol, exchange, interval, start_date, end_date,
  source="db")`. `source="db"` reads the cached local DuckDB (fast, about 0.03s for ten
  years of one daily series); `source="api"` re-downloads from the broker each call (slower).
  We default to `"db"` and fall back to `"api"` only when a series is missing. API reference:
  `d:\testing\openalgo\docs\api`.
- **Universe (already downloaded):** the 50 current Nifty 50 constituents plus the NIFTY
  index, on NSE. Roughly ten years of daily (EOD) data, and about two years of lower
  timeframe data (intraday) where it is needed. Sectors give natural same-sector pairs:
  banks (HDFCBANK, ICICIBANK, SBIN, AXISBANK, KOTAKBANK), IT (INFY, TCS, HCLTECH, WIPRO,
  TECHM), metals (HINDALCO, TATASTEEL, JSWSTEEL), autos, NBFC/insurance, pharma, FMCG,
  energy and so on.
- **Point-in-time honesty.** These are *today's* constituents, so the panel has survivorship
  bias and recent symbol changes (for example ETERNAL, TMPV, JIOFIN, SHRIRAMFIN are recent
  renames or new listings). The setup notebook states this plainly, adds liquidity filters,
  and distinguishes a tradable close from an adjusted close. A true point-in-time universe
  with delisted names is out of scope for a learning course but is named as the honest
  limitation.

### Visualization: two layers
Two distinct kinds of visual, used for different jobs.

**Concept explainers: hand-authored SVG block diagrams.** Every idea is introduced with a
clean, minimalist block-diagram SVG embedded inline in a markdown cell (boxes, arrows and
labels, dark theme to match the notebooks), the same explainer style used across the OpenAlgo
courses. These are vector, lightweight and render directly in Jupyter and on GitHub. Examples:
the stat-arb family tree (pairs to baskets to cross-sectional), the cointegration idea (two
wandering prices tied by a stationary spread), the spread-to-z-score-to-trade pipeline, the
signal-at-close to next-bar-fill timeline, the research-vs-real-markets flow, the Kalman
predict/update loop, and the research-to-production pipeline. The block diagrams carry the
intuition; the data charts carry the evidence.

**Data charts: seaborn-first.** One shared style cell sets the theme up front
(`sns.set_theme(style="darkgrid", context="notebook")`, a fixed calm palette, consistent
fonts and figure size) so the whole series looks of a piece. We lean on:
- `sns.heatmap` for the cointegration p-value matrix across the universe, and rolling
  correlation matrices.
- `sns.jointplot` / `sns.regplot` for the hedge-ratio regression, with scatter, fit and
  marginal distributions together.
- `sns.histplot` / `sns.kdeplot` for the spread and z-score distributions, with entry/exit
  thresholds drawn on, so "mean reverting" is something you see.
- `sns.lineplot` with confidence bands for spreads, rolling cointegration p-values and
  rolling half-lives.
- `sns.violinplot` / `sns.boxplot` / `sns.ecdfplot` to compare distributions gross vs net and
  in-sample vs out-of-sample.
- A consistent two-panel layout (spread on top, z-score with shaded trade zones below) reused
  across the trading notebooks. Matplotlib only where seaborn does not fit (candlesticks,
  annotated equity curves), styled to match.

### Backtest-timing rules (stated in every strategy notebook)
To stop the in-sample illusion at the source, every backtest is explicit that: the signal is
computed at the **close**, the trade is executed at the **next bar** (next open or next
close, stated each time), there are **no same-bar fills**, **no future hedge ratios** (the
hedge ratio at time t uses only data up to t), and no use of a full day's volume before the
day has ended.

### Research vs real markets (recurring section)
After the setup, one dedicated notebook (`00b`) draws the line between a statistical
relationship and a tradable edge. Then **every strategy notebook carries a short "Real-life
implementation note"**, for example:

> In this notebook we use equity price series to learn the statistical idea. Treat the short
> leg as a research abstraction unless you have a valid real-world implementation path. In
> live Indian markets that may require stock futures, SLB borrow, intraday square-off, or
> another instrument, and each choice changes costs, margin, slippage and risk.

---

## 3. The series

Sixteen notebooks: how the database is built, setup, the research-to-real bridge, then four
modules. Each is a single `.ipynb` of markdown narrative, SVG concept explainers, runnable
code and seaborn charts.

### Part 0 - Setup and orientation
**`00a_building_the_historical_database.ipynb` - build the data, once (new, separate
tutorial).** A standalone tutorial on creating the local OpenAlgo DuckDB used by the whole
series: the 50 Nifty names plus the NIFTY index, about ten years of daily and about two years
of intraday. It walks through pulling history with `source="api"`, persisting it to DuckDB,
verifying coverage and gaps, handling rate limits and retries, and incremental top-up so
later runs read instantly with `source="db"`. This is the "where the data came from" notebook
that every other notebook depends on; it is deliberately separate so the strategy notebooks
can simply read the finished database.

**`00_setup_and_data.ipynb` - the data layer and the honest caveats.** Connect to OpenAlgo,
read the 50-name plus NIFTY panel from DuckDB (`source="db"`), align into a clean price
matrix, apply liquidity filters, and handle missing data and corporate actions. Up front:
survivorship and symbol-change bias, adjusted vs tradable close, the reusable loader.

**`00b_from_research_to_real_markets.ipynb` - the bridge (new).** Why equity close prices are
used for learning; why a long/short equity backtest is a research abstraction; the short-leg
reality in India (intraday cash short, SLB borrow, stock futures as the realistic overnight
proxy, borrow cost, F&O eligibility, MWPL and the ban, margins, price bands, settlement);
the difference between "a relationship exists" and "an edge exists"; and a pre-live checklist
(liquidity, borrow/short availability, F&O eligibility, costs, fills, capital, margin,
monitoring, kill switch). This frames everything that follows.

### Part 1 - Foundations (from scratch)
**`01_what_is_statistical_arbitrage.ipynb`** - trade a stationary relationship, not a price;
the family tree (pairs to baskets to cross-sectional); market neutrality; where the edge came
from and why it has decayed. States plainly that the course is research mechanics first,
execution realism second.

**`02_stationarity_and_random_walks.ipynb`** - why a single stock is not a mean-reverter:
random walk vs stationary, prices vs returns, log prices vs raw prices, ADF (with explicit
lag selection and intercept/trend specification) and KPSS, the Hurst exponent, on real NSE
names. Show a stock is I(1) and its returns are I(0).

**`03_correlation_is_not_cointegration.ipynb`** (the pivot) - recomputed live on the panel,
described as true in this window: the most correlated pairs need not be cointegrated, and a
less correlated pair can be. Spurious regression, and why correlation lures traders into
pairs that never revert. (The notebook prints the current numbers rather than asserting
them.)

**`04_cointegration_mechanics.ipynb`** - end to end on a real pair: Engle-Granger two-step,
the hedge ratio (OLS, why OLS is biased, the total-least-squares fix via `scipy.odr`), ADF
on the residual with proper specification, the spread, and the Ornstein-Uhlenbeck half-life,
including how to detect an invalid or unstable half-life (no reversion, or a half-life longer
than your data).

### Part 2 - Building a pair, then breaking it honestly
**`05_finding_pairs_without_fooling_yourself.ipynb`** - economic prior first, then the
cointegration scan, then the multiple-testing trap: how many "cointegrated" pairs appear in
pure random data, Bonferroni and false-discovery-rate control, and basic liquidity and
point-in-time filters folded in. The right order: prior, test, out-of-sample.

**`06_spread_zscore_and_signal.ipynb`** - the z-score, entry/exit/stop, static vs rolling
mean, robust z-scores using median and MAD, the half-life to set holding period, and
rupee-neutral leg sizing (and why a price ratio is not the cointegrating spread). A first
in-sample backtest that looks great, stated openly as an educational long/short equity
abstraction with next-bar fills.

**`07_the_brutal_reality_check.ipynb`** (the heart) - dismantle the pretty curve honestly:
out-of-sample and walk-forward collapse; realistic NSE costs (STT, exchange and SEBI charges,
GST, stamp, the bid-ask crossed on each of two legs, impact) shown net vs gross; rolling
cointegration and structural-break tests showing the relationship was not stable; look-ahead
and survivorship quantified; and the real-life implementation note on how the equity short
abstraction breaks live. The losing net curve is shown, not hidden.

### Part 3 - Doing it properly (intermediate to advanced)
**`08_dynamic_hedge_ratio_kalman.ipynb`** - a static beta is wrong because the relationship
drifts; a hand-rolled Kalman filter for a time-varying hedge ratio and spread, versus
rolling-OLS, tested the same brutal way (more flexibility, more overfitting risk).

**`09_baskets_and_johansen.ipynb`** - beyond two names: the Johansen test on a sector basket,
choosing the cointegration rank, reading the cointegrating vector, residual diagnostics, and
building a mean-reverting portfolio, with honest notes on vector instability and estimation
error.

**`10_cross_sectional_factor_neutral.ipynb`** - the version that scales: remove market and
sector returns, rank by short-term residual reversal, and build a market-neutral long-short
book across the universe. Explicitly a research model unless the short side is implementable;
honest about capacity, turnover, costs at scale and factor crowding.

**`11_risk_sizing_and_portfolio.ipynb`** - from signals to a survivable book: gross and net
exposure, beta neutrality vs rupee neutrality, sector neutrality, covariance shrinkage,
volatility targeting, turnover penalties, concentration limits, the stop-loss-on-a-spread
dilemma, drawdown control, risk contribution, and a rule for retiring a broken pair.

### Part 4 - From research to reality
**`12_honest_backtesting_and_validation.ipynb`** - walk-forward, purged and embargoed
cross-validation for overlapping spread positions, the deflated Sharpe, the probability of
backtest overfitting, a blocked bootstrap, parameter-stability maps and entry/exit
sensitivity tables, and the SPA / reality-check way of thinking about "best of many." How
thin a real edge is once all of this is applied.

**`13_implementation_pathways.ipynb`** - not "how to place live stat-arb trades," but the
implementation pathways for the short and long legs in India (cash intraday, SLB, stock
futures), legging risk and the two-legged fill problem, partial fills and hedge-leg failure,
order rejection, bid-ask and impact from intraday bars, participation caps, square-off rules,
slippage models, monitoring, sandbox (analyzer-mode) testing, and the discipline of retiring
a strategy. OpenAlgo as the order path, framed as education.

(Optional later addition, not in the core fifteen: `14_capstone_full_stat_arb_research_project.ipynb`,
a single end-to-end honest project from universe to validated scorecard.)

---

## 4. What the learner can do at the end
- Pull and clean NSE equity data from OpenAlgo (DuckDB) into a research-ready panel.
- Tell correlation from cointegration and test a relationship with proper specification.
- Build a pairs trade and, more importantly, judge honestly whether it survives costs,
  instability and out-of-sample testing.
- Move from a single pair to baskets, dynamic hedges and a cross-sectional market-neutral
  research model.
- Validate without fooling themselves, and articulate exactly what a live Indian
  implementation would require (shorting vehicle, borrow, margin, execution, monitoring).

## 5. Decisions to confirm before building
1. **Scope to start:** build Part 0 plus Parts 1 and 2 first (`00`, `00b`, `01` to `07`), the
   foundations through the honest reality check, then continue with Parts 3 and 4 after
   review. (Recommended.)
2. **Universe:** the 50 supplied Nifty 50 names plus NIFTY, daily from DuckDB. Confirmed.
3. **Intraday:** used in `13` (and any execution detail) once the lower-timeframe download is
   complete; EOD is the backbone everywhere else.
4. **Placement:** this `Statistical Arbitrage/` folder, with a README section linking the
   series in reading order.
