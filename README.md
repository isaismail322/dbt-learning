# 🎬 Netflix Data Analytics Engineering with dbt & Snowflake

<p align="center">

<img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white"/>
<img src="https://img.shields.io/badge/Snowflake-56B9EB?style=for-the-badge&logo=snowflake&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Data%20Engineering-0A66C2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Analytics%20Engineering-FF6F00?style=for-the-badge"/>

### End-to-End Analytics Engineering Project using dbt and Snowflake

Transforming raw MovieLens/Netflix datasets into production-ready analytical models using modern ELT practices, incremental processing, snapshots, seeds, and dimensional modeling.

</p>

---

# 📖 Project Overview

This project demonstrates how to build a **modern analytics engineering pipeline** using:

* **dbt Core**
* **Snowflake**
* **SQL**
* **Dimensional Data Modeling**
* **Incremental Processing**
* **Snapshots**
* **Data Lineage**
* **Reusable Transformations**

The project follows the **ELT (Extract → Load → Transform)** paradigm where raw MovieLens data is loaded into Snowflake and transformed into analytics-ready datasets.

---

# 🏗️ Architecture

```text
                   ┌─────────────────────┐
                   │   MovieLens Dataset │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ Snowflake RAW Layer │
                   │ RAW_MOVIES          │
                   │ RAW_RATINGS         │
                   │ RAW_TAGS            │
                   │ RAW_GENOME_SCORES   │
                   │ RAW_GENOME_TAGS     │
                   │ RAW_LINKS           │
                   └──────────┬──────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │     STAGING MODELS      │
                 │ src_movies              │
                 │ src_ratings             │
                 │ src_tags                │
                 │ src_genome_scores       │
                 │ src_genome_tags         │
                 │ src_links               │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │    DIMENSION MODELS     │
                 │ dim_movies              │
                 │ dim_users               │
                 │ dim_genome_tags         │
                 │ dim_movies_with_tags    │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │      FACT MODELS        │
                 │ fct_ratings             │
                 │ fct_genome_scores       │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │        MART LAYER       │
                 │ mart_movie_releases     │
                 └──────────┬──────────────┘
                            │
                            ▼
                 ┌─────────────────────────┐
                 │ Analytics & Reporting   │
                 └─────────────────────────┘
```

---

# 📂 Project Structure

```text
netflix_data_dbt
│
├── analyses/
│
├── macros/
│
├── models/
│   │
│   ├── staging/
│   │   ├── sources.yml
│   │   ├── src_movies.sql
│   │   ├── src_ratings.sql
│   │   ├── src_tags.sql
│   │   ├── src_genome_scores.sql
│   │   ├── src_genome_tags.sql
│   │   └── src_links.sql
│   │
│   ├── dim/
│   │   ├── dim_movies.sql
│   │   ├── dim_users.sql
│   │   ├── dim_genome_tags.sql
│   │   └── dim_movies_with_tags.sql
│   │
│   ├── fct/
│   │   ├── fct_ratings.sql
│   │   └── fct_genome_scores.sql
│   │
│   └── mart/
│       └── mart_movie_releases.sql
│
├── seeds/
│   └── seed_movie_release_dates.csv
│
├── snapshots/
│   └── snap_tags.sql
│
├── tests/
├── packages.yml
├── dbt_project.yml
└── README.md
```

---

# 🚀 Data Pipeline

## Stage 1 — Raw Layer

Raw data is ingested into Snowflake:

```text
RAW_MOVIES
RAW_RATINGS
RAW_TAGS
RAW_GENOME_SCORES
RAW_GENOME_TAGS
RAW_LINKS
```

---

## Stage 2 — Staging Layer

Purpose:

* Standardize naming conventions
* Rename columns
* Apply timestamp conversions
* Create clean source tables

### src_movies

```sql
movieId → movie_id
```

### src_ratings

```sql
userId → user_id
movieId → movie_id
timestamp → rating_timestamp
```

### src_tags

```sql
timestamp → tag_timestamp
```

### src_genome_scores

```sql
relevance scores
```

### src_genome_tags

```sql
tag metadata
```

### src_links

```sql
imdb_id
tmdb_id
```

---

# 🧱 Dimension Layer

## dim_movies

Creates movie dimensions:

* movie_id
* movie_title
* genres
* genre_array

Example:

```sql
SPLIT(genres,'|')
```

Creates an array of genres for analytics.

---

## dim_users

Builds a conformed user dimension by combining users from:

* Ratings
* Tags

Uses:

```sql
UNION
```

