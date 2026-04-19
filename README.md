# Portfoloio-Risk-Dashboard
## Overview
This project focuses on analyzing the risk profile of a multi-stock portfolio using Python in a Jupyter Notebook environment.  
The idea was to move beyond just price tracking and actually understand how risky a portfolio can be under normal as well as stressed market conditions.

## What I Tried to Solve
Instead of just looking at returns, I wanted to answer:
- How much can this portfolio lose in a normal market scenario?
- What happens if markets behave badly?
- Is diversification actually helping reduce risk?
- Are there hidden extreme risks that are not visible at first glance?

## Key Analysis Performed

### 1.Portfolio Performance
- Calculated daily returns and tracked overall portfolio growth over time  
- Observed how the portfolio behaved across different market phases

### 2. Volatility & Drawdown
- Measured rolling volatility (30-day) to understand changing risk levels  
- Calculated drawdown to capture worst peak-to-trough declines

### 3. Correlation Analysis
- Built a correlation matrix across stocks  
- Helped identify which stocks move together and where diversification is weak  

### 4. Value at Risk (VaR)
- Estimated potential loss at 95% confidence level  
- Gives a sense of downside risk under normal conditions

*Interpretation:*  
The portfolio is expected to lose up to ₹18,671 in a typical worst-case scenario.

### 5. Conditional VaR (CVaR)
- Calculated average loss beyond the VaR threshold  
- Helps capture extreme downside risk

*Insight:*  
CVaR came out to be ₹26,968, which is significantly higher than VaR.  
This indicates that losses in extreme scenarios can be much larger than what VaR alone suggests.

### 6. Stress Testing
Simulated market shock scenarios:

- 🔻 Moderate stress: -10% market movement  
- 🔻 Severe stress: -20% market movement  

📌 *Observation:*  
Under stressed conditions, the portfolio shows sharp decline, highlighting exposure to systematic market risk.

- Diversification exists but is not fully effective due to correlation between some stocks  
- VaR provides a baseline risk estimate, but underestimates extreme losses  
- CVaR highlights significant tail risk in the portfolio  
- Stress testing shows that the portfolio is sensitive to broad market downturns

## Tools Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Jupyter Notebook 

## About Me
Currently working in risk management with exposure to market operations and keen interest in building practical risk analytics models aligned with real-world scenarios.
