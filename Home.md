
## Markowitz Portfolio Optimization

### Theoretical Framework

The **Markowitz optimization model** aims to maximize the Sharpe ratio, defined as:

\[
\text{Sharpe Ratio} = \frac{\text{Portfolio Return} - \text{Risk-Free Rate}}{\text{Portfolio Risk (Standard Deviation)}}
\]

### Efficient Frontier

By varying the target expected return, we constructed an **efficient frontier** that visualizes the range of feasible risk-return combinations under different conditions (pre-COVID vs. during COVID).

---

## Implementation

### Calculating Expected Returns and Covariance Matrix

Using historical log returns, we computed expected returns and covariance matrices for both the pre-COVID and COVID periods. Segmenting data this way allowed us to evaluate how asset risk profiles changed over time.

### Portfolio Optimization with `scipy`

Using `scipy.optimize`, we optimized the portfolio to maximize the Sharpe ratio under the following constraints:

- **Weights Sum Constraint**: Portfolio weights must sum to 1.
- **Non-Negative Weights**: Ensures a long-only portfolio.

### Efficient Frontier and Visualization

We visualized the efficient frontier and used heatmaps to highlight correlations within highly correlated asset groups, especially during COVID-19, to understand diversification opportunities.

---

## Results and Analysis

### Pre-COVID Optimization

- **Performance**: The pre-COVID portfolio achieved relatively stable risk-adjusted returns with lower asset correlations, allowing for effective diversification.

### During-COVID Optimization

- **Performance**: The optimized portfolio for the COVID period exhibited higher correlations among assets, reducing diversification benefits. This led to increased weights on defensive sectors, such as healthcare and utilities, indicating a shift in optimal allocation prompted by the crisis.

### Backtesting Results

Backtesting indicated that the COVID-optimized portfolio had superior risk-adjusted returns (higher Sharpe ratio) and demonstrated greater resilience in terms of drawdowns compared to the pre-COVID portfolio.

---

## Discussion

### Observations on Asset Behavior During COVID-19

Asset correlations increased significantly during COVID-19, limiting the effectiveness of traditional diversification. This aligns with prior research that correlations often converge during financial crises, reducing the benefits of diversification.

### Implications for Investors

The findings suggest that an adaptive strategy that re-optimizes portfolios in response to crises may improve risk-adjusted returns. Investors using traditional optimization methods may need to recalibrate during periods of heightened volatility.

### Limitations and Future Research

This study relies on historical data, which may not fully capture future market behavior. Future research could explore dynamic optimization or machine learning-based models for real-time portfolio adjustments to enhance resilience.

---

## Conclusion

This project evaluated the performance of Markowitz Portfolio Optimization during COVID-19, focusing on DJ60 stocks and 10-year Treasury yields. Our findings indicate that portfolios optimized for COVID-19 conditions achieved better risk-adjusted returns than pre-COVID portfolios, underscoring the value of adaptive portfolio management during crises.

---

## References

1. Markowitz, H. (1952). Portfolio Selection. *The Journal of Finance*, 7(1), 77-91.
2. Bailey, D. H., & López de Prado, M. (2012). The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality. *The Journal of Portfolio Management*, 40(5), 94-107.
3. Ahmed, S., & Naeem, M. (2021). Asset Behavior Under Stress: Correlation Dynamics and Diversification Strategies During COVID-19. *Financial Markets, Institutions & Instruments*, 30(3), 211-240.

---