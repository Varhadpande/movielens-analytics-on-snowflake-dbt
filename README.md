# MovieLens Analytics: Azure + Snowflake + dbt

An end-to-end ELT pipeline for the **MovieLens** dataset. CSV files in **Azure Blob Storage** are loaded into **Snowflake** and transformed with **dbt** into staging models, dimensions, facts and a mart. The project also includes an incremental ratings fact, a Type 2 tag snapshot, data tests, a custom macro and dbt Docs.

> Some object names use "netflix" (for example `netflixstage` and the dbt project name). The data is MovieLens, and the Snowflake database is `MOVIELENS`.

---

## Table of Contents
1. [Business Questions](#business-questions)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Repository Structure](#repository-structure)
5. [Snowflake Setup](#snowflake-setup)
6. [dbt Layers](#dbt-layers)
7. [Snapshot: Tag History](#snapshot-tag-history)
8. [Testing](#testing)
9. [How to Run](#how-to-run)
10. [Known Issues and Improvements](#known-issues-and-improvements)

---

## Business Questions
- Which movies have the highest average rating, with a minimum number of ratings?
- Which users appear across rating and tagging activity?
- Which genome tags are most relevant to each movie?
- Does a movie have release-date reference data?
- How have user-applied tags changed over time?
- Are fact foreign keys valid and required fields populated?

## Architecture
MovieLens CSVs (Azure Blob container)
│ Storage integration + external stage
▼
MOVIELENS.RAW (6 raw tables, COPY INTO)
│ dbt
▼
Staging (SRC_*) → Dimensions (DIM_*) + Facts (FCT_*) → Mart
│
Seed + Snapshot + Tests + dbt Docs


**Grains:** the main fact grain is one user rating of one movie at a timestamp. A secondary grain is one relevance score per movie and genome tag.

## Tech Stack
- Azure Blob Storage
- Snowflake (storage integration, external stage, RBAC)
- dbt Core with `dbt-snowflake` 1.9.0
- `dbt_utils` 1.3.1
- SQLFluff (with the dbt templater) and pytest

## Repository Structure
.
├── models/
│ ├── staging/ # src_movies, src_ratings, src_tags, src_genome_scores, src_genome_tags, src_links
│ ├── dim/ # dim_movies, dim_users, dim_genome_tags, dim_movies_with_tags (ephemeral)
│ ├── fct/ # fct_ratings (incremental), fct_genome_scores
│ ├── mart/ # mart_movie_release_info
│ └── sources.yml, schema.yml
├── seeds/ # seed_movie_release_date.csv
├── snapshots/ # snap_tags.sql
├── macros/ # no_nulls_in_columns
├── tests/ # relevance_score_test.sql
├── analyses/ # movie_analyses.sql
├── packages.yml
├── dbt_project.yml
└── requirements-dev.txt


## Snowflake Setup
- **Role and compute:** a `TRANSFORM` role for dbt, and the `COMPUTE_WH` warehouse.
- **Service user:** a non-human user with `TRANSFORM` as its default role.
- **Database:** `MOVIELENS`, with a `RAW` schema.
- **Azure access:** a storage integration (`TYPE = EXTERNAL_STAGE`, Azure provider, restricted allowed locations) and a named stage `NETFLIXSTAGE` with CSV format and `SKIP_HEADER = 1`.

### Raw tables

| Table | Source file | Grain |
|---|---|---|
| `RAW_MOVIES` | movies.csv | One row per movie |
| `RAW_RATINGS` | ratings.csv | One row per rating event (Unix epoch timestamp) |
| `RAW_TAGS` | tags.csv | One row per user tag event |
| `RAW_GENOME_SCORES` | genome-scores.csv | One row per movie and genome tag |
| `RAW_GENOME_TAGS` | genome-tags.csv | One row per tag label |
| `RAW_LINKS` | links.csv | MovieLens to IMDb/TMDb IDs |

## dbt Layers

### Materializations

| Folder | Default |
|---|---|
| staging | view (`src_ratings` and `src_tags` are overridden to tables) |
| dim | table |
| fct | table (`fct_ratings` is incremental) |

### Staging
Renames columns to snake_case. Epoch timestamps are converted with `TO_TIMESTAMP_LTZ`. `src_movies` reads from `source('netflix', 'r_movies')`.

### Dimensions
- **dim_movies:** trims titles, applies `INITCAP`, and splits `genres` into a `genre_array` with `SPLIT(genres, '|')`.
- **dim_users:** the union of user IDs from ratings and tags, so tag-only and rating-only users are included.
- **dim_genome_tags:** a lookup with trimmed, title-cased tag names.
- **dim_movies_with_tags:** ephemeral. It joins movies, genome tags and scores to give movie-tag relevance rows.

### Facts
- **fct_ratings:** incremental, with `on_schema_change='fail'`. It excludes null ratings and loads rows newer than the current max timestamp.
- **fct_genome_scores:** `movie_id`, `tag_id` and `relevance_score` (relevance rounded to 4 decimals, filtered to `relevance > 0`).

### Seed and mart
- A seed maps movie IDs 1-10 to release dates.
- The mart left-joins `fct_ratings` to the seed and sets `release_info_available` to `known` or `unknown`. All ratings are kept.

### Analysis
`analyses/movie_analyses.sql` returns the top 20 movies by average rating, among movies with more than 100 ratings.

## Snapshot: Tag History
- `snap_tags` uses the **timestamp** strategy (`tag_timestamp` as `updated_at`) and writes to a `SNAPSHOTS` schema.
- Its unique key is `user_id` + `movie_id` + `tag`. A surrogate `row_key` is built with `dbt_utils.generate_surrogate_key`.
- dbt adds the Type 2 columns `DBT_VALID_FROM`, `DBT_VALID_TO` and `DBT_SCD_ID`. A current record has a null `DBT_VALID_TO`.

## Testing
- **Schema tests:** `not_null` checks and a relationship test from `fct_ratings.movie_id` to `dim_movies.movie_id`.
- **Custom macro:** `no_nulls_in_columns` uses `adapter.get_columns_in_relation` to check every column in a model for nulls.
- **Singular test:** `relevance_score_test.sql` validates `fct_genome_scores`.

## How to Run
```bash
# 1. Environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt

# 2. Dependencies and connection
dbt deps
dbt debug

# 3. Seeds, models and tests
dbt seed --full-refresh
dbt build

# 4. History and docs
dbt snapshot --select snap_tags
dbt docs generate && dbt docs serve

# 5. Quality checks
sqlfluff lint models/
pytest
```

**Order of execution:** upload CSVs to Azure → run the Snowflake setup and `COPY INTO` scripts → run the dbt commands above.

Set the Snowflake password with an environment variable (`{{ env_var('SNOWFLAKE_PASSWORD') }}` in `profiles.yml`). Never commit credentials.

## Known Issues and Improvements

| Area | Issue | Fix |
|---|---|---|
| Naming | The `profiles.yml` key is `netflix`, but `dbt_project.yml` expects `netflix_snowflake_dbt` | Make them match exactly |
| Naming | `fct_genome_score.sql` is referenced as `fct_genome_scores` | Rename the file |
| Naming | The seed is `seed_movie_release_date.csv`, but the mart refs `seed_movie_release_dates` | Align the names |
| Naming | `mart_movie_releass.sql` is misspelled, and `ep_movie_with_tags` is a physical table | Rename both to match their purpose |
| Security | Hard-coded password in the setup SQL and `profiles.yml`. `GRANT ALL` is broad | Rotate the password. Use env vars or a secret manager, with key-pair auth for production and least-privilege roles |
| Security | `ALTER USER dbt` targets the wrong user (the created user is `dbt2`) | Use the correct user name |
| Sources | Only `src_movies` uses `source()` | Use `source()` in every staging model |
| Incremental | `fct_ratings` has no `unique_key` and uses a timestamp watermark, so it can miss late or corrected rows | Use `incremental_strategy='merge'`, a composite key and a lookback window |
| Snapshot | `tag` is in the unique key, so an edited tag creates a new record. `LIMIT 100` with no order is nondeterministic | Use a stable event key, and remove the limit |
| Snapshot | `invalidate_hard_deletes=True` is legacy | Use `hard_deletes='invalidate'` |
| Tests | Few tests beyond `not_null` | Add `unique`, user and tag relationships, composite uniqueness and relevance range checks |
| Tests | The `arguments:` syntax under `relationships:` may fail on dbt 1.9 | Use the older syntax or upgrade `dbt-core` and `dbt-snowflake` together |
| Macro | `no_nulls_in_columns` checks all columns | Accept a list of required columns |
| Analysis | The comment says "at least 100" but the code uses `> 100` | Use `>= 100` and add tie-break sorting |
| Mart | `f.*` makes the contract unstable | Select explicit columns and add `release_date` |
| Raw loads | `CREATE OR REPLACE TABLE` and `ON_ERROR='CONTINUE'` can silently lose data | Use controlled loads and review rejected rows |

## Interview Summary
> Built an ELT pipeline that loads MovieLens CSVs from Azure Blob into Snowflake through a storage integration, then models them in dbt with staging, dimensions, an incremental ratings fact, a seed-enriched mart, a Type 2 tag snapshot, custom tests and dbt Docs.