to generate unique users.

---

## dim_genome_tags

Creates standardized tags:

```sql
INITCAP(TRIM(tag))
```

Example:

```text
action
ACTION
Action
```

↓

```text
Action
```

---

## dim_movies_with_tags

Materialization:

```yaml
ephemeral
```

Purpose:

Joins:

* Movies
* Tags
* Genome Scores

Produces:

```text
movie
tag
relevance score
```

This model exists only during compilation and does not create a physical table.

---

# 📊 Fact Layer

## fct_genome_scores

Stores:

* movie_id
* tag_id
* relevance_score

Applies:

```sql
ROUND(relevance,4)
```

Filters:

```sql
WHERE relevance > 0
```

---

## fct_ratings

Materialization:

```yaml
incremental
```

Configuration:

```yaml
materialized: incremental
on_schema_change: fail
```

Loads only new records:

```sql
rating_timestamp >
MAX(rating_timestamp)
```

### Why Incremental?

Benefits:

✅ Faster builds

✅ Lower compute cost

✅ Handles large datasets

✅ Production-ready architecture

---

# 🌱 Seed Layer

File:

```text
seed_movie_release_dates.csv
```

Purpose:

Provides static reference data:

```text
movie_id
release_date
```

Loaded using:

```bash
dbt seed
```

---

# 📸 Snapshot Layer

File:

```text
snap_tags.sql
```

Purpose:

Track historical changes in movie tags.

Configuration:

```yaml
strategy: timestamp
unique_key:
  - user_id
  - movie_id
  - tag
```

Uses:

```sql
dbt_utils.generate_surrogate_key()
```

Generates:

```text
row_key
```

Benefits:

✅ Historical tracking

✅ Auditing

✅ SCD Type 2 behavior

✅ Data lineage

---

# 🏪 Mart Layer

## mart_movie_releases

Joins:

```text
fct_ratings
+
seed_movie_release_dates
```

Produces:

```text
release_info_available
```

Values:

```text
known
unknown
```

Purpose:

Enrich movie ratings with release date availability for downstream analytics.

---

# 🔄 Complete Data Flow

```text
MovieLens Files
        │
        ▼
Snowflake RAW Tables
        │
        ▼
Staging Models
(src_*)
        │
        ▼
Dimensions
(dim_*)
        │
        ▼
Facts
(fct_*)
        │
        ▼
Seeds + Snapshots
        │
        ▼
Mart Layer
(mart_*)
        │
        ▼
BI / Dashboards / Analytics
```

---

# ⚙️ dbt Features Demonstrated

| Feature               | Implementation                      |
| --------------------- | ----------------------------------- |
| Source Management     | source()                            |
| Model Dependencies    | ref()                               |
| Incremental Models    | fct_ratings                         |
| Ephemeral Models      | dim_movies_with_tags                |
| Seeds                 | movie release dates                 |
| Snapshots             | tag history                         |
| Surrogate Keys        | dbt_utils                           |
| Data Lineage          | dbt DAG                             |
| Materializations      | view, table, incremental, ephemeral |
| Analytics Engineering | Star-schema modeling                |

---

# ▶️ Running the Project

## Install Dependencies

```bash
dbt deps
```

## Load Seeds

```bash
dbt seed
```

## Run Models

```bash
dbt run
```

## Run Specific Layers

```bash
dbt run --select staging
dbt run --select dim
dbt run --select fct
dbt run --select mart
```

## Run Snapshots

```bash
dbt snapshot
```

## Execute Tests

```bash
dbt test
```

## Generate Documentation

```bash
dbt docs generate
dbt docs serve
```

---

# 📈 Example Business Questions Answered

* Which movies receive the highest ratings?
* Which tags are most relevant for each movie?
* Which genres are most common?
* Which users are most active?
* Which movies have missing release information?
* How do tags evolve over time?
* Which movies have the highest tag relevance scores?

---

# 🛠 Tech Stack

* dbt Core
* Snowflake
* SQL
* dbt-utils
* Jinja
* YAML
* ELT Architecture
* Dimensional Modeling
* Analytics Engineering

---

# 👨‍💻 Author

**Usama Ibraheem**

Data Engineer | Analytics Engineer | AI Engineer

Specializations:

* Python
* SQL
* Snowflake
* Azure
* dbt
* Apache NiFi
* Data Quality Engineering
* AI Automation

---

# ⭐ If you found this project useful

Please consider giving this repository a **Star ⭐** and feel free to fork it and build your own analytics pipelines on top of it.
