# Canonical Macros

Macros use the `@` sigil — chosen because it can't appear in a SQL identifier, so expansion is unambiguous. The set below is the standard library; every generated skill includes all of these. Add domain-specific macros only if the user's interview reveals a high-frequency pattern that none of these cover.

## Static (always include)

| Macro | Postgres expansion |
| --- | --- |
| `@recent` | `created_at >= now() - interval '1 hour'` |
| `@today` | `created_at >= date_trunc('day', now())` |
| `@yesterday` | `created_at >= date_trunc('day', now()) - interval '1 day' and created_at < date_trunc('day', now())` |
| `@this_week` | `created_at >= date_trunc('week', now())` |
| `@this_month` | `created_at >= date_trunc('month', now())` |

## Parameterized (always include)

| Macro | Postgres expansion |
| --- | --- |
| `@recent(N<unit>)` | `created_at >= now() - interval 'N <unit>'`. Units: `s`, `m`, `h`, `d`, `w`. Example: `@recent(7d)` → `interval '7 days'`. |
| `@recent(N<unit> on <col>)` | Same but anchored on `<col>` instead of `created_at`. |
| `@top(N)` | `order by <metric> desc limit N`. Metric is the count/aggregate the surrounding query computes (or `created_at` if there isn't one). |
| `@preview(col)` | `left(col::text, 200) as col_preview` — first 200 chars. |
| `@size(col)` | `octet_length(col::text) as col_bytes` — size in bytes only. |
| `@pretty(col)` | `jsonb_pretty(col) as col` — JSONB inspection (Postgres-only). |

## Table-specific

| Macro | Resolution |
| --- | --- |
| `@active` | Strictly per-table — see each table's "Common patterns". Common forms: `deleted_at is null`, `disabled_at is null`, `revoked_at is null`. If a table has no defined `@active` pattern, omit the filter rather than guessing. Do NOT fall back to `status = 'active'`. |

## Anchoring rule

`@recent(...)` defaults to the **leftmost FROM table**'s `created_at` in joined queries. Override with `@recent(7d on <col>)` for explicit anchoring. The generated SKILL.md must state this rule so users aren't surprised.

## Conflict resolution

When a macro and an explicit filter on the same column conflict, the explicit filter wins and the macro is skipped — flag this in a one-line comment above the generated query.

## `json` vs `jsonb` (PostgreSQL)

Several macros and operators are `jsonb`-only and must auto-cast when applied to a `json` column:

| Macro / operator | On `jsonb` | On `json` (auto-cast) |
| --- | --- | --- |
| `@pretty(col)` | `jsonb_pretty(col) as col` | `jsonb_pretty(col::jsonb) as col` |
| `@>` (containment) | `col @> '...'::jsonb` | `col::jsonb @> '...'::jsonb` |
| `?`, `?|`, `?&` (key existence) | `col ? 'key'` | `col::jsonb ? 'key'` |
| `jsonb_object_keys(col)` | direct | `jsonb_object_keys(col::jsonb)` |
| `@preview(col)` / `@size(col)` | works on both via `col::text` | works on both via `col::text` |
| `->`, `->>`, `#>`, `#>>` (path access) | works on both | works on both |

Path-access operators (`->`, `->>`) work on both types, so most extraction queries don't need casting. The cast is only needed for the operators in the table above.

The column's declared type is in the per-table file's Columns section — check there before emitting an operator that's `jsonb`-only. The generated SKILL.md should call out this auto-cast rule in its `## Conventions` section so users know to expect `::jsonb` casts on `json` columns.

Other dialects don't have this distinction (MySQL has only `JSON`; BigQuery has `JSON` and `STRING`; Snowflake has `VARIANT`/`OBJECT`/`ARRAY`).

## Dialect variants

The macro names stay the same; their expansions change. Substitute the dialect-correct expansions when generating SKILL.md.

### MySQL

- `created_at >= now() - interval N <unit>` (no quotes around `N <unit>`).
- Day truncation: `date(now())` or `date_format(now(), '%Y-%m-%d')`.
- Week truncation: `date_sub(curdate(), interval weekday(curdate()) day)`.
- `octet_length` → `length(...)` (note: also character length on some setups; test).
- No `jsonb_pretty` — drop `@pretty` or substitute `json_unquote(...)` / `format_json(...)` as available.

### BigQuery

- `created_at >= timestamp_sub(current_timestamp(), interval N <unit>)`.
- Truncation: `timestamp_trunc(current_timestamp(), DAY)`, `timestamp_trunc(current_timestamp(), WEEK)`.
- `octet_length` → `byte_length(cast(col as string))`.
- `@pretty` → `to_json_string(col, true)` (pretty-print).

### Snowflake

- `created_at >= dateadd(<unit>, -N, current_timestamp())`.
- Truncation: `date_trunc('DAY', current_timestamp())` (uppercase unit).
- `@pretty` → no built-in pretty-printer; consider dropping or substituting.

When the dialect lacks a macro's primitive, drop that macro from the generated SKILL.md rather than offering a degraded version.
