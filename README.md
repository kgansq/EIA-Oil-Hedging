# Natural Gas Relative Value

### A cash-aware hybrid equity / inverse ETF strategy

**Author:** Keane Gan  
**Research date:** December 26, 2026  
**Status:** Historical research / execution prototype; not live-validated.

## Overview

This project investigates whether a fundamentally driven natural gas relative-value strategy can be made more capital-efficient by replacing one direct short position with a leveraged inverse ETF. The research compares the original EQT/XLE long-short construction with a hybrid EQT/XLE/ERY construction using identical frozen weekly predictions and a USD 1,500 fixed allocation. The latest execution prototype adds adaptive sizing and weekly dedicated-account compounding, presented separately from the replay. The original EIA/Federal Reserve model is retained without retraining or retuning.

The primary contribution is the **execution comparison**, not a new predictive model: cash-ledger constraints, whole shares, collateral, trading costs and the actual historical returns of the inverse ETF are incorporated into the replay.

## Key historical results

January 6, 2025–December 21, 2026 · 102 weekly decisions · net of modeled costs.

| Metric | Direct short | Hybrid ERY |
|---|---:|---:|
| Net cumulative return | +19.91% | **+22.10%** |
| Ending equity | $1,798.63 | **$1,831.57** |
| Annualized return | 9.73% | 10.75% |
| Weekly annualized Sharpe | 0.89 | 0.98 |
| Maximum daily-marked drawdown | −6.17% | −6.11% |
| Orders | 84 | 84 |
| Borrow cost | $32.34 | $22.86 |
| Total transaction and borrowing costs | $160.15 | $150.41 |

The hybrid's simulated incremental profit is $32.93. Higher-cost simulation returned +7.34%; strict T+1 with reviewed restarts returned +17.63%; combined stress with restarts returned +2.98%. A strict T+1 hard-halt simulation returned only +0.21%, illustrating why execution recovery behavior matters. Neither the incremental return nor prospective alpha is statistically established.

## Method

- **Data:** EIA weekly Lower 48 working gas storage, and Federal Reserve G.17 utilities production (FRED `IPG2211A2N`). The six predictors are weekly, four-week and 52-week storage log changes plus monthly, three-month and 12-month utilities log changes. No price features or OSIRIS signals are used in the retained model. Prices are used as outcome labels, sizing inputs and P&L measurements.
- **Model:** Histogram gradient-boosted regression, target = half of the following week's EQT minus XLE total-return spread; thresholds ±0.25%. Fit 2020–22, validate 2023–24, refit pre-2025, then replay the 102 original 2025–26 decisions. The inherited point-in-time approximation uses dated Fed vintages and EIA original estimates where available. EIA coverage after April 10, 2026 is not independently verified as first print.
- **Execution:** Freeze weekly signals on Friday; replay entry at next regular session's open, whole shares, adverse slippage and fees. Keep positions when the direction remains unchanged unless the weekly gross cap is breached. Fixed USD 1,500 allocation rather than compounding position sizes.

| Signal | Hybrid positions | Full target before whole-share rounding |
|---|---|---|
| +1 | Buy EQT and ERY | $720 EQT and $360 ERY; about $1,440 effective gross exposure |
| 0 | Flat | No positions |
| −1 | Buy XLE and directly short EQT | $720 XLE and $720 EQT short; collateral required |

ERY targets −2× **daily** benchmark returns, so it is not an exact substitute for a weekly XLE short. The negative signal still requires borrowing EQT. The base replay uses eligible Moomoo Singapore zero commission, platform and regulatory fees, GST, 5 bps slippage plus cent rounding, and illustrative 3% annual stock borrow. Actual fees, fills, permissions and rates are unverified. The strict settlement assumption is a sensitivity, not a confirmed account rule.

## Current execution architecture (v3)

```mermaid
flowchart TD
    A[EIA storage + Federal Reserve utilities] --> B[Six lagged log-change features]
    B --> C[Frozen boosted-tree regression]
    C --> D{Weekly signal}
    D -->|Positive| E[Long EQT + long ERY]
    D -->|Neutral| F[Flat]
    D -->|Negative| G[Long XLE + short EQT]
    E --> H[Cash, equity and broker capacity]
    F --> H
    G --> H
    H --> I[Whole-share target and order deltas]
    I --> J[Reconcile and persist weekly state]
```

