# China’s Solar PV Exports, 2022–2025

ENVIRON 712L group project by Amy Zheng, Ziyan Wang, Xuan Zhou and Reynold Li. The project examines how market size, solar resource, prior installed PV capacity and regional trends can inform destination-market priorities for Chinese solar PV exporters.

## Final deliverables

- [Group presentation](final/documents/presentation.pptx) and [analytical report](final/documents/analytical_report.docx)
- [Slide-by-slide figure and table index](docs/presentation_crosswalk.md)
- [Final figures](final/figures/) and [final tables](final/tables/) by research question
- [Supporting diagnostics and sensitivity checks](final/supporting/)
- [Earlier work and archived variants](archive/README.md)

| Section | Presentation | Code |
| --- | --- | --- |
| Overview · export destinations and regional value/capacity | Slides 1–3 | [Destination map](analysis/overview_export_capacity_map.ipynb), [regional value](analysis/overview_regional_export_value.ipynb), [regional capacity](analysis/overview_regional_export_capacity.ipynb) |
| RQ1 · GDP and population | Slides 4–5 | [Market size](analysis/rq1_market_size.ipynb) |
| RQ2 · Solar irradiation | Slides 6–9 | [Solar resource](analysis/rq2_solar_resource.ipynb) |
| RQ3 · Prior-year installed solar PV capacity | Slides 10–12 | [Installed capacity](analysis/rq3_installed_capacity.ipynb), [Reynold’s figure and table index](docs/rq3_installed_capacity.md) |
| RQ4 · Regional export trends | Slides 13–14 | [Regional trends](analysis/rq4_regional_trends.ipynb) |

The overview and RQ1–RQ3 combine panels, cells and wafers. RQ4 uses panels only. Value is reported in USD. Estimated export capacity uses Ember’s product-stage capacity-equivalent measure.

## Reproduce the analysis

Use Python 3.9 with the versions in [requirements.txt](requirements.txt). Install dependencies and retrieve the specified inputs for RQ2 and RQ3 using the [data and source guide](data/README.md). The exact inputs for the overview, RQ1 and RQ4 are included.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute analysis/rq3_installed_capacity.ipynb \
  --output-dir build/executed_notebooks --ExecutePreprocessor.timeout=600
```

To run another section, substitute its notebook path in the command or run all cells in Jupyter. The notebooks read `data/` and write recreated results to `build/`. The checked-in assets under `final/` correspond to the presentation and report, including cropped slide panels where applicable. [Team analysis notes](docs/team_analysis.md).

## GitHub migration and submission

Use the [old-to-new file map](docs/file_migration.csv) and the [GitHub migration and release guide](docs/github_migration_zh.md) to apply this layout to the [team repository](https://github.com/Amyzzz17/ZhengWangZhouLi). Create the `v1.0.0` tag or release on the reviewed submission commit.
