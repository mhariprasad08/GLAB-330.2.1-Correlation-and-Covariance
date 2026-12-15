# GLAB 330.2.1 – Correlation Coefficient and Covariance

## Overview
This project calculates the covariance, variance, standard deviation, and correlation coefficient between daily temperature (°C) and ice cream sales ($) over a 3-day dataset in Excel, paired with two visualizations confirming the relationship.

## Dataset
| Day | Temperature X (°C) | Ice Cream Sales Y ($) |
| :--- | :---: | :---: |
| Day 1 | 20 | 100 |
| Day 2 | 25 | 120 |
| Day 3 | 15 | 80 |

## Calculation Steps Performed
1. **Means & Sums (`B9:H10`, `C14:C15`):** Calculated baseline means with `=AVERAGE(B6:B8)` (`20`) and `=AVERAGE(C6:C8)` (`100`), and verified totals with `=SUM(...)` (`60` for temperature and `300` for sales).
2. **Deviations from the Mean (`D6:E8`):** Subtracted each variable's mean from each day's value using `=B6-$B$10` (`0`, `5`, `-5`) and `=C6-$C$10` (`0`, `20`, `-20`).
3. **Cross-Products & Covariance (`F6:F8`, `F9`, `C16`):** Multiplied daily deviations (`=D6*E6` `0`, `100`, `100`), summed them to `200` (`=SUM(F6:F8)`), and divided by $N = 3$ (`=SUM(F6:F8)/COUNT(B6:B8)`) for a population covariance of **`66.67`**.
4. **Squared Deviations & Variance (`G6:H8`, `G9:H9`, `C17:C18`):** Squared each deviation (`=D6^2` and `=E6^2` sums of `50` and `800`) and averaged them (`=AVERAGE(G6:G8)` and `=AVERAGE(H6:H8)`) for population variances of **`16.67`** (Temperature) and **`266.67`** (Ice Cream Sales).
5. **Standard Deviation (`C19:C20`):** Took the square root of each variance (`=SQRT(C17)` and `=SQRT(C18)`), giving **`4.08`** (Temperature) and **`16.33`** (Ice Cream Sales).
6. **Correlation Coefficient (`C21`):** Divided covariance by the product of both standard deviations (`=C16/(C19*C20)`), resulting in **`1.00`** (strong positive linear correlation).

## Visualizations
* **Chart 1 – Temperature & Ice Cream Sales Across Days:** Line chart tracking daily Temperature and Ice Cream Sales across Days 1–3, showing both moving together in the same direction.

* **Chart 2 – Correlation: Temperature (°C) vs. Ice Cream Sales ($):** Scatter plot of Temperature vs. Ice Cream Sales with a linear trendline showing a straight upward slope.

## Key Takeaway
The positive covariance (`66.67`) and correlation coefficient (`+1.00`) confirm a direct positive relationship: as daily temperature increases, ice cream sales increase as well.
