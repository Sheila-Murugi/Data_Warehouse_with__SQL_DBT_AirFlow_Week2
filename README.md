# Traffic Data Warehouse: Airflow, dbt and PostgreSQL

A small data warehouse for drone-collected vehicle trajectory data. An Airflow DAG reshapes the raw CSV and loads it into PostgreSQL, and dbt builds summary views on top.

This was a week-2 project from the 10 Academy training programme (May 2024). It works as a learning pipeline, not as production code. The limitations section says plainly what I would change.

## What it does

```
raw CSV  ->  extractor.py (pandas)  ->  Airflow DAG  ->  PostgreSQL  ->  dbt views  ->  dbt tests and docs
(wide)       reshape to 2 tables        extractor_loader_pg   trajectories, vehicles   summaries
```

1. **Extract:** `Scripts/extractor.py` reads one wide CSV file and splits each row into a trajectory record and many timed vehicle records.
2. **Load:** the Airflow DAG `extractor_loader_pg` creates the tables, loads both datasets into PostgreSQL and removes the temporary JSON files.
3. **Transform:** dbt models build summary views, for example vehicle counts and average speed by vehicle type.
4. **Orchestrate dbt:** a second DAG, `Traffic_dbt_dag`, runs `dbt run`, then `dbt test`, then `dbt docs generate`.

## The data

Each CSV row is one vehicle. The first four columns describe the trajectory (`track_id`, `type`, `traveled_d`, `avg_speed`). After that, every six columns repeat for each timestamp: `lat`, `lon`, `speed`, `lon_acc`, `lat_acc`, `time`. The number of repeats differs per vehicle, so the file cannot be read as a normal table. `Notebooks/read_data.ipynb` explores the layout.

The sample file is `Data/20181101_d1_0800_0830.csv`. [Confirm and name the dataset and its source here, for example the pNEUMA drone traffic dataset from Athens, with a link.]

## Data model

| Table | Columns | Notes |
| --- | --- | --- |
| `trajectories` | `track_id` (primary key), `type`, `traveled_d`, `avg_speed` | one row per vehicle |
| `vehicles` | `id`, `track_id` (foreign key), `lat`, `lon`, `speed`, `lon_acc`, `lat_acc`, `time` | one row per vehicle per timestamp |

The schemas are in `PostgreSQL/`.

## dbt models

Models are in `Dbt_workflows/models/example/`:

- `vehicles_summary`: vehicle count, average distance and average speed by vehicle type
- `timely_summary`, `speed_timely_summary`, `lat_timely_summary`, `lon_timely_summary`: average speed and accelerations per timestamp
- `fast_vehicles` and `fast_vehicles_summary`: the 100 fastest vehicles and their counts by type

`ScreenShots/simple linage.jpg` shows the lineage graph from `dbt docs`.

The notebook `Notebooks/Untitled.ipynb` also loads the CSV into two extra tables, `Vehicle_Information` and `Trajectory_Data`, and `fast_vehicles` reads from `Vehicle_Information`.

## Repository layout

| Folder | Contents |
| --- | --- |
| `Scripts/` | `extractor.py` (reshaping) and `logger.py` |
| `PostgreSQL/` | table schemas and `db_util.py` (create tables, insert data) |
| `airflow_project/` | Docker Compose setup and the two DAGs in `dags/` |
| `Dbt_workflows/` | dbt project, models and profile |
| `Notebooks/` | data exploration |
| `Data/` | sample CSV |

## Running it

Prerequisites: Docker with Docker Compose, and PostgreSQL.

1. Copy `.env.example` to `.env` and set your own PostgreSQL settings. `.env` is ignored by git, so it is never committed. The Airflow loader (`PostgreSQL/db_util.py`) reads the `PG_*` variables, and dbt (`Dbt_workflows/profiles.yml`) and the notebooks read the `POSTGRES_*` variables. Export them in your shell before running dbt or the notebooks.
2. From `airflow_project/`, start Airflow: `docker compose up airflow-init`, then `docker compose up -d`.
3. Open the Airflow web page, unpause `extractor_loader_pg` and trigger it.
4. Trigger `Traffic_dbt_dag` to build, test and document the dbt models.

[Run these steps once from a clean copy and correct anything that fails before publishing. Add what you actually see, for example the successful DAG run.]

## Limitations and what I would improve

I wrote this as a learning exercise and I can see these problems in it:

- **Sample only.** The extractor reads only the first 19 rows of the file, and the file name is hard-coded in the DAG (and differs from the CSV in `Data/`). I would process the whole file in chunks and pass the file name as a parameter.
- **Not safe to re-run.** Data is appended on each run, so loading the same file twice should hit the primary key on `track_id` [test this before keeping the sentence]. I would load with upserts so each run is safe to repeat.
- **Everything is stored as text.** Numeric columns are cast inside the dbt queries. I would use proper types in the schema.
- **Errors are hidden.** Several `try/except` blocks log the error and carry on. A pipeline should fail visibly instead.
- **dbt is only lightly tested.** Only the starter models have tests. I would add `not_null`, `unique` and `relationships` tests to the real models.
- **Setup is inconsistent.** Some dbt models read a table called `Vehicle_Information`, but the DAG loads `trajectories` and `vehicles`. The dbt profile name differs from the project name, and the dbt DAG expects a folder that is not in this repository. The Dockerfile pins Airflow 2.2.0 while the Compose file comments refer to 2.4.0, and the Compose volumes point at folders (`../pgsql`, `../dbt`) that do not match this repository's folder names.
- **Credentials.** My first commits contained a local database password. I have since removed it from the code and from the git history, and moved the settings into environment variables (see `.env.example`). I would have done this from the first commit.
- **No automated checks.** I would add a CI workflow that lints the code and runs the dbt tests.

## Credits

[Say who you worked with and what you adapted from the course template. The DAG files name another person, Natnael, as owner, so credit him or the template accurately here.]
