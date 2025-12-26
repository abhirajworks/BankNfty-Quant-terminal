# BankNfty-Quant-terminal
EGARCH x Regime switching x Live AI Sentiment engine x Monte Carlo(GBM) applied to BankNifty for risk and volatility analysis

Author: Abhiraj Jamwal

1. Overview

This project implements a risk-aware market simulation and monitoring framework for the Bank Nifty Index (NSE India).

The objective is not price prediction, but understanding volatility, uncertainty and tail-risk using a structured quantitative approach. The model combines:
	•	EGARCH volatility modelling
	•	Regime clustering
	•	Regime-conditional drift and parameters
	•	Shrinkage-stabilised volatility estimates
	•	AI-assisted sentiment scoring
	•	Monte Carlo path simulation
	•	Risk diagnostics and visualization (dashboard)

It is designed for education and research use only.

2. Motivation

Markets do not move in straight lines and uncertainty is rarely constant.
Rather than asking “Where will price be?”, this project asks:

“Under current volatility and sentiment conditions, what is the distribution of possible outcomes?”

The system therefore focuses on:
	•	volatility behaviour
	•	regime shifts
	•	risk tails
	•	stress behaviour under narrative change


3. Data
	•	Price data via yfinance
	•	India VIX proxy
	•	Public news and article headlines
	•	Selected social discussion sources (RSS/Nitter)

No proprietary data is used.


4. Volatility Modelling (EGARCH)

Daily returns are fit using an EGARCH(1,1) specification.

EGARCH is used because it:
	•	captures volatility clustering
	•	reacts asymmetrically to shocks
	•	models log-variance for stability

A forward volatility term-structure is generated from the fitted model to obtain next-30-day σ forecasts.


5. Regime Detection

Volatility is segmented into three regimes via K-Means clustering:
	•	Low volatility
	•	Medium volatility
	•	High volatility

The current regime is determined dynamically.


6. Regime-Based Drift

For each regime, historical returns are filtered and the conditional mean drift is estimated over a rolling window.

If insufficient regime data exists, the model safely falls back to global sample drift.

This prevents unstable drift estimates.


7. Regime-Conditional EGARCH Parameters

Where sufficient observations exist per regime, EGARCH parameters are estimated on a regime-filtered window.

If regime data is insufficient:
	•	fallback to full-sample EGARCH parameters

This creates regime-aware, but robust parameter estimates.


8. Adaptive Shrinkage

Raw regime parameter estimates can be noisy when sample size is small.

Therefore:
	•	regime parameters are blended with global parameters
	•	blending weight is proportional to regime sample size
	•	shrinkage strength ≈ rolling quarter window

This ensures parameters remain numerically stable and realistic.


9. Sentiment Integration

Sentiment is treated as a volatility modifier, not as direction prediction.

Inputs include:
	•	news tone
	•	financial coverage
	•	social chatter
	•	India VIX behaviour

Sentiment is mapped to:

fear → lower volatility
greed → higher volatility

Volatility is then scaled conservatively within bounds.

10. Monte Carlo Simulation

Price paths are simulated using:
	•	regime-conditional drift
	•	EGARCH-based forward volatility
	•	sentiment-adjusted σ
	•	GBM dynamics

Thousands of future paths are generated to compute:
	•	mean outcome
	•	median
	•	5th / 95th percentiles
	•	Value-at-Risk (5%)
	•	Expected Shortfall (5%)
	•	downside probability

The focus is risk distribution, not prediction.

11. Dashboard

A realtime dashboard (Streamlit) provides:
	•	Live price chart
	•	Volatility outlook
	•	Sentiment monitoring
	•	Monte Carlo fan chart
	•	Terminal distribution
	•	Risk meter
	•	History logging
	•	CSV export

Built for readability and interactive exploration.

12. AI Component

AI is used only for:
	•	classifying financial language tone
It does not replace financial reasoning or modelling structure.
It enhances the system where human-interpreted text is relevant.


13. Risk Philosophy

Key guiding ideas:
	•	volatility is state-dependent
	•	uncertainty matters more than direction
	•	narratives change variance first
	•	risk lives in the tails
	•	stable estimates beat reactive ones
  
This model reflects those principles.

14. Technology

Python
pandas
numpy
arch (EGARCH)
scikit-learn
plotly
streamlit
yfinance

15. Intended Use

This project is created for:
	• educational	research learning
	•	personal exploration
	•	academic curiosity
	•	demonstration purposes

It is not a trading system or advisory tool.

16. Disclaimer

This work:
	•	is not financial advice
	•	is not guaranteed accurate
	•	should not be used for trading decisions

Use entirely at your own risk.


17. Author Note

This project was built iteratively over weeks of experimentation, debugging, redesigning components, and refining assumptions. The goal was to think more like a risk-focused analyst, not a price forecaster.

It represents genuine learning and engineering effort, not template code.

— Abhiraj Jamwal
