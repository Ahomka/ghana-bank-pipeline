# Ghana Bank Performance Pipeline

An end-to-end data pipeline that turns Ghanaian universal banks' financial statements into a clean, tested data warehouse and an interactive dashboard.

> **Status:** In progress. Phase 0 (setup) complete. Next: collecting bank reports.

## Why I built this

This project combines my Stanbic Data & Analytics experience with data collected for my undergraduate thesis on mobile money interoperability. It also brings together my general interest in fintech and a practical data engineering project. This project posed a unique problem, as the data was locked in PDFs.

**Questions this project answers:**

- How have deposits, fee and commission income, and profit changed for each bank, year by year?
- Which banks lead on return on equity, cost-to-income, net interest margin and non-performing loans?
- Did larger banks pull further ahead after mobile money interoperability launched in 2018?

## Architecture

```text
Bank PDFs --> Python extraction --> DuckDB warehouse --> dbt models + tests --> Evidence dashboard
                        (GitHub Actions + Docker run every step)
```

## Tech stack

| Layer | Tool |
| --- | --- |
| Environment | Python 3.12, uv |
| Extraction | pdfplumber |
| Warehouse | DuckDB |
| Transformation and testing | dbt Core + dbt-duckdb |
| Dashboard | Evidence (planned) |
| Automation | GitHub Actions, Docker (planned) |

## Project structure

```text
ghana-bank-pipeline/
├── src/ghana_bank_pipeline/   Python code (download + extraction)
├── transform/                 dbt project (models, tests, profiles.yml)
├── pyproject.toml             Python dependencies
├── uv.lock                    Exact dependency versions
└── README.md
```

## Quick start

Requirements: [Git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Ahomka/ghana-bank-pipeline.git
cd ghana-bank-pipeline
uv sync
cd transform
uv run dbt debug
```

`uv sync` installs the exact package versions from `uv.lock`. `dbt debug` checks that dbt can connect to the local DuckDB warehouse.

## Data

- **Scope (version 1):** about 10 universal banks, financial years 2017–2025
- **Sources:** published summary financial statements and annual reports (Ghana Stock Exchange and bank websites)
- **Rules:** Bank (not Group) figures, amounts recorded in GH¢'000, with the source URL and page number for every figure

## Roadmap

- [x] Phase 0: Project setup (repo, uv, dbt + DuckDB)
- [ ] Phase 1: Bank list, report manifest and downloader
- [ ] Phase 2: PDF extraction
- [ ] Phase 3: Load into DuckDB
- [ ] Phase 4: dbt models and data tests
- [ ] Phase 5: Evidence dashboard
- [ ] Phase 6: Automation (GitHub Actions, Docker)
- [ ] Phase 7: Documentation and launch

## Limitations

- Figures are taken from published statements and may be restated in later years
- The dashboard describes trends; it does not claim cause and effect

## About me

Built by **Ahomka Mills-Robertson**, a data analyst in Accra moving into data engineering, with a background in commmercial analytics and fintech.
[LinkedIn](https://www.linkedin.com/in/ahomkamills/)

## License

MIT. See [LICENSE](LICENSE).