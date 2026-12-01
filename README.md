# Multi-Asset Portfolio Risk Engine & Dashboard

Market-risk and counterparty-risk analysis of a hypothetical CAD 10.3M multi-asset portfolio,
built in **Python** (pricing, simulation, VaR/ES, stress tests) and **Excel** (counterparty
exposure, risk limits, dashboard).

No Python needed: read the full write-up in Portfolio_Risk_Report_Scuddy_Tchetnga_Tantchou_Nk.pdf.

![Dashboard](dashboard.png)

## What it does

| Step | Method |
|---|---|
| Portfolio | 3 equity baskets, GoC 10Y bond, BBB 5Y corporate bond, USD/CAD forward, TSX 60 put option, 5Y pay-fixed CAD swap |
| Pricing | Full revaluation: discounted cash flows (bonds), Black-Scholes-Merton (put), swap annuity, covered interest parity (FX forward) |
| Market history | 750 days of simulated, correlated, fat-tailed (Student-t) risk-factor moves, including a crisis period |
| VaR / ES | Historical simulation on the latest 250 days: VaR 95/99%, Expected Shortfall 97.5/99%, 10-day scaling |
| Backtesting | Rolling 99% VaR vs. next-day P&L, Kupiec test, Basel traffic-light zone |
| Stress tests | Equities -15%, rates +100bp, credit spreads +100bp, USD/CAD ±10%, plus combined stagflation and risk-off scenarios |
| Counterparty risk | Gross exposure → netting → collateral (threshold, MTA, haircut) → residual exposure → EAD (simplified SA-CCR) |
| Limits | Utilization and Green/Amber/Red status for VaR, ES, stress loss, counterparty EAD and backtest exceptions |

## Key results (CAD)

| Measure | Value | Limit | Status |
|---|---:|---:|---|
| Net asset value | 10,276,053 | | |
| 1-day 99% VaR | 111,346 (1.08% of NAV) | 140,000 | Amber |
| 1-day 97.5% Expected Shortfall | 122,405 | 175,000 | Green |
| Worst stress loss (stagflation) | 395,932 | 450,000 | Amber |
| Counterparty EAD (Bank A / Bank B) | 397,703 / 64,296 | 600,000 / 100,000 | Green |
| VaR backtest exceptions (last 250 days) | 6 | 4 | Red |

## Findings

1. **The hedges work against single shocks.** In an equity -15% scenario, the long put gains 522k and cuts the loss from 773k to 251k. The pay-fixed swap offsets about two-thirds of the bonds' loss when rates rise 100bp.
2. **Combined shocks are the real risk.** The stagflation scenario (stocks down, rates and spreads up) loses 396k, 58% more than the worst single shock: each hedge covers one risk, and nothing hedges credit spreads.
3. **Fat tails show up in ES, not VaR.** Parametric (normal) VaR is close to historical VaR, but the historical 99% ES is about 14% higher than the normal-distribution estimate.
4. **The VaR model needs review.** It passes the Kupiec test over 500 days, but 6 exceptions in the last 250 days put it in the Basel yellow zone: a one-year window reacts slowly after a calm period.
5. **Netting helps, but the hedge creates wrong-way risk.** Netting cuts current exposure to Bank A by 70%. In an equity crash, though, the put's value jumps and exposure to Bank A rises to about 556k, exactly when banks are under stress.

## Files

| File | Content |
|---|---|
| `Portfolio_Risk_Report_Scuddy_Tchetnga_Tantchou_Nk.pdf` | Full write-up: results, charts, findings, methodology, code appendix |
| `Portfolio_Risk.ipynb` | Jupyter notebook: portfolio, pricing, simulation, VaR/ES, backtest, stress tests, CSV export |
| `Portfolio_Risk_Dashboard.xlsx` | Tabs: Dashboard, Positions, PnL_History, Stress_results, VaR & ES, Counterparty, Limits |
| `*.csv` | Outputs exported from Python into Excel |

## How to run

```bash
1. Install the libraries: pip install numpy pandas scipy jupyter
2. Open Portfolio_Risk.ipynb in Jupyter or VS Code and click Run All.
3. The notebook prints all results and writes the CSV files used by the Excel dashboard.
```

## Assumptions and limitations

- Portfolio and market data are **hypothetical**; the market history is **simulated** (fixed seed, reproducible), not real data.
- 10-day VaR uses the square-root-of-time rule (assumes independent daily returns).
- Stress tests are instantaneous, with no time decay or management action.
- Bonds are priced on a coupon date; the swap uses a single curve.
- Counterparty EAD is a simplified SA-CCR (add-ons summed, no hedging-set offsets).
- Limits are illustrative.

## About

Scuddy Tchetnga Tantchou Nk, CFA Level II candidate. https://www.linkedin.com/in/scuddy-tchetnga-tantchou-nk/