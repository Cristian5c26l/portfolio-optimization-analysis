# Investment Portfolio Optimization Analysis 📈

An algorithmic approach to financial asset allocation using **Python and Machine Learning**. This project implements **Linear Regression models** and Modern Portfolio Theory (MPT) principles to construct an optimized investment portfolio that maximizes the risk-adjusted return (Sharpe Ratio).

## 📋 Project Overview
The goal of this project is to analyze historical stock data from global companies to determine the optimal weight allocation for a diversified portfolio. By leveraging **Linear Regression for trend analysis** and calculating statistical metrics such as expected returns, volatility (standard deviation), and the Sharpe Ratio, the model provides a data-driven recommendation for investment strategy.

**Companies Analyzed:**
* **Goldman Sachs (GS)** - Financial Services
* **BHP Group (BHP)** - Mining & Metals
* **ArcelorMittal (MT)** - Steel Manufacturing
* **Cemex (CX)** - Building Materials

## 🛠️ Technologies & Tools
* **Python 3.x**
* **Pandas & NumPy:** For data manipulation and vectorization.
* **Matplotlib / Seaborn:** For plotting risk-return profiles and efficient frontiers.
* **Scikit-Learn:** Used for **Linear Regression modeling** and statistical validation.
* **Jupyter Notebook:** Interactive development environment.

## 📊 Key Findings & Results
After performing the statistical analysis and optimization algorithms, the model yielded the following conclusions:

* **Optimal Strategy:** The analysis identified that to maximize the **Sharpe Ratio** (efficiency between risk and return), the portfolio should be heavily weighted towards **Goldman Sachs**.
* **Allocation Recommendation:**
    * **Goldman Sachs:** ~93% allocation.
    * **Cemex:** ~6% allocation.
    * **BHP & ArcelorMittal:** 0% allocation (due to lower risk-adjusted contribution).
* **Risk Interpretation:** The model successfully filtered out assets that added volatility without proportional returns, prioritizing stability and consistent historical performance.

## 🚀 How to Run
1.  Clone this repository:
    ```bash
    git clone [https://github.com/Cristian5c26l/portfolio-optimization-analysis.git](https://github.com/Cristian5c26l/portfolio-optimization-analysis.git)
    ```
2.  Install the required libraries:
    ```bash
    pip install pandas numpy matplotlib scikit-learn jupyter
    ```
3.  Open the Jupyter Notebook:
    ```bash
    jupyter notebook portfolio-optimization-analysis.ipynb
    ```

---
*Author: Cristian Hernández Resendiz*
