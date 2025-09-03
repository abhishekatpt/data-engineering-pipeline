# Data Engineering Practice

This is a tutorial practice repo for data engineering.

Tutorial blog: [https://blog.sidetrek.com/](https://blog.sidetrek.com/)



> Goal: understand the tools (what they do) **and** how to run each part step-by-step.

---

## Tools at a Glance

* **Meltano (EL/ELT runner)**
  *What it does:* pulls data from sources (e.g., CSV) and **loads** it into destination tables.
  *Why it’s here:* to ingest raw CSVs into **Apache Iceberg** tables (stored in MinIO).

* **Apache Iceberg (table format on object storage)**
  *What it does:* turns files in object storage into **ACID tables** with schema evolution & time-travel.
  *Why it’s here:* to store data reliably in MinIO and make it queryable as SQL tables.

* **Trino (SQL query engine)**
  *What it does:* runs fast, distributed **SQL** over Iceberg (and many other sources).
  *Why it’s here:* to query both raw and transformed tables.

* **dbt (Data Build Tool, transformations-as-code)**
  *What it does:* compiles & runs SQL models, tracks **dependencies/lineage**, and supports tests/docs.
  *Why it’s here:* to build **marts** (clean, analysis-ready tables) on top of the raw data.

* **MinIO (S3-compatible object storage)**
  *What it does:* stores the files that make up Iceberg tables.
  *Why it’s here:* local S3-like storage layer for the pipeline.

* **(Optional) Apache Superset (BI & dashboards)**
  *What it does:* visualizes your data via charts & dashboards.
  *Why it’s here:* to share insights with non-technical users.

---

## What is **Poetry** in Python?

**Poetry** is a Python **dependency and packaging manager** that also handles **virtual environments**.

* Keeps all project dependencies in `pyproject.toml` and locks exact versions in `poetry.lock`.
* Creates/uses an isolated **virtualenv** so your project’s packages don’t collide with system Python.
* Common commands:

  * `poetry install` — install dependencies from `pyproject.toml`/`poetry.lock`
  * `poetry shell` — activate the project’s virtual environment
  * `poetry run <cmd>` — run a command inside the project’s virtualenv
    *(e.g., `poetry run dbt build`, `poetry run meltano run ...`)*

**Why it matters here:** All your pipeline CLIs (meltano, dbt, etc.) can be run inside the same isolated env for consistency.

---

## How the Pieces Fit

1. **Meltano** ingests CSV → writes to **Iceberg** tables → files live in **MinIO**.
2. **Trino** queries those Iceberg tables with SQL.
3. **dbt** transforms raw → **marts** (clean, reusable tables).
4. *(Optional)* **Superset** builds dashboards on top of Trino.

---

## Step-by-Step Guide (from `./`)

> Tip: If your tools are installed via Poetry, prefer `poetry run …` so everything uses the project’s virtualenv.

### 0) (One-time) Ensure prerequisites

* Docker running (for Trino/MinIO/etc., if containerized)
* Python & Poetry installed
* Project dependencies installed:

  ```bash
  poetry install
  ```

---

### 1) **Meltano — Ingest CSV → Iceberg**

From your project directory (replace with your actual subpath if needed):

```bash
cd ./pipeline/dbt/pipeline
poetry run meltano run tap-csv target-iceberg
```

**What this does:**

* `tap-csv` extracts rows from your CSV(s).
* `target-iceberg` loads them as **Iceberg** tables (files stored in **MinIO**).
* Typical raw tables: `orders`, `customers`, `products`, `stores` (your project may vary).

---

### 2) **Trino — Query the tables**

Make sure the Trino container/service is up, then open Trino’s CLI:

```bash
cd ./pipeline/dbt/pipeline
docker exec -it trino trino
```

Example SQL inside Trino:

```sql
SHOW SCHEMAS IN iceberg;
SHOW TABLES IN iceberg.raw;

SELECT COUNT(*) FROM iceberg.raw.orders;
SELECT * FROM iceberg.raw.orders LIMIT 10;
```

---

### 3) **dbt — Build Transformations (Marts)**

Move to the dbt project directory (same as above in your setup):

```bash
cd ./pipeline/dbt/pipeline
```

* **Parse** (validate project & dependencies):

  ```bash
  poetry run dbt parse
  ```
* **Clean** (remove previous artifacts):

  ```bash
  dbt clean
  ```

  > *Note:* You can also do `poetry run dbt clean` for consistency inside the Poetry env.
* **Build** (run models, tests, and create marts):

  ```bash
  poetry run dbt build
  ```

**What this does:**

* Compiles your SQL models in dependency order.
* Materializes transformed tables (e.g., `project_marts.*`) ready for analysis.
* Runs tests you’ve defined (e.g., “no nulls in primary key”).

---

## Quick Mental Model

* **Meltano** = *Bring the groceries in (raw data ingestion)*
* **Iceberg + MinIO** = *Organized pantry (table format over object storage)*
* **Trino** = *Powerful stove (executes SQL over your pantry)*
* **dbt** = *Recipe book + head chef (transforms raw into curated dishes)*
* **Superset** = *Serving plates (dashboards)*

