# Presentation and report crosswalk

The [16-slide group presentation](../final/documents/presentation.pptx) sets the order below. The [analytical report](../final/documents/analytical_report.docx) supplies the methods, full results and diagnostics. Slides 1 and 3 cover the descriptive overview. Slides 4–14 cover the four research questions.

| Slides | Content | Final figure and table files | Report |
| --- | --- | --- | --- |
| 1 | 2025 destination map, estimated export capacity in GW-equivalent | [Destination map](../final/figures/overview/export_capacity_map_2025.png) | §3.1 |
| 2 | Central question and RQ, source and method matrix | Table in the [presentation](../final/documents/presentation.pptx) | §§1–2 |
| 3 | Monthly regional exports, value in USD and estimated capacity in GW-equivalent | [Regional value](../final/figures/overview/regional_monthly_export_value.png), [regional capacity](../final/figures/overview/regional_monthly_export_capacity.png) | §3.1 |
| 4 | RQ1 country-level GDP and population regressions | [Country panels](../final/figures/rq1_market_size/rq1_country_level_gdp_population.png), [four-model table](../final/tables/rq1_market_size/rq1_regression_results.csv) | §3.2, Figure 1 in that section |
| 5 | RQ1 regional GDP and population regressions | [Region panels](../final/figures/rq1_market_size/rq1_region_level_gdp_population.png), [combined report figure](../final/figures/rq1_market_size/rq1_gdp_population_regressions.png) | §3.2, Figure 1 in that section |
| 6 | RQ2 annual unadjusted irradiation–export scatterplots | [Irradiation by year](../final/figures/rq2_solar_resource/rq2_irradiation_by_year.png) | §3.3, Figure 3.3a in the presentation |
| 7–9 | RQ2 control specification, adjusted result and four-model robustness comparison | [Adjusted irradiation plot](../final/figures/rq2_solar_resource/rq2_adjusted_irradiation.png), [model estimates](../final/tables/rq2_solar_resource/rq2_regression_results.csv) | §3.3, Figure 3.3b and Table 3.3 |
| 10 | RQ3 prior-year installed PV capacity and subsequent combined exports | [Main figure](../final/figures/rq3_installed_capacity/exports_vs_lagged_installed_capacity.png), [annual matched sample](../final/tables/rq3_installed_capacity/annual_matched_sample.csv), [model estimates](../final/tables/rq3_installed_capacity/model_estimates.csv) | §3.4, Figure 3.4 and annual summary table |
| 11 | RQ3 IRENASTAT–Ember source check and sensitivity estimates | [Source comparison](../final/figures/rq3_installed_capacity/installed_capacity_source_comparison.png), [source agreement](../final/tables/rq3_installed_capacity/installed_capacity_source_agreement.csv), [model estimates](../final/tables/rq3_installed_capacity/model_estimates.csv) | §3.4, Figure 3.4a and validity checks |
| 12 | RQ3 residual diagnostic, presentation backup | [Residual diagnostic](../final/supporting/rq3_installed_capacity/residual_diagnostic.png) | §3.4, Figure 3.4b |
| 13–14 | RQ4 panel-export trend model, seven regional slope estimates and slide table comparing Europe and Asia | [Slope comparison](../final/figures/rq4_regional_trends/rq4_regional_trend_estimates.png), [all regions](../final/tables/rq4_regional_trends/rq4_regional_trend_coefficients.csv), [Europe–Asia slide table](../final/tables/rq4_regional_trends/rq4_europe_asia_market_scale.csv) | §4, Table 4.2 |
| 15–16 | Findings, product coverage, limitations and next steps | Summary in the [presentation](../final/documents/presentation.pptx) | §§5–7 |

## Version checks

- **RQ1** estimates four simple OLS models using GDP in current USD and total population. The report's phrase “95% significance level” should read “5% significance level” to match its 95% confidence convention.
- **RQ2 and RQ3** use separate models and samples. The RQ2 main irradiation slope is 0.1036 (p = 0.0151, 540 destination-years), with prior installed capacity among its controls. The RQ3 installed-capacity slope is 0.594 (95% CI 0.484–0.703, 566 destination-years), with region and year indicators and destination-clustered standard errors.
- **RQ4** uses panels only. The Europe–Asia slide table reports each slope's p-value against zero. The direct Asia–Europe slope contrast uses a separate Holm-adjusted p-value of 0.7579.
- **Product scope** is stated on slide 16. RQ1–RQ3 combine panels, cells and wafers. RQ4 covers panels. Ember estimated export capacity is a trade measure.
