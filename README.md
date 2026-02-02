***Monte Carlo Comparison of Markowitz-MINIMUM VARIANCE and Dalio-ALL-WEATHER Portfolios***



**Overview**



This project compares two fundamentally different portfolio construction philosophies:

&nbsp;	•	Minimum-Variance Markowitz Portfolio, estimated dynamically using rolling covariance matrices

&nbsp;	•	All Weather (Dalio-style) Portfolio, implemented with fixed strategic weights and volatility targeting



The comparison is performed both historically and through Monte Carlo simulations based on GARCH(1,1) models with Student-t innovations, in order to analyze long-term risk, return distributions, and tail behavior.





**Data**

&nbsp;	•	Assets: SPY (Equities), IEF \& TLT (Bonds), GLD (Gold), DBC (Commodities)

&nbsp;	•	Frequency: Monthly (resampled from daily adjusted prices)

&nbsp;	•	Period: Starting from 2008 / 2013 depending on portfolio construction

&nbsp;	•	Returns: Log-returns





**Portfolio Construction**



1\. Markowitz Minimum-Variance Portfolio

&nbsp;	•	Rolling 60-month covariance estimation

&nbsp;	•	Closed-form minimum-variance solution

&nbsp;	•	No constraints on weights:

&nbsp;	•	Allows short positions

&nbsp;	•	Allows implicit leverage

&nbsp;	•	Portfolio is rebalanced monthly



This reflects the pure theoretical Markowitz framework, without real-world frictions.



2\. All Weather Portfolio (Risk-Parity Inspired)

&nbsp;	•	Fixed strategic weights across asset classes

&nbsp;	•	No short selling

&nbsp;	•	No dynamic re-optimization

&nbsp;	•	Volatility targeting applied ex-post:

&nbsp;	•	Target volatility aligned to the realized volatility of the Markowitz portfolio

&nbsp;	•	Leverage is capped to avoid unrealistic exposure



This reflects a more implementable and robust allocation philosophy.





Risk Modeling \& Simulation

&nbsp;	•	Each portfolio’s return series is fitted with a GARCH(1,1) model

&nbsp;	•	Student-t innovations capture fat tails and volatility clustering

&nbsp;	•	5,000 Monte Carlo simulations

&nbsp;	•	10-year horizon

&nbsp;	•	Simulated equity paths are built via cumulative log-returns





**Evaluation Metrics**

&nbsp;	•	CAGR

&nbsp;	•	Annualized Volatility

&nbsp;	•	Sharpe Ratio

&nbsp;	•	Maximum Drawdown

&nbsp;	•	Probability of Capital Loss

&nbsp;	•	Distributional statistics (P1, P5, Median, P90)





**Key Results \& Interpretation**

&nbsp;	•	The Markowitz portfolio exhibits:

&nbsp;	•	Higher Sharpe ratio

&nbsp;	•	Lower volatility

&nbsp;	•	Very low probability of terminal loss

However, this performance is driven by implicit leverage and short selling, which may not be feasible in practice.

&nbsp;	•	The All Weather portfolio:

&nbsp;	•	Shows higher drawdowns

&nbsp;	•	Wider distribution of outcomes

&nbsp;	•	More conservative and stable structure

Performance improves significantly once volatility targeting is introduced.

&nbsp;	•	Monte Carlo results highlight a crucial insight:

Portfolio construction rules matter as much as asset selection.



Different assumptions about leverage, constraints, and risk control lead to fundamentally different outcome distributions, even with the same underlying assets.







**Important Caveats**

&nbsp;	•	Transaction costs, funding costs, and margin requirements are not modeled

&nbsp;	•	Markowitz results should be interpreted as theoretical upper bounds

&nbsp;	•	Volatility targeting assumes continuous rebalancing and stable estimates

&nbsp;	•	The All Weather portfolio implemented here is not a perfect replication of Ray Dalio’s original framework:

&nbsp;		-A full implementation would require explicit risk parity optimization,

&nbsp;		-dynamic risk budgeting across macro regimes (growth/inflation),

&nbsp;		-and a more structured use of leverage and asset class decomposition.

&nbsp;	•	Results are highly dependent on the historical sample period used for estimation and simulation; different regimes may lead to materially different conclusions.





**Conclusion**



This project illustrates how classical portfolio theory and modern risk-based approaches behave under realistic return dynamics.

It shows the trade-off between theoretical optimality and practical robustness, and why volatility control is a central concept in modern portfolio design.

