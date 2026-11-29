# Data Utils

**Write-up:** [Claude Code plugins for non-coding work: homelab, data, media and admin](https://blog.danielrosehill.com/posts/claude-code-plugins-non-coding-workflows-xlkdop/)

Data cleaning, enrichment, restructuring, packaging and first-pass analysis skills for tabular and JSON datasets (formerly Data Wrangler plus Data Analyst). Data visualisation is **out of scope** (handled by a separate plugin).

## Skills

### Cleaning & cleanliness

| Skill | Purpose |
|---|---|
| `data-cleanliness-scan` | Scan flat files (CSV/Parquet/JSON/Excel) and flag columns likely to fail SQL ingestion or analysis |
| `standardise-country-names` | Normalise inconsistent country names ("USA" vs "United States of America") |
| `text-to-numeric` | Parse formatted strings like `$4.27`, `1,234.56`, `€1.2M`, `(500)` into numeric columns |
| `unicode-consistency` | Detect and fix mixed Unicode normalisation, mojibake, invisible chars, confusables |
| `date-wrangling` | Convert dates/times between ISO 8601, epoch (s/ms/µs/ns), with/without timezone, fiscal, week-date |
| `iso-review` | Audit the dataset for fields that could be standardised to an ISO standard (3166, 4217, 639, 8601, LEI, ISIN, …) and optionally refactor |

### Enrichment

| Skill | Purpose |
|---|---|
| `add-iso3166` | Add ISO 3166 country codes (alpha-2/3, numeric) to datasets referencing countries |
| `enrich-with-currency` | Map ISO 3166 codes to ISO 4217 currency codes (plus name / symbol) |
| `data-enrichment` | Brainstorm and rank enrichment opportunities (temporal, geo, entity, FX, embeddings, holidays …) |

### Documentation & provenance

| Skill | Purpose |
|---|---|
| `add-data-dictionary` | Generate a data dictionary (Markdown / YAML / JSON / CSV) for a dataset |
| `update-data-dictionary` | Keep an existing data dictionary in sync after schema changes |
| `data-dictionary-export` | Export a data dictionary to a polished PDF via Typst |
| `data-to-document` | Render a dataset (or a filtered slice) to PDF via Typst, with layout auto-chosen from data shape, selectable fields, and custom column labels |
| `add-changelog` | Maintain a dataset-focused `CHANGELOG.md` (Keep-a-Changelog, SemVer-adapted) |

### Reshape & format

| Skill | Purpose |
|---|---|
| `csv-to-json` | Bidirectional CSV ↔ JSON / JSONL conversion |
| `json-restructure` | Reshape JSON — flatten, nest, group-by, explode arrays, promote/demote fields |
| `data-shape` | Propose a normalised SQL schema (tables, keys, relationships) from a flat source |
| `data-comparability` | Align multiple datasets — reconcile headers, types, vocabularies, units — for merge/union |

### Privacy

| Skill | Purpose |
|---|---|
| `pii-flag` | Detect PII (names, emails, IDs, cards, coords, …) at cell-level with confidence scores |
| `synthetic-data-overlay` | Replace PII with realistic synthetic substitutes preserving shape and referential integrity |

### Packaging & targets

| Skill | Purpose |
|---|---|
| `database-guide` | Recommend a database backend (relational / analytical / document / graph / vector / time-series) |
| `parquet-jsonl-package` | Package a dataset as Parquet and/or JSONL with compression and partitioning |
| `sql-load` | Load a flat dataset into SQL (Postgres / MySQL / SQLite / MSSQL / DuckDB) with schema validation |
| `graph-database` | Reshape tabular/JSON data into nodes + edges, emit Cypher / GraphML / CSV bulk loads |
| `vector-upsert` | Embed text fields and upsert into a vector DB (Pinecone / Qdrant / Weaviate / pgvector / Chroma / Milvus) |
| `hf-dataset-push` | Publish a packaged dataset to Hugging Face Hub with dataset card |
| `api-loader` | Prepare and push data into a REST API or MCP server, from an OpenAPI spec or well-known SDK |
| `geodata-formatter` | Convert CSV / tabular geodata into GeoJSON (or NDGeoJSON) with CRS reprojection and geometry inference |
| `divergent-data-pipe` | Build an incremental sync from a canonical upstream into a downstream project that has diverged (renames / enrichments), preserving the divergence |

### Analysis (absorbed from data-analyst)

First-pass analysis on a CSV, Parquet or Excel file; assumes `duckdb`, `csvkit`, `miller` and `uv` on PATH.

| Skill | Purpose |
|---|---|
| `setup-data-workspace` | Discover data files in the repo, load them into DuckDB, update CLAUDE.md with query instructions |
| `correlation-analysis` | Pearson/Spearman/Kendall correlations, strongest pairs ranked |
| `multivariate-analysis` | Partial correlations, VIF, regression with interactions, Lasso, PCA |
| `anomaly-analysis` | Three-layer anomaly sweep: value sanity, distribution outliers, multivariate/temporal |
| `hypothesis-testing` | Formalise a hypothesis, pick the test, return supports/refutes/inconclusive |
| `trend-analysis` | Directional, seasonal, compositional and per-segment trends, narrated |
| `standard-deviation` | SD, variance, IQR, MAD, CV with skew/heavy-tail/small-n flags |
| `sample-size` | Effective sample size per question, underpowered segments, go/no-go |
| `forensic-sweep` | Flag data that looks suspiciously clean, imputed, smoothed or pre-normalised |
| `type-consistency-sweep` | Detect type inconsistencies that block analysis or DB loading; fix or delegate to sibling skills |
| `data-dictionary-creator` | Merge auto-profiled schema with the user's description into a data dictionary |
| `data-reporting` | Parametric PDF report (Typst) describing the dataset |
| `analyst-data-enrichment` | Goal-driven enrichment: diagnose gaps against the analytical question, propose sources, plan and implement (distinct from the brainstorming `data-enrichment`) |

## Conventions

Every skill follows the safety and data-layout rules in [`CONVENTIONS.md`](CONVENTIONS.md). Highlights:

- **Backup-before-destruction** — any destructive edit (overwrite, mutate-in-place, remote load) must confirm an existing backup or create one first (file copy, Parquet/JSONL snapshot, or git commit).
- **New-file-by-default** — outputs get a suffix (`_iso3166`, `_numeric`, `_synthetic`); overwrite only on explicit user request.
- **Data dictionary is the provenance log** — every schema-changing operation writes a dated entry.
- **No plaintext secrets** — connection passwords and API keys are referenced via env vars, 1Password, or prompt-at-runtime.

## Typical pipeline

```
raw CSV
  → data-cleanliness-scan        (audit)
  → iso-review                   (flag standards opportunities)
  → unicode-consistency          (clean text)
  → standardise-country-names
  → add-iso3166
  → enrich-with-currency
  → text-to-numeric              ($4.27 → 4.27)
  → date-wrangling               (normalise to ISO 8601 / epoch)
  → pii-flag                     (before any external publication)
  → synthetic-data-overlay       (if needed)
  → add-data-dictionary          (or update)
  → add-changelog
  → data-shape                   (plan SQL schema)
  → parquet-jsonl-package
  → sql-load / hf-dataset-push / vector-upsert / graph-database / api-loader
  → data-dictionary-export       (share the PDF)
```

Each skill updates the data dictionary so provenance is preserved end-to-end.

## Installation

### Plugin

```bash
claude plugins install data-utils@danielrosehill
```

### Python dependencies (via uv)

The plugin's skills rely on a broad but optional dependency set. A [`uv`](https://docs.astral.sh/uv/)-backed installer is provided:

```bash
# install uv once
curl -LsSf https://astral.sh/uv/install.sh | sh

# install all dependencies into a local .venv
./scripts/install-deps.sh

# or just the core tabular stack
./scripts/install-deps.sh --minimal

# or a specific group (core, iso, dates, text, pii, enrichment, sql, vector, graph, api, hf)
./scripts/install-deps.sh --group vector

# activate the venv for subsequent skill runs
source .venv/bin/activate
```

Aggregated requirements live in [`requirements.txt`](requirements.txt). Each `SKILL.md` lists its own minimum dependencies so you can install per-skill if preferred.

## Complementary plugins

- [`data-visualisation-and-publishing`](https://github.com/danielrosehill/Claude-Data-Visualisation-And-Publishing-Plugin): Create static and interactive data visualisations for reports, repos, and data storytelling
- [`document-to-markdown`](https://github.com/danielrosehill/document-to-markdown-plugin): Convert PDFs to clean Markdown, chunk into logical sections (chapters, indexes, appendices), and extract embedded…
- [`hf-publisher-tools`](https://github.com/danielrosehill/HF-Publisher-Tools-Plugin): Unofficial Hugging Face publisher skills for AI agents: create datasets, models and Spaces (static, Gradio, Docker),…
- [`hf3d`](https://github.com/danielrosehill/HF3D-Plugin): Publish 3D assets (GLB/glTF/OBJ/STL) to Hugging Face as a browsable dataset, build a 3D viewer Space, optional…

## License

MIT — see [`LICENSE`](LICENSE).

## Folded in

- `data-analyst` (Claude-Data-Analyst-plugin), absorbed 2026-11-29: the analysis skills above; its `pii-flag` was merged into this plugin's `pii-flag` and its `data-enrichment` kept as `analyst-data-enrichment`. Original README and the superseded skill copies are in `earlier/Claude-Data-Analyst-plugin/`.

- `loose-tasks`, retired 2026-11-05: skill publish-to-kaggle.
