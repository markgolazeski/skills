# Alias Generation Algorithm

Canonical aliases for tables, used in every generated SQL query for consistency.

## Rules

1. **Single-word table** → first letter. `document` → `d`, `file` → `f`, `account` → `a`.
2. **Multi-word table** (snake_case) → initials of each word. `document_version` → `dv`, `knowledge_library_file` → `klf`, `document_version_execution_config` → `dvec`.

## Conflict resolution

When two or more tables produce the same abbreviation:

1. The **most frequently referenced** table keeps the short form. Estimate frequency by:
   - FK fan-in (how many other tables reference this one as a foreign key target).
   - Inferred user prominence — "headline" tables (`user`, `account`, `order`, `event`, `execution`, `document`) are usually high-frequency.
2. The losers extend by one of:
   - **Three-letter prefix** of the table name: `artifact → art`, `credential → cred`.
   - **Initials with extension**: `async_task → atsk`, `account_metadata → am` (when the simple initials are already taken by a higher-priority table).
3. **Bare letters that read awkwardly** in a query get expanded even without a conflict:
   - `subscription` → `sub` (not `s`).
   - `schema` → `sch` (not `s`).
   - One-letter aliases like `s`, `t`, `u` are confusing in JOINs and ORDER BYs.
4. **Common-domain expansions** override the algorithm:
   - `organization` → `org` (not `o`).
   - `transaction` → `tx`.
   - `customer` → `cust`.
   - `reference` → `ref`.
   - Use judgment — match what the user would naturally write.

## Surfacing to the user

After computing aliases, surface to the user:
- The full `table → alias` mapping.
- Every conflict and how it was resolved.
- Any expansions made for readability.

Ask the user to ratify or override before generating files. Do not generate without confirmation — alias mistakes are repeated in every query.

## Recording in INDEX.md

INDEX.md gets an `Alias` column. After the table, also include a short notes section explaining how conflicts were resolved, so a future maintainer can understand why `account` won `a` over `artifact`.
