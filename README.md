# portfolio Risk Tool

A Python-based portfolio risk analysis tool built for practical use in asset management and capital markets contexts.

## Objective
Evaluate how different asset classes contribute to total portfolio risk and assess portfolio behavior under adverse market conditions.

## What it does
- Fetches live historical prices via yfinance (SPY, XIC.TO, TLT, XBB.TO, GLD, XLE)
- Calculates daily and annualized portfolio returns and volatility
- Computes Historical VaR (95% and 99%) and Expected Shortfall
- Measures Maximum Drawdown over the full period
- Generates a correlation matrix across asset classes
- Calculates risk contribution by asset (not just portfolio weight)

## Key insight
A position can represent 35% of capital but 48% of total risk — this tool makes that visible.

## Tools
Python — pandas, numpy, matplotlib, yfinance
