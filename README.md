# Football Predictions — Season 2026/27

Predictions for the top five European football leagues using a Medallion data architecture.

## Project structure

```text
.
|-- data/
|   |-- bronze/   # Raw data, preserved as received from the source
|   |-- silver/   # Cleaned, typed, and standardized data
|   `-- gold/     # Curated datasets and model-ready features
|-- notebooks/    # Exploration, transformation, and modeling notebooks
|-- .env.example
`-- README.md
```

Data must move forward through the layers (`bronze -> silver -> gold`) without overwriting the source files. The current Premier League CSV (`premier_league_bronze.csv`) is raw source data and therefore belongs to `data/bronze`.

Run notebooks with `notebooks/` as their working directory so their relative paths resolve correctly.
