<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Metabase Dashboards, Questions, Lineage and Usage in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-metabase/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-metabase/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-metabase/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-metabase?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/metabase/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-metabase</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Metabase metadata and usage as SQL, read-only, through the
[Metabase REST API](https://www.metabase.com/docs/latest/api). Works with Metabase OSS
(self-hosted), Pro / Enterprise and Metabase Cloud: inventory collections, dashboards and
saved questions / models / metrics; read the SQL or MBQL behind every card; trace MBQL
questions back to warehouse tables; audit databases, users, groups and data permissions;
review subscriptions and alerts; and measure usage — per day from
[Usage Analytics](https://www.metabase.com/docs/latest/usage-and-performance-tools/usage-analytics)
on Pro / Enterprise, from lifetime view counters on OSS.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/metabase/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'metabase' AS metabase (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-metabase'
);

-- The dashboards columns (binds only; create a metabase secret and drop
-- LIMIT 0 for rows)
SELECT tool, id, title, folder_path, owner, view_count, url
FROM metabase.main.dashboards
LIMIT 0;

-- The charts columns (binds only; create a metabase secret and drop LIMIT 0
-- for rows)
SELECT id, title, card_type, query_type, folder_path
FROM metabase.main.charts
LIMIT 0;

-- Profile the columns of card 40
SUMMARIZE SELECT * FROM metabase.main.run_card('40');
```

## Documentation

- **[Orchard: Query Metabase Dashboards, Questions, Lineage and Usage](https://query.farm/products/orchard/connectors/metabase/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/metabase/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (MBQL parsing, masking, typing, parameters, login/retry)
make test-sql                  # test/sql/metabase.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
