# Seasonality, Structural Breaks & Gravity Model Analysis of UK International Retail

> **[Read the Full Interactive HTML Report on RPubs](https://rpubs.com/Sabeti/uk-retail-seasonality-gravity-model)**

An event-study and econometric analysis of the **Online Retail II** dataset (2010–2011), enriched with **geospatial distances from London** and **2010 World Bank macroeconomic indicators** (GDP per capita and population).

---

## Project Objectives

1. **Quantify Seasonal Dependence:** Measure the true post-Christmas revenue drop across international markets after eliminating calendar-length bias.
2. **Detect Structural Breaks & B2B Resilience:** Separate holiday-driven retail (B2C) cliffs from recurring or counter-cyclical wholesale (B2B) accounts.
3. **Identify Untapped Growth Markets:** Estimate a cross-sectional **Gravity Model of International Trade** to benchmark actual sales against macroeconomic potential.

---

## Methodology

* **Equal 85-Day Windows:** To prevent unequal-period distortion, pre-Christmas (**Oct 1 – Dec 24, 2010**) is compared against an exact post-Christmas mirror (**Dec 25, 2010 – Mar 19, 2011**).
* **Domestic Scale Separation:** The UK domestic market is reported explicitly as a benchmark so international markets remain readable on an undistorted linear axis.
* **Data Enrichment:** Transaction records are merged with country distances from London and official 2010 World Bank (`WDI`) figures for GDP per capita and population across **34 international markets**.

---

## Key Visual Findings

### 1. Pre- vs. Post-Christmas Revenue Shift (Top 15 Markets)
14 of the top 15 markets contract sharply after December 25—including the **UK (-62%)**, **Norway (-86%)**, **Switzerland (-69%)**, **Japan (-56%)**, **Italy (-55%)**, and **Germany (-52%)**. Two strategic exceptions stand out: the **Netherlands (-19%)** retains most of its Q1 volume and overtakes Germany, while **Australia (+78%)** expands counter-cyclically.

![Top 14 International Markets Revenue Dumbbell](top14_christmas_dumbbell_revenue.png)

### 2. Revenue Accumulation Speed & Weekly Regime Change
Cumulative curves reveal a visible structural kink (flattening slope) immediately on December 25 across the UK, France, EIRE, Germany, and Spain, whereas the Netherlands maintains a steady trajectory and Australia accelerates. Measuring weekly growth against each market's Jan–Oct 2010 baseline further highlights earlier wholesale restocking peaks in EIRE and Spain, and minimal Christmas sensitivity in Israel and the UAE.

![Cumulative Sales Revenue Across 10 Markets](plot3_cumulative_revenue.png)
![Weekly Sales Growth Regime Change Across 10 Markets](christmas_regime_change_10countries.png)

---

## Econometric Analysis: Log-Log Gravity Model

To evaluate macroeconomic drivers of export revenue across the 34 international markets (excluding domestic UK), the following cross-sectional OLS model is estimated:

$$\ln(\text{Revenue}_i) = \beta_0 + \beta_1 \ln(\text{Distance}_i) + \beta_2 \ln(\text{GDP per capita}_i) + \beta_3 \ln(\text{Population}_i) + \varepsilon_i$$

| Variable | Elasticity (Estimate) | Std. Error | t-value | p-value | Economic Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Intercept** | -0.1517 | 4.5197 | -0.034 | 0.9735 | Baseline constant |
| **Log Distance from London (km)** | **-0.9188** | 0.2064 | -4.451 | **0.0001 \*\*\*** | +10% distance → **-9.2%** revenue |
| **Log GDP per Capita (2010, USD)** | **+1.1587** | 0.2745 | 4.221 | **0.0002 \*\*\*** | +10% income → **+11.6%** revenue (luxury/discretionary elasticity > 1) |
| **Log Population (2010)** | **+0.2762** | 0.1164 | 2.373 | **0.0242 \*** | +10% population → **+2.8%** revenue |

*Model Fit: $N = 34$ | $R^2 = 0.6435$ | Adjusted $R^2 = 0.6078$ | $F(3, 30) = 18.05$ ($p = 6.99 \times 10^{-7}$)*

### Market Opportunity Map (Actual vs. Predicted Revenue)
Countries above the 45-degree benchmark (**EIRE, Netherlands, Australia, Japan**) outperform macroeconomic expectations due to strong wholesale relationships or cultural/linguistic proximity. Countries below the line—most notably **Belgium**, alongside **Norway, Switzerland, Italy, and Austria**—represent wealthy, proximate European markets operating below predicted potential.

![Gravity Model Market Opportunity Map](gravity_model_market_opportunity.png)

---

## Strategic Recommendations & Limitations

* **Expand in High-Potential European Neighbors:** Prioritize **Belgium, Norway, Switzerland, Italy, and Austria**, where low shipping distance and high purchasing power offer the strongest ROI.
* **Protect Q1 Wholesale Anchors:** Retain core B2B accounts in the **Netherlands, EIRE, and Australia** to stabilize cash flow when UK and German retail demand drops 50–62% post-holiday.
* **Limitations:** Estimates are based on a single cross-section ($N = 34$) and serve as structural benchmarking signals rather than causal parameters. Positive residuals in EIRE, Australia, and South Africa likely capture omitted variables such as shared language (English), Commonwealth trade links, and concentrated wholesale buyers.

---

## Repository Structure & Tech Stack

* `Retail_Report.Rmd` — Full reproducible R Markdown source file (code, tables, and commentary)
* `*.png` — High-resolution (300 DPI) final visualizations
* **Tools & Packages:** R, `tidyverse`, `lubridate`, `ggplot2`, `ggrepel`, `WDI`, `countrycode`, `knitr`, `rmarkdown`
