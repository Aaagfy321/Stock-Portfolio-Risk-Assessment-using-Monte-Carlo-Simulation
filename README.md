# Stock-Portfolio-Risk-Assessment-using-Monte-Carlo-Simulation
Notebook created by Annetta Mehrvarz  Disclaimer: This notebook should be used as a tool for scenario analysis and risk assessment, not as a standalone forecast.
Stock Portfolio Risk Assessment using Monte Carlo Simulation
Notebook created by Mattia Loszach

Disclaimer: This notebook should be used as a tool for scenario analysis and risk assessment, not as a standalone forecast.

screenshot

Choose your assets
This code allows selecting assets and specifying their quantities using ticker symbols from the Yahoo Finance API. For missing or unknown tickers, check the Yahoo Finance Website. Start by running the following code cell and you will be able to input the assets.

Example using the Magnificent Seven (Stocks):
screenshot

screenshot

Choose Parameters for Simulation
By default, periods is set to 252 days, representing a typical trading year in the stock market, and simulations is set to 1000 runs. Users can customize these parameters to suit their preferences.

Context & Run simulation
This simulation models the price evolution of multiple assets using the Geometric Brownian Motion (GBM) in a multivariate context, which accounts for asset correlations.

1. Drift and Volatility
The drift term 
μ
 and volatility term 
σ
 for each asset are calculated from historical daily returns:

μ
i
=
mean of daily returns for asset 
i
σ
i
=
standard deviation of daily returns for asset 
i
The drift for the simulation is adjusted using:

Drift
=
μ
−
1
2
σ
2

This adjustment ensures consistency with the GBM model.

2. Correlation Matrix and Cholesky Decomposition
To model dependencies between assets, the correlation matrix 
C
 is calculated from the historical daily returns. The Cholesky decomposition is used to transform independent standard normal random variables into correlated random variables:

L
 such that 
C
=
L
L
⊤

screenshot

3. Random Sampling
For 
n
simulations
 Monte Carlo simulations over 
T
 periods, random standard normal variables are generated:

Z
i
,
t
∼
N
(
0
,
1
)

These are transformed into correlated random values using:

Correlated Random Values
=
L
⋅
Z

4. Asset Price Evolution
Using the GBM formula, the simulated prices are calculated iteratively:

S
i
,
t
+
1
=
S
i
,
t
⋅
exp
⁡
(
Drift
i
⋅
Δ
t
+
σ
i
⋅
Δ
t
⋅
Correlated Random Values
)

Where:

S
i
,
t
 is the price of asset 
i
 at time 
t
,
Δ
t
=
1
 represents daily time steps.
5. Portfolio Value
The simulated portfolio value is computed as the weighted sum of asset prices, based on the number of shares held:

Vportfolio, t = ∑i=1N Sharesi · Si, t

Summary of Code Steps:
Drift and Volatility: Pre-compute drift and volatility terms for each asset.
Cholesky Decomposition: Use the correlation matrix to generate correlated random samples.
Simulated Prices: Use the GBM formula iteratively for price evolution.
Portfolio Value: Aggregate asset values to get the portfolio value at each step.
Results
Interpreting Monte Carlo Simulation Results
Monte Carlo simulations provide a powerful framework for analyzing the potential future performance of a portfolio. However, it is crucial to understand their limitations and how to interpret the results effectively:

Visual Exploration:

The results can be visualized in various ways, such as line plots, histograms, confidence intervals, and boxplots. Each visualization highlights different aspects of the portfolio's behavior, such as overall trends, risk, and uncertainty.
Guidance, Not Prediction:

These simulations do not predict the market or asset prices with absolute accuracy. Instead, they offer guidance by providing a range of possible outcomes based on historical data and assumptions about volatility, drift, and correlations.
Key Metrics:

Statistical measures such as the mean, median, standard deviation, and percentiles (e.g., 5th and 95th) help quantify risk and expected returns.
Value-at-Risk (VaR) and Conditional Value-at-Risk (CVaR) give insights into potential losses under adverse conditions.
Use in Decision-Making:

Simulations should be used as a tool for scenario analysis and risk assessment, not as a standalone forecast.
By combining graphical analysis and key metrics, Monte Carlo simulations allow investors to evaluate the uncertainty in portfolio performance and make more informed decisions.

Some examples of visualizations/graphs in the Notebook
screenshot

screenshot

screenshot

screenshot

screenshot

screenshot

© 2024 by Mattia Loszach

Sources and References

Monte Carlo Simulation on Investopedia
Wikipedia Geometric Brownian motion
yfinance Python Library on GitHub
Value at Risk (VaR) Explained
Conditional Value at Risk (CVaR)
