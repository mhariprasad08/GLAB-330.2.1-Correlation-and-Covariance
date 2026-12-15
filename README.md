# GLAB 330.2.1: Covariance & Correlation Coefficient Analysis

**Author:** Michael Hariprasad  
**Course:** Per Scholas — Data Analytics  
**Workbook:** `GLAB_330_2_1_Covariance_Correlation.xlsx`

---

## Project Summary
This lab examines how daily temperature (°C) relates to ice cream sales ($) across a three-day observation window. Using Excel formulas, the workbook breaks down the step-by-step math and formulas behind **covariance**, **variance**, **standard deviation**, and the **correlation coefficient ($r$)**, supported by two visual charts.

---

## Input Dataset
| Observation | Temperature $X$ (°C) | Ice Cream Sales $Y$ ($) |
| :--- | :---: | :---: |
| Day 1 | 20 | $100 |
| Day 2 | 25 | $120 |
| Day 3 | 15 | $80 |

---

## How the Workbook Is Structured

### 1. Observation Table (`A5:H10`)
Each row calculates daily deviations from the mean, cross-products, and squared deviations dynamically:
* **Deviations (`D6:E8`):** `=B6-B10` for temperature (`0`, `5`, `-5`) and `=C6-C10` for sales (`0`, `20`, `-20`).
* **Cross-Products (`F6:F8`):** `=D6*E6` yields `0`, `100`, and `100` (summing to `200` in `F9`).
* **Squared Deviations (`G6:H8`):** `=D6^2` and `=E6^2` produce totals of `50` (`G9`) and `800` (`H9`).

### 2. Statistical Summary (`A13:E21`)
All final metrics use population formulas ($N = 3$) referencing the observation table:

| Metric | Result | Excel Formula | What It Tells Us |
| :--- | :---: | :--- | :--- |
| **Mean Temperature ($\bar{X}$)** | `20.00 °C` | `=AVERAGE(B6:B8)` | Baseline average temperature |
| **Mean Ice Cream Sales ($\bar{Y}$)** | `$100.00` | `=AVERAGE(C6:C8)` | Baseline average daily sales |
| **Population Covariance** | `66.67` | `=SUM(F6:F8)/COUNT(B6:B8)` | Positive value confirms both variables move together |
| **Temperature Variance ($\sigma^2_X$)** | `16.67` | `=AVERAGE(G6:G8)` | Average squared spread in temperature |
| **Sales Variance ($\sigma^2_Y$)** | `266.67` | `=AVERAGE(H6:H8)` | Average squared spread in sales |
| **Temperature Std. Dev. ($\sigma_X$)** | `4.08 °C` | `=SQRT(C17)` | Typical daily variation around mean temperature |
| **Sales Std. Dev. ($\sigma_Y$)** | `$16.33` | `=SQRT(C18)` | Typical daily variation around mean sales |
| **Correlation Coefficient ($r$)** | `1.00` | `=C16/(C19*C20)` | Perfect positive linear relationship |

---

## Visual Representations

### Daily Movement Across Days 1–3
![Temperature and Ice Cream Sales Across Days](images/trend_chart.png)

This line chart tracks Temperature (°C) and Ice Cream Sales ($) across Days 1, 2, and 3. Both series rise together from Day 1 to Day 2 and fall together on Day 3, visually reinforcing the positive covariance between the two variables.

### Correlation Scatter Plot & Trendline
![Correlation Scatter Plot](images/scatter_correlation_chart.png)

This scatter plot compares Temperature (°C) on the horizontal axis against Ice Cream Sales ($) on the vertical axis. All three observations align along a straight upward trendline, supporting the correlation coefficient of $r = +1.00$.

---

## Conclusion
With a population covariance of **66.67** and a correlation coefficient of **+1.00**, the data shows a direct positive linear relationship: Higher daily temperatures consistently correspond to higher ice cream sales.
