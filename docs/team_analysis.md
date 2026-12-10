# Team analysis and reproduction

Run these notebooks with the Python packages and data paths listed in the repository README and the [data-source guide](../data/README.md). Run cells in order from the repository root or from the `analysis/` directory. Each notebook writes its recreated outputs to its own directory under `build/`. The curated copies in `final/` are the presentation figures or report tables.

## RQ1 · GDP and population · Xuan Zhou

- Run [rq1_market_size.ipynb](../analysis/rq1_market_size.ipynb) with the frozen monthly Ember data and the World Bank total population and current-dollar GDP downloads.
- The notebook combines panels, cells and wafers, matches exports and indicators by destination and year, and compares destination means and regional averages over 2022–2025. The four simple regressions use `log10(1 + export capacity in MW)` and `log10(GDP)` or `log10(population)`. The reported models contain 197 destination observations and seven regional observations.
- Use the [four-panel figure](../final/figures/rq1_market_size/rq1_gdp_population_regressions.png) and [regression table](../final/tables/rq1_market_size/rq1_regression_results.csv) in the repository. Slides 4 and 5 use separate [country](../final/figures/rq1_market_size/rq1_country_level_gdp_population.png) and [region](../final/figures/rq1_market_size/rq1_region_level_gdp_population.png) panels copied from the revised presentation.
- The [country averages](../final/supporting/rq1_market_size/rq1_country_averages.csv) and [regional averages](../final/supporting/rq1_market_size/rq1_region_averages.csv) come from the current model's matched rows. The earlier repository-root CSVs were a separate export, including 199 country rows in the old country table. The four-panel image and notebook are from the [team's November 10 integration](https://github.com/Amyzzz17/ZhengWangZhouLi/commit/bb734b9).

## RQ2 · Solar irradiation · Ziyan Wang

- Run [rq2_solar_resource.ipynb](../analysis/rq2_solar_resource.ipynb) with the frozen Ember export CSV and the processed NASA POWER annual irradiation and country-year controls tables.
- The presentation model uses panels, cells and wafers combined across 2022–2025. It uses 540 country-years from 155 destinations with each of 12 months represented by at least one product and complete positive variables for the log specification. The main model estimates the relationship with annual irradiation after adjusting for population, real income per person, prior-year installed PV, region and year. The inference clusters by destination. The output measures a sum of product-stage capacity equivalents.
- Slides 6 and 8 use the [annual comparison](../final/figures/rq2_solar_resource/rq2_irradiation_by_year.png) and [adjusted relationship](../final/figures/rq2_solar_resource/rq2_adjusted_irradiation.png). The [regression table](../final/tables/rq2_solar_resource/rq2_regression_results.csv) supplies the estimates, sample counts, intervals and p-values for slide 9. See the [model diagnostic](../final/supporting/rq2_solar_resource/rq2_model_diagnostics.png) for the residual checks.
- The older panels-only scope appears in the previous repository README and in a different notebook. The revised slide model is documented in the team's all-products notebook at [the November 17 commit](https://github.com/Amyzzz17/ZhengWangZhouLi/commit/929dd0c).

## RQ4 · Regional panel export trends · Amy Zheng

- Run [rq4_regional_trends.ipynb](../analysis/rq4_regional_trends.ipynb) with the frozen Ember data. It keeps panels and destination-country records, estimates a linear trend for each region with calendar-month effects, and applies the Driscoll–Kraay covariance estimator at six months of lag. It fits 336 observations covering seven regions that each have all 48 months.
- Use the [monthly panel export chart](../final/figures/rq4_regional_trends/rq4_monthly_panel_capacity.png), [regional trend chart](../final/figures/rq4_regional_trends/rq4_regional_trend_estimates.png) and [regional trend table](../final/tables/rq4_regional_trends/rq4_regional_trend_coefficients.csv). The table includes cumulative GW for 2022–2025 and slopes in GW per month.
- The notebook also exports the overall equal-slopes test, Holm-adjusted pairwise comparisons, lag-sensitivity and residual checks. The regression and figures are from the [team's regional trend commit](https://github.com/Amyzzz17/ZhengWangZhouLi/commit/555fe4d).
