# COVID19_2022_Mortality Analysis In 4 Countries Data Story

![COVID-19 2022 Mortality Analysis — Sudan, Egypt, Kenya & South Africa](./Banner%20image.jpg)
#RAW Data Source
https://github.com/owid/covid-19-data/blob/master/public/data/cases_deaths/total_deaths_per_million.csv 
#### Data Quesion
- A public-health editor needs accurate 2022 COVID-19 mortality comparisons across Sudan, Egypt, Kenya, and South Africa. So the main query was: Which comparison to publish and how to interpret it's data.

### Why `per million` (`deaths per million`) Was Selected as the measure of comparison

Raw cumulative death counts can be misleading when comparing countries with substantially different population sizes, as larger populations naturally accumulate higher raw totals even at lower per-capita risk levels. Using **`total_deaths_per_million`** (reported deaths per million inhabitants) normalizes mortality across **Egypt**, **Kenya**, **South Africa**, and **Sudan**, enabling fair cross-country comparison on a standardized population scale and supporting clearer public health interpretation.

### Data Quality & Cleaning Notes (2022)
- **Scope:** Filtered `total_deaths_per_million` across 2022 (365 daily records) for **Sudan**, **Egypt**, **Kenya**, and **South Africa**.
- **Completeness (`Blanks`):** Checked all four country columns and confirmed **zero missing/blank values** across the 365-day window.
- **Monotonicity Check (`Diff < 0`):** Computed day-over-day differences (`Current Day - Previous Day`) and filtered for values less than `0`; confirmed **zero negative values**, indicating no unexpected drops in the cumulative metric.
- **Reporting Cadence & Flat Periods (`Diff = 0`):** Observed multi-day stretches where daily differences equal `0` followed by discrete jumps/updates, reflecting a step-like ("staircase") reporting cadence rather than uniform day-by-day updates.
- **Retention & Aggregation Decision:** Retained all 365 daily records without dropping or altering flat periods to preserve authentic reporting patterns. When summarizing cumulative per-million values across time or months, used `Average` (instead of `Sum`) to prevent inflating cumulative figures.

### 2022 Annual Comparison & Key Insights

To capture both baseline burden and within-year dynamics across all 365 days of 2022, four metrics were computed and formatted to two decimal places in `08_Start_End_2022`:

| Country | Start of 2022 | End of 2022 (Dec 31) | Net Change (2022) |
| :--- | :---: | :---: | :---: |
| **Egypt** | 191.54 | 220.23 | 28.69 |
| **Kenya** | 98.78 | 104.84 | 6.06 |
| **South Africa** | 1455.20 | 1644.29 | 189.09 |
| **Sudan** | 66.78 | 101.13 | 34.34 |

#### Highlights & Analytical Interpretation
- **Baseline vs. Within-Year Net Change:** Pairing side-by-side clustered column charts for **Start of 2022 Deaths per Million** and **Net Change in Reported COVID-19 Deaths per Million (2022)** reveals an important distinction between cumulative burden and 2022 net velocity.
- **Sudan vs. Egypt & Kenya:** Although Egypt entered and exited 2022 with a higher cumulative rate than Sudan (`220.23` vs. `101.13` per million), Sudan experienced a larger net increase during 2022 (`+34.34` vs. `+28.69` per million), while Kenya showed the smallest net rise (`+6.06` per million). South Africa remained highest on both metrics (`1455.20` start; `+189.09` net change).

![COVID-19 Deaths Comparison](deaths_comparison_charts.png)

#### **Staircase pattern**
- Periodic staircase pattern was recognize, and a 7 day moving average chart was made to notice if it would smoothen the sharp periodic pattern noted in the daily differences chart. And Indeed, 7 day moving average demonstrates a smoothen pattern.
  ![Staircase pattern](staircase_pattern.png)
  **Reporting Context:** Periodic step-like jumps following zero-change days ("staircase" reporting pattern) indicate batch or delayed reporting updates rather than uniform daily counts, which should be considered when interpreting short-term shifts.
  
#### **Single Jump was noticed in Sudan 2022 Trend:**
- Interestingly, Sudan had a major increase during a single day of the year which was: 6th of March.
- Accordingly, the net change of 2022 was compared to the net change without that day, and the numbers were totally different, as Sudan has a total 2022 net change of 34.34 which dropped magnificently into 14.96 when calculating the net change without the single day (6 March).
- So 56% of Sudan net change in 2022 comes from a single day report!
![Net Change Comparison Without 6 March](Net_Change_Comparison_Without_6_March.png)

  #### Main Recommendation
- In addition to publishing the comparison between Net change during 2022 and baseline cumulative values, we recommend also highlighting the massive difference in Sudan net change as a result of only one day during the whole year. Which requires further investigation on the cause of that jump. To identify whether it was an aggregate report rathar than a single day increase.
#### Limitation
- The analysis relies on reported deaths. The significant increase in Sudan may partially reflect improvements in the country's reporting infrastructure rather than a purely higher mortality rate. Underreporting remains a major challenge in cross-country comparisons and readers should interpret these spikes with caution.
