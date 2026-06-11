# Dialect Notes

Quirks to substitute into the generated SKILL.md and per-table files. Postgres is the reference dialect (complete); others are stubs that need validation before shipping.

## PostgreSQL (reference, complete)

- Interval syntax: `interval '1 hour'`, `interval '7 days'`.
- Date truncation: `date_trunc('day', now())`.
- Identifier quoting: double quotes only when needed (reserved words, mixed case).
- `RETURNING`, `ON CONFLICT`, `generate_series`, `jsonb_pretty`, `->`, `->>`, `@>`, `?` available.
- Inheritance (`INHERITS (...)`) — relevant for tenant-scoped base tables; surface in INDEX preamble.
- Row-level security (RLS) via `current_setting(...)` and policies — common for multi-tenant apps.

Generated SKILL.md `## Dialect` paragraph:

> PostgreSQL. Use `interval '...'`, `now()`, `date_trunc`, `RETURNING`, `ON CONFLICT`, and `generate_series` where appropriate. Quote identifiers with double quotes only when needed (reserved words or mixed case).

## MySQL / MariaDB (stub — validate before shipping)

- Backticks around identifiers when needed (reserved words, hyphens).
- `interval` syntax: `interval 1 hour` (no quotes around the unit).
- `RETURNING`: not in MySQL until 8.0+ (limited); MariaDB has it from 10.5.
- JSON via `JSON_EXTRACT(...)`, `->`, `->>`. No JSONB.
- No table inheritance.
- No native RLS — typically app-enforced.
- Day truncation: `date(now())`. Week truncation is awkward (`date_sub(curdate(), interval weekday(curdate()) day)`).

TODO: complete and validate against MySQL 8.0 / MariaDB 10.5+ documentation.

## BigQuery (stub — validate before shipping)

- Backticks for `project.dataset.table` references.
- Standard SQL only; legacy SQL is deprecated.
- `timestamp_sub`, `timestamp_trunc`, `date_sub`, `date_trunc`.
- No indexes — rely on partitioning and clustering instead. Mention partitioning in per-table notes when relevant.
- No FK enforcement; FKs may be declared but aren't enforced.
- `STRUCT` and `ARRAY` types are first-class — `UNNEST` and dot-access are common. Per-table files for nested-heavy tables should call this out.
- Access via authorized views and row-level access policies (no traditional RLS).

TODO: complete and validate.

## Snowflake (stub — validate before shipping)

- ANSI-ish syntax; double-quoted identifiers are case-sensitive (gotcha — easy to mismatch case).
- `dateadd(<unit>, N, current_timestamp())`.
- `date_trunc('DAY', current_timestamp())` (uppercase unit).
- `VARIANT` type for semi-structured data.
- Time travel via `AT (TIMESTAMP => ...)` and zero-copy clones.
- Row Access Policies for RLS-equivalent.

TODO: complete and validate.

## What to do for an unsupported dialect

If the user picks a dialect not covered here:

1. Ask the user for the dialect's quirks: interval syntax, truncation, JSON access, identifier quoting, indexes vs partitioning.
2. Generate the skill with PostgreSQL syntax and a prominent TODO at the top of SKILL.md saying "DIALECT NOT VALIDATED — review macro expansions and dialect paragraph."
3. Do not silently ship a partially-correct dialect; the cost of wrong syntax is high.
