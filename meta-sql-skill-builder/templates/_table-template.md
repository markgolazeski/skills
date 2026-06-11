# <table_name>

<One paragraph: what each row represents, rough row count, partitioning/sharding notes, soft-delete behavior, multi-tenancy.>

## Columns

| column | type | notes |
| --- | --- | --- |
| id | uuid | PK |
| created_at | timestamptz | indexed |

Notes column should flag: PK, FKs, indexes (including partial/expression indexes), unique constraints, enum values, and any column the user calls by a different name.

## Joins

- `<this>.id = other_table.<this>_id` — one-to-many
- `<this>.<tenant_col> = <tenant_table>.id` — many-to-one (tenant scope)

List joins in both directions when both are common.

## Common patterns

- `@active`: `<filter expression>` (override the default if this table needs something different)
- Soft-delete filter: `deleted_at is null` (omit this section if the table is hard-deleted)
- Tenancy: <admin / RLS / scoped wording>
- Synonyms / aliases for this table or its columns: ...
- Anything non-obvious: partition pruning hints, columns that look numeric but are actually IDs, deprecated columns to avoid, etc.
