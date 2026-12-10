# Data sources and exact inputs

Run these commands from the repository root. `data/raw/` holds publisher files. `data/processed/` holds the team's frozen analysis inputs for RQ2. Notebooks write regenerated results to `build/`.

## Included snapshots

| File under `data/raw/` | Source and scope | Used by |
| --- | --- | --- |
| `mart_solar_exports_full_release_monthly.csv` | [Ember China Solar PV Exports](https://ember-energy.org/data/china-solar-exports-data/) based on the General Administration of Customs of China. The exact team CSV also appears at the [source commit](https://github.com/Amyzzz17/ZhengWangZhouLi/blob/929dd0c338fd4d38f6f519d077b2b153f5300ba3/data/Raw/mart_solar_exports_full_release_monthly.csv). Ember releases this dataset under [CC BY 4.0](https://ember-energy.org/data/china-solar-exports-data/). | Overview and RQ1–RQ4 |
| `ember_yearly_solar_capacity_country_2021_2024.csv` | [Ember Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/), CC BY 4.0. Project extract from the [global CSV](https://files.ember-energy.org/public-downloads/generation/outputs/release_generation_yearly_global.csv), filtered to 2021–2024, Solar, country/economy, and reported capacity. Retained fields are Area, ISO 3 code, Year, Area type, Electricity source, Capacity (GW), Continent and Ember region. | RQ3 |
| `world_bank_gdp_current_usd.csv` | World Bank World Development Indicators [GDP (current US$), NY.GDP.MKTP.CD](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD), CC BY 4.0. Team snapshot dated 2026-10-08. | RQ1 |
| `world_bank_population.csv` | World Bank World Development Indicators [Population, total, SP.POP.TOTL](https://data.worldbank.org/indicator/SP.POP.TOTL), CC BY 4.0. Team snapshot dated 2026-10-08. | RQ1 |
| `world_countries_50m.geojson` | [Natural Earth 1:50m Admin 0 boundaries](https://github.com/nvkelso/natural-earth-vector/blob/9380cca83db5f9aef52d5e762765100745f84b27/geojson/ne_50m_admin_0_countries.geojson), [public domain](https://www.naturalearthdata.com/about/terms-of-use/). | Overview map |

## RQ2 country-year inputs

Retrieve the team's frozen irradiation and control files from the exact commit used to assemble the template. The controls contain total population, real GDP per capita in constant 2015 USD, and prior-year installed PV capacity in MW. Use the frozen files for exact reproduction. The irradiation field is annual global horizontal irradiation in kWh/m²/year, aggregated to ISO3 country-years from the [NASA POWER](https://power.larc.nasa.gov/) solar resource grids. Indicators and stock sources are listed in the [analysis report](../final/documents/analytical_report.docx) and include [World Bank population](https://data.worldbank.org/indicator/SP.POP.TOTL), [World Bank real GDP per capita](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD) and [IRENASTAT](https://pxweb.irena.org/pxweb/en/IRENASTAT).

```bash
mkdir -p data/processed
snapshot=https://raw.githubusercontent.com/Amyzzz17/ZhengWangZhouLi/929dd0c338fd4d38f6f519d077b2b153f5300ba3
curl -fL "$snapshot/data/Processed/solar_radiation_country_year.csv" \
  -o data/processed/nasa_power_solar_irradiation_country_year.csv
curl -fL "$snapshot/data/Processed/solar_radiation_country_year_2022_2025.csv" \
  -o data/processed/rq2_country_year_controls.csv
```

## RQ3 IRENASTAT inputs

The preferred exact inputs are the team's saved CSV and API metadata from the original analysis workspace. If you have that checkout, copy the two files under its `data/Raw/` into this repository's `data/raw/` using their original filenames below. Both are listed in [checksums.sha256](checksums.sha256).

- `irenastat_solar_pv_installed_capacity_2021_2024.csv`
- `irenastat_country_capacity_metadata_2026-09-28.json`

For a fresh download, fetch the IRENASTAT API metadata and use the [saved PxWeb query](queries/irenastat_solar_pv_capacity_query.json). The query selects all country/area entries, Solar photovoltaic, Electrical Installed Capacity (MW), all grid connections and years 2021–2024. The notebook uses the metadata to map labels to ISO3 codes. Compare hashes to confirm the exact study snapshot because publishers may revise these data. If the hashes differ, label the run as a current-data reproduction and use the archived study tables when citing the submitted estimates. [IRENASTAT browser](https://pxweb.irena.org/pxweb/en/IRENASTAT), [IRENA terms](https://www.irena.org/terms-and-conditions).

```bash
endpoint='https://pxweb.irena.org/api/v1/en/IRENASTAT/Power%20Capacity%20and%20Generation/Country_ELECSTAT_2026_H2_PX.px'
curl -fL "$endpoint" -o data/raw/irenastat_country_capacity_metadata_2026-09-28.json
curl -fL -H 'Content-Type: application/json' \
  --data-binary @data/queries/irenastat_solar_pv_capacity_query.json "$endpoint" \
  -o data/raw/irenastat_solar_pv_installed_capacity_2021_2024.csv
```

Once all optional inputs are present, compare exact bytes with `sha256sum -c data/checksums.sha256` on Linux or `shasum -a 256 -c data/checksums.sha256` on macOS.

## Variable conventions

- Ember `Amount (USD)` is recorded customs value. `Capacity (MW)` is an estimated product-specific capacity equivalent. GW equivalent is MW divided by 1,000. Panels, cells and wafers are distinct supply-chain stages.
- `Area` is the reporting destination. Overview and RQ1–RQ3 use panels, cells and wafers. RQ4 uses panels only. Coverage rules and country/region crosswalks are documented in each notebook.
- Year-end destination installed PV capacity is a stock measured in IRENA MW or Ember GW. RQ3 pairs 2021–2024 stock with the following year's 2022–2025 export flow.
- `final/tables/` contains results tables. Input and diagnostic tables retain their own status in the [file migration map](../docs/file_migration.csv).
