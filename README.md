## COVID-19 Global Data Pipeline & Interactive Dashboard
**Personal Project**

Built an end-to-end analytics pipeline to answer a real question: how did COVID-19 case trends diverge across 50+ countries between 2020–2023, and which countries were hit hardest relative to population?

### Data Modeling & Architecture
- Designed a relational schema (`countries` → `weekly_cases`) as the foundation for downstream analysis — structured as a precursor to a proper dimensional model, with `countries` acting as a slowly-changing dimension candidate and `weekly_cases` as the fact table (case counts, deaths, population-normalized metrics)
- Computed population-normalized KPIs (cases/million, deaths/million, case fatality rate) as reusable business metrics rather than one-off calculations, mirroring how a metrics layer would be defined in a semantic/dbt layer
- Built a **data quality and validation framework**: filtered OWID's aggregate rows (`"World"`, `"High income"`, `OWID_*`) from real country data, and handled sparse/missing weekly values with `min_periods=1` rolling logic — the same category of problem dbt tests (`not_null`, `accepted_values`) are designed to catch

### Pipeline
- **Ingestion:** HTTP-based extraction and parsing of the Our World in Data (OWID) COVID-19 dataset, handling inconsistent country-level reporting across 170+ weeks per country
- **Transform:** Cleaned and reshaped data in Pandas — null handling, rolling averages, population normalization
- **Load:** Structured output into a local SQLite warehouse with the schema above
- **Serve:** Interactive Plotly Dash app — choropleth map, time-series with country filters, continent-level breakdowns

### Tech Stack
Python · Pandas · SQLite · Plotly · Dash · NumPy · Requests

### Production Path
At production scale, this would move to **PostgreSQL/Snowflake** as the warehouse, **dbt** for the staging → intermediate → mart transformation layers (replacing the ad hoc Pandas cleaning with tested, version-controlled models), **S3** for raw landing storage, and **Lambda + EventBridge** for scheduled ingestion.


## Author

Shiva Miyyapuram
