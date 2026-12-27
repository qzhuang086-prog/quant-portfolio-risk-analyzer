# Portfolio Return, Risk & Monte Carlo Simulation

A Python-based quantitative analysis tool that evaluates historical performance and simulates 1-year forward risk distributions for a diversified equity portfolio (`NVDA`, `AMR`, `AAPL`, `MSFT`, `SPY`).

## Key Features
- **Historical Performance Metrics**: Computes annualized return, annualized volatility, Sharpe ratio, and maximum drawdown using live Yahoo Finance data (`yfinance`).
- **Monte Carlo Risk Simulation**: Runs 1,000 stochastic simulations over 252 trading days to estimate future portfolio value distributions.
- **Value at Risk (VaR)**: Calculates the 95% confidence-level downside threshold.

## Results (2024–2026)
- **Annualized Return**: 13.12%
- **Annualized Volatility**: 23.77%
- **Sharpe Ratio**: 0.38 (assuming 4% risk-free rate)
- **Maximum Drawdown**: -29.18%
- **1-Year Simulated Mean Value ($10k Initial)**: $11,393.81
- **95% VaR Threshold**: $7,500.09 (max expected loss of $2,499.91 at the 95% confidence level)

## Limitations & Next Steps
- Assumes daily returns follow a normal distribution (ignoring fat tails/kurtosis and volatility clustering).
- Future enhancements will incorporate Student-t distributions and transaction cost modeling.
