# Per-Table File Format

Format spec for `schema/<table>.md`. Each file is loaded on demand by the generated skill, so terseness matters.

## Structure

````
# <table_name> (alias: <abbrev>)

<one-paragraph purpose: what each row represents, rough size if known, partition/sharding notes, soft-delete behavior, multi-tenancy>

Inherits from `<base>`. <Optional one-line note on what columns inheritance provides if non-obvious.>

## Columns

| column | type | notes |
| --- | --- | --- |
| <col> | <type> | <PK / FK target / index / unique / enum values / surprising NOT NULL / non-obvious default> |
| ... |

Indexes: <list any single-column indexes inline; partial / expression indexes on their own line below the table>.

## Joins

- `<this>.<col> = <other>.<col>` — <cardinality, optional one-line note>
- ...

## Heavy columns

Excluded from default `select`. Include explicitly only when the request asks for contents, or use `@preview(col)` / `@size(col)` / `@pretty(col)` for inspection.

- `<col>` (`<type>`) — <one-line: what's in there + why it's heavy. Include the type (`json` vs `jsonb`) so the skill knows whether to auto-cast for `jsonb`-only operators.>
- ...

## JSON shape: <col>         ← only present when sampled in Phase 3.5

Format: see `reference/json-shape-discovery.md`. A path inventory with types, coverage, and one example per path. Lets the generated skill write extraction queries without guessing the payload structure.

| path | type | coverage | example |
| --- | --- | --- | --- |
| `<path>` | <type> | <N%> | <example> |

Extraction examples:
- <high-value path>: `<col>-><...>`

Rare paths (<5% coverage):
- ...

(One `## JSON shape:` section per heavy JSON column that was sampled. Omit the section entirely for columns that weren't sampled.)

## Common patterns

- Tenancy: <wording from the auth-context choice — see below>
- Soft-delete: `<col> is null` (auto-applied unless request mentions deleted rows) — OR — Hard-deleted (cascades from <parent>).
- `@active`: `<filter>` (only if non-default; otherwise omit)
- Synonyms / column aliases the user might say: ...
- Anything non-obvious: partition pruning hints, deprecated columns, polymorphic FK rules, sentinel-trigger columns, etc.
````

## Section rules

- **Inheritance line**: present once after the purpose paragraph. Do NOT redocument inherited columns in the columns table.
- **Columns table**: only columns *declared on this table*. Use the schema's actual type names (don't normalize `text` → `varchar`).
- **Joins**: list both directions when both are common. Polymorphic FKs (no enforced constraint) get listed here too with the discriminator column noted.
- **Heavy columns section**: omit the section entirely if the table has no heavy columns. Don't write an empty section.
- **Common patterns**: always present. Even if there's only one bullet (tenancy), keep the section header for consistency.

## Tenancy wording (depends on auth context)

### admin / RLS-bypass

```
- Tenancy: queries run as admin (RLS bypassed). Do NOT auto-add an `<tenant_col> = ...` filter — cross-tenant is the typical case. Add an explicit `<tenant_col> = :<tenant_col>` only when the request scopes to a specific tenant.
```

### RLS-enforced

```
- Tenancy: enforced by RLS on `<tenant_col>` — do NOT add `<tenant_col> = ...` filter to generated queries.
```

### scoped per-user

```
- Tenancy: every query against this table must include `<tenant_col> = :<tenant_col>`.
```

## Constraints

- **Do not invent.** If a purpose is unclear from schema + column names, write `<!-- TODO: confirm purpose -->` rather than guessing.
- **Length target**: 40–80 lines per file. Tables with many columns or polymorphic relationships may exceed; tables with few may be shorter.

## Base tables (inheritance roots)

For tables that other tables inherit from (e.g., Postgres `node`, `tenant_scoped`):

````
# <base_name> (alias: <abbrev>)

Abstract base. Provides <columns> to descendants. Don't query directly.

Inherits from `<parent_base>` (or "(root)" if there is no parent).
````

Skip Joins, Heavy columns, Common patterns. The INDEX.md row should mark these as bases in the Inherits column.
