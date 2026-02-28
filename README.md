## DE Zoom Camp Homework 5

1. `.bruin.yml and pipeline/ with pipeline.yml and assets/`  
Bruin projects use `.bruin.yml` for project config, and each pipeline lives under `pipeline/` with a `pipeline.yml` and `assets/`.

2. `time_interval - incremental based on a time column`  
`time_interval` is designed for month/day windows, where Bruin replaces data for the selected period instead of rebuilding everything.

3. `bruin run --var 'taxi_types=["yellow"]'`  
`taxi_types` is an array variable, so it must be passed as JSON-like array syntax, not a plain string.

4. `bruin run ingestion/trips.py --downstream`  
`--downstream` runs the selected asset and all dependent assets that come after it in the DAG.

5. `name: not_null`  
The `not_null` quality check is the direct rule for preventing NULLs in a required column.

6. `bruin lineage`  
`bruin lineage` is used to visualize pipeline dependencies and upstream/downstream relationships.

7. `--full-refresh`  
On a first run (or when rebuilding), `--full-refresh` recreates materialized tables from scratch.
