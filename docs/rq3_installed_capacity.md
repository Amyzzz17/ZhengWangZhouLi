# RQ3 · Existing PV market and subsequent exports

Reynold Li prepared the RQ3 analysis for report section 3.4 and presentation slides 10–12. The analysis joins installed capacity at the end of 2021–2024 to exports of panels, cells and wafers in 2022–2025. The main sample has 566 destination-years across 165 destinations, each with twelve recorded months and a matched IRENA value. The estimated slope is 0.594 (95% CI 0.484–0.703) in a log(1 + GW) model with region and year indicators and destination-clustered standard errors.

| Placement | File | Content |
| --- | --- | --- |
| Slide 10 and §3.4 main result | [Exports vs. lagged installed PV](../final/figures/rq3_installed_capacity/exports_vs_lagged_installed_capacity.png) | Four annual scatterplots and descriptive annual fits. |
| Slides 10–11 and §3.4 model estimates | [Model estimates](../final/tables/rq3_installed_capacity/model_estimates.csv) | Main estimate and the three slide 11 sensitivities, with sample sizes and uncertainty. |
| Slide 11 and §3.4 source check | [IRENA–Ember comparison](../final/figures/rq3_installed_capacity/installed_capacity_source_comparison.png) · [Source agreement table](../final/tables/rq3_installed_capacity/installed_capacity_source_agreement.csv) | Comparison across 799 overlapping source country-years. Spearman ρ = 0.997. |
| §3.4 descriptive table | [Annual matched sample](../final/tables/rq3_installed_capacity/annual_matched_sample.csv) | Annual sample counts, combined exports, median lagged installed capacity and rank correlations. |
| Slide 12, appendix diagnostic | [Residual diagnostic](../final/supporting/rq3_installed_capacity/residual_diagnostic.png) | Residuals spread further at larger fitted values. Spearman ρ = 0.65 for absolute residuals versus fitted values. |
| Supporting checks | [Match audit](../final/supporting/rq3_installed_capacity/installed_capacity_match_audit.csv) · [Product scope audit](../final/supporting/rq3_installed_capacity/export_product_scope_audit.csv) · [Export-value sensitivity](../final/supporting/rq3_installed_capacity/alternative_export_value_estimate.csv) | Coverage before and after the IRENA join, totals by product, and an alternate outcome in USD. |

Open [the RQ3 notebook](../analysis/rq3_installed_capacity.ipynb) for the ISO3 crosswalk, lagged join, annual coverage rules, regression and diagnostics. Place the four input files below in `data/raw/` and execute the notebook from the repository root.

| Input file | Required data |
| --- | --- |
| `mart_solar_exports_full_release_monthly.csv` | Ember China Solar Exports monthly snapshot. |
| `ember_yearly_solar_capacity_country_2021_2024.csv` | Ember Yearly Electricity Data, solar capacity in GW by country/economy in 2021–2024. |
| `irenastat_solar_pv_installed_capacity_2021_2024.csv` | IRENASTAT electrical installed capacity in MW, solar photovoltaic, all grid connections, country/area, 2021–2024. |
| `irenastat_country_capacity_metadata_2026-09-28.json` | IRENASTAT table metadata supplying country labels and ISO3 codes. |

```bash
python -m jupyter nbconvert --to notebook --execute \
  analysis/rq3_installed_capacity.ipynb --output rq3_installed_capacity_executed.ipynb \
  --output-dir build/rq3_installed_capacity --ExecutePreprocessor.timeout=600
```

Regenerated charts, aggregate tables, audits and working data are written to `build/rq3_installed_capacity/`. The notebook works from the saved snapshots. The three official sources and IRENA query table are linked below.

[Ember China Solar Exports](https://ember-energy.org/data/china-solar-exports-data/) · [Ember Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/) · [IRENASTAT query table](https://pxweb.irena.org/pxweb/en/IRENASTAT/IRENASTAT__Power%20Capacity%20and%20Generation/Country_ELECSTAT_2026_H2_PX.px/)