Current v3 reads USD net account assets (not margin buying power) each week. It compounds gains and reduces sizing after losses, while applying identical weights. For unchanged signals, it trades only the share differences rather than reopening both holdings. The proportional search observes cash-only limits, whole shares, maximum purchase/short quantities, a $10 planning buffer and a conservative 100% own-cash short reserve. Verified unavailable capacity may lead to a skipped week; uncertain orders still halt for manual reconciliation.

| Dedicated USD account equity | Positive: long EQT | Positive: long ERY | Negative: long XLE / short EQT (each) |
|---:|---:|---:|---:|
| $1,200 | $576 | $288 | $576 |
| $1,500 | $720 | $360 | $720 |
| $1,800 | $864 | $432 | $864 |

Targets are theoretical, before cash restrictions, fees and whole-share rounding. The current implementation compounds **entire dedicated-account equity**. A strategy-specific P&L ledger isolating the original allocation from unrelated assets and deposits remains a proposed extension, not an implemented feature.

- Friday 17:00–18:00 ET: freeze signal.
- Next NYSE session 09:35–09:50 ET: rebalance and persist operational state.
- Restart: avoid duplicate completed-week execution; unresolved transactions require review. No catch-up outside the window.

The v3 implementation reportedly passed 36 offline tests. Neither adaptive sizing nor dynamic-equity/delta rebalancing is reflected in the historical results above. No new execution backtest or live verification is claimed. The research bundle contains no credentials, account identifiers, or live order-routing code.

## Run the notebook

Download and extract the complete research bundle, keeping the files together:

```text
Natural_Gas_Hybrid_Research.ipynb      # executed notebook with figures and tables
README.md                             # project overview and instructions
requirements.txt                      # research dependencies
Natural_Gas_Hybrid_1500_OOS.zip         # original execution engine, snapshots, outputs, tests
point_in_time_model_metrics.csv        # original frozen predictor research metrics
```

On macOS/Linux with Python 3.12:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open `Natural_Gas_Hybrid_Research.ipynb`, select the Python kernel and choose **Run All**. The notebook reads archived results and executes the original replay in a temporary directory. It verifies every numeric metric across eight scenarios and runs all four original replay tests. These checks were repeated for this edition; all eight scenarios matched and all four replay tests passed. All plots and tables are already embedded for reading without running code. No EIA key, Moomoo access, or internet connection is required after installing dependencies.

For a standalone command-line replay, extract the original backtest ZIP and run `python backtest.py` and `python -m unittest test_backtest` inside the `hybrid1500` directory. The command regenerates the `results/` files. The notebook does not refit the estimator; reproducing its historical signal training requires the separate point-in-time research package.

## Limitations and next steps

The test is a replay on the **previously examined** OOS period, not a new independent holdout. The original model's reconstructed validation return was only +0.24% with substantial in-sample overfit. Margin, settlement, borrow, dividends, quote timing, fees and slippage are approximate; there is no intraday forced-liquidation or partial-fill simulation. The $1,500 is an entry allocation, not a maximum loss. Direct shorts can lose more than capital, and leveraged inverse ETFs introduce compounding and tracking risk. The newest adaptive and compounding planner needs a matching replay and prospective paper integration test before its performance can be assessed. The saved ZIP still uses the original EIA spreadsheet and Fed direct endpoints; local downloader patches have not been verified in the saved version. A strategy-specific P&L ledger is not yet implemented.

## Sources

- [EIA storage history](https://www.eia.gov/dnav/ng/hist_xls/NW2_EPG0_SWO_R48_BCFw.xls) and [revision archive](https://ir.eia.gov/ngs/revisions.xls).
- [Federal Reserve G.17 archives](https://www.federalreserve.gov/releases/g17/default.htm) and [FRED utilities production](https://fred.stlouisfed.org/series/IPG2211A2N).
- Yahoo Finance archived price and corporate action responses supplied in the original research archive; verify data-provider rights before redistribution.
- [Direxion daily energy bull/bear 2× ETFs](https://www.direxion.com/product/daily-energy-bull-bear-2x-etfs).
- [Moomoo Singapore US stock fees](https://www.moomoo.com/sg/support/topic5_76?lang=en-us) and related cash/settlement/short-selling guidance cited in the notebook and source archive. These are references inherited from the original research, not newly verified quotes.

**Keane Gan** · quantitative research presentation prepared with computational assistance. All reported trading outcomes are simulations, not realized brokerage returns.
