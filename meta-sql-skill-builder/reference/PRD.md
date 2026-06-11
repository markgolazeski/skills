# PRD: SQL Writer skill (and meta-skill blueprint)

## 1. Purpose

The `sql-writer` skill turns terse, shorthand prose into well-formed PostgreSQL queries against a known schema. It exists because hand-writing SQL against a 50-table multi-tenant database is slow, error-prone (typos in column names, wrong join keys, missing tenancy filters, accidentally selecting heavy JSON columns), and repetitive (the same date-range / heavy-column / aggregation patterns recur constantly).

This document captures both:

- **The skill's design** — file layout, conventions, decisions, trade-offs.
- **A blueprint for a meta-skill** that auto-generates an equivalent skill for any schema / database — what inputs it needs, what algorithms it runs, where it must defer to the user.

## 2. Goals

- One-shot SQL generation from terse input. Round-trip latency dominated by Claude's reading of schema files, not by user iteration.
- Schema fidelity: never invent columns; always use real join keys.
- Convention awareness: tenancy, soft-delete, heavy columns, status-column quirks, indexes that hint at common filters.
- Lazy schema loading: only the per-table files relevant to the request get read.
- Macro expansion for high-frequency patterns (`@recent`, `@top`, `@preview`, …).
- Deterministic alias usage so generated queries read consistently.

## 3. Non-goals

- Query execution / validation (no DB connection at runtime).
- Multi-dialect support — one skill targets one dialect.
- ORM-style query building.
- Schema mutation (CREATE / ALTER / DROP) — emits DML/SELECT, not migrations.
- Authorization logic — the skill assumes the credentials the query will run under are already known to the user (e.g., admin / RLS-bypass for analytics).

## 4. File layout

```
sql-writer/
├── SKILL.md              # always-in-context: workflow, dialect, conventions, macros
├── examples.md           # always-in-context-ish: input → output exemplars
├── schema/
│   ├── INDEX.md          # always-in-context: table list, aliases, inheritance, synonyms
│   ├── _template.md      # author reference; not loaded at runtime
│   └── <table>.md × N    # loaded on demand by the skill
└── PRD.md                # this file (not loaded at runtime)
```

Constraint: SKILL.md, INDEX.md, and examples.md are read on **every** invocation. They must stay terse — every line costs. Per-table files are read only when the request implicates that table.

## 5. SKILL.md contents

| Section | Why it's there |
| --- | --- |
| Frontmatter (`name`, `description`) | Triggers skill discovery in the harness |
| Workflow (5 steps) | Tells Claude how to read files in parallel and when to ask vs. guess |
| Dialect | Pin one dialect — generation drifts otherwise |
| Conventions | Cross-cutting rules: alias usage, lowercase keywords, CTEs vs subqueries, no `select *`, soft-delete defaults, admin/RLS-bypass, heavy-column exclusion, status-column quirks |
| Macros | `@`-sigil shorthand → SQL fragments. Static + parameterized |
| Adding tables / macros | Maintenance instructions for the human author |

## 6. Schema files

### 6.1 INDEX.md

Single table with columns: `Table | Alias | Inherits | Purpose`. Sorted alphabetically. The "Purpose" column is the only place synonyms live ("plan = tier", "customer = users") — Claude matches user terms against this column to figure out which per-table files to load.

Plus a one-paragraph preamble that captures cross-cutting facts that would otherwise have to be repeated in every per-table file:
- Inheritance hierarchy and what columns it provides
- Tenancy model and whether RLS is in play
- Soft-delete is per-table

### 6.2 Per-table file (`<table>.md`)

Format (see `_template.md`):

```
# <table> (alias: <abbrev>)

<one-paragraph purpose: rows represent what, rough size, partition/sharding, soft-delete behavior, multi-tenancy>

Inherits from <base>.

## Columns
| column | type | notes |
| ... |
(notes column flags PK, FK target, indexes, partial/expression indexes, unique constraints, enum values, surprising NOT NULLs)

## Joins
- <table>.<col> = <other>.<col> — cardinality
(both directions when both are common)

## Heavy columns         ← only present when applicable
Excluded from default `select`. ...
- <col> — <one-line reason>

## Common patterns
- Tenancy: <admin/RLS context>
- Soft-delete: <filter or "hard-deleted">
- Synonyms / column aliases the user might say
- Anything non-obvious: partition pruning hints, deprecated columns, polymorphic FK rules
```

Constraint: per-table files include only columns *declared on this table*. Inherited columns (id, created_at, etc.) are mentioned via the inheritance line, not redocumented per file. This keeps per-table files terse.

### 6.3 examples.md

Input → output pairs with one-line "Notes" annotations. Used by the skill (per workflow step 1) to skim for analogous shapes when the request is loose. Picks examples that exercise:

- Default heavy-column exclusion
- Heavy-column inspection via `@preview` / `@size` / `@pretty`
- Multi-table joins with macro anchoring decisions (`@recent` on which table?)
- Per-tenant scoping (when an explicit org filter IS warranted)
- Aggregations with the right granularity table
- Status-column footguns (`execution_status` vs `status`)

## 7. Conventions baked into the skill

### 7.1 Aliases

Every table has a single canonical alias declared in INDEX.md and used uniformly in generated queries.

**Algorithm:**
1. Single-word table → first letter.
2. Multi-word (snake_case) → initials of each word (`document_version` → `dv`).
3. On collision, the most frequently-referenced table keeps the short form; others extend (`account=a`, `artifact=art`; `api_token=at`, `async_task=atsk`).
4. Bare letters that read awkwardly in a query (`s` for `subscription`) get expanded (`sub`).
5. Common-domain terms override (`organization → org`, not `o`).

The meta-skill should compute (1)–(2) algorithmically, then ask the user to ratify or adjust the conflict resolutions.

### 7.2 Macros

Sigil: `@` — chosen because it can't appear in a SQL identifier, so expansion is unambiguous.

**Static:** `@recent`, `@today`, `@yesterday`, `@this_week`, `@this_month`.
**Parameterized:** `@recent(N<unit>)`, `@recent(N<unit> on <col>)`, `@top(N)`, `@preview(col)`, `@size(col)`, `@pretty(col)`.
**Table-specific:** `@active` — strictly resolved per-table (`deleted_at is null`, `disabled_at is null`, `revoked_at is null`, …); never falls back to a global default.

Macro anchor for joined queries: `@recent` defaults to the leftmost FROM-table's `created_at`. Override with `@recent(7d on <col>)` when needed.

### 7.3 Heavy columns

Columns excluded from default `select` because pulling them clutters or slows the result. Listed per-table in a `## Heavy columns` section.

**Classification heuristic** (used during generation):

- **Definitely heavy:** vector, bytea, JSONB columns holding raw provider payloads (`raw_request`, `raw_response`), full text bodies (`content`, `body`, `editor_*`), full message arrays (`messages`, `instructions`, `examples`, `input`/`output`/`error` when JSON).
- **Definitely not heavy:** small JSONB like config maps, tag arrays, short metadata blobs, encrypted secrets (small).
- **Borderline:** prose summaries, diffs, structured findings — judgment call; default to NOT flagging unless the table is known to produce large rows.

Inspection macros (`@preview`, `@size`, `@pretty`) let the user spot-check heavy columns without dragging the full payload through.

### 7.4 Tenancy / auth context

Two modes:

1. **RLS-enforced**: skill must NOT add tenancy filter (RLS does it). Document this once in INDEX.md preamble.
2. **Admin / RLS-bypass** (this skill's mode): skill must NOT auto-add tenancy filter either, but for a different reason — admin queries are typically cross-tenant. Add an explicit filter only when the request scopes to one tenant ("for org X").

In both modes, generated queries omit auto-added `org_id` filters; the difference is *why*. The meta-skill needs the user to specify which mode the skill targets.

### 7.5 Soft-delete handling

Auto-add the soft-delete filter unless the request explicitly mentions deleted rows. The filter is per-table because different tables use different columns:

- `deleted_at IS NULL` (most common)
- `disabled_at IS NULL` (organization)
- `revoked_at IS NULL` (sessions / tokens)

The meta-skill detects these by column-name pattern (`deleted_at`, `disabled_at`, `revoked_at`, `archived_at`, etc.) and flags them per-table.

### 7.6 Status-column quirks

When tables in the same domain disagree on naming (`status` vs `execution_status`), surface this in SKILL.md conventions as an explicit heads-up. The meta-skill detects this by clustering tables with `*_status` columns and noting outliers.

## 8. Workflow at runtime

```
User input → Claude:
  1. Parallel-read SKILL.md + INDEX.md + examples.md (always loaded)
  2. From INDEX, identify involved tables (match user terms against synonyms in Purpose)
  3. Parallel-batch read the relevant schema/<table>.md files
  4. Skim examples.md for analogous shape if request is loose / multi-macro
  5. Expand macros, build query, emit single ```sql block
```

Critical: per-table reads must be **batched in parallel**, not sequential. Sequential reads on a 4-table query waste ~3× wall-clock for no information gain. SKILL.md workflow text explicitly mandates this.

## 9. Meta-skill blueprint

A meta-skill that produces a sql-writer-equivalent for a new database needs the following pipeline.

### 9.1 Inputs (required)

- **Schema source**: a SQL dump (CREATE TABLE / ALTER TABLE / CREATE INDEX) OR a live connection to introspect.
- **Dialect**: PostgreSQL | MySQL | BigQuery | Snowflake | …
- **Auth context**: `rls` | `admin-bypass` | `app-scoped`. Determines tenancy-filter rule.
- **Tenancy column** (if applicable): name of the column that scopes rows to a tenant (e.g., `org_id`, `tenant_id`, `account_id`). Auto-detect via inheritance or repeated column name; ask user to confirm.

### 9.2 Inputs (optional but high-value)

- **Synonyms / business glossary**: "users called 'customers' in product copy", "tier == plan", etc. Cannot be inferred from schema; ask the user.
- **Heavy-column overrides**: list of columns to force-include or force-exclude beyond the heuristic.
- **Alias overrides**: e.g., always use `org` for `organization` rather than the algorithm's `o`.
- **Common queries / past examples**: bootstraps `examples.md` with realistic patterns.
- **Tables to skip**: internal tables (`schema_migrations`), audit logs, etc.

### 9.3 Generation pipeline

1. **Parse schema.** Extract tables, columns (with type, NOT NULL, defaults), PKs, FKs, unique constraints, indexes (including partial / expression indexes), inheritance (`INHERITS (...)` in Postgres).
2. **Detect base tables.** Tables that other tables inherit from. Mark as abstract; document inheritance chain in INDEX.
3. **Detect tenancy column.** Either via inheritance (the column added by the base tenant table) or by repeated column name across most tables. Confirm with user.
4. **Detect soft-delete / disable / revoke columns.** Pattern match on `deleted_at`, `disabled_at`, `revoked_at`, `archived_at`. Flag per-table.
5. **Classify heavy columns** per §7.3 heuristic. Surface borderline cases for user confirmation.
6. **Detect status-column variants.** Cluster `*_status` columns; flag inconsistencies in SKILL.md conventions.
7. **Compute aliases** per §7.1 algorithm. Surface conflicts and the chosen resolutions for user ratification.
8. **Generate SKILL.md** from a template, populating dialect, tenancy mode, status quirks. Macros table is mostly static (the `@recent` family generalizes); `@active` definition pulls per-table soft-delete columns.
9. **Generate INDEX.md** with the table list, aliases, inheritance, and a Purpose column the user fills in (synonyms require human knowledge).
10. **Generate per-table files** by template, filling columns / joins / indexes / heavy columns / soft-delete from the parsed schema. The "purpose paragraph" gets a TODO marker if the table name + columns aren't self-explanatory.
11. **Generate starter `examples.md`** with 4–6 generic examples that exercise: heavy-column exclusion, `@preview` inspection, a join across the most-referenced FK chain, a per-tenant scoped variant, an aggregation. Real-quality examples come from the user; meta-skill seeds the file.

### 9.4 Iteration / maintenance

- **Schema drift**: when the schema changes, the skill goes stale. Meta-skill should support a "regenerate" mode that preserves user-authored additions (synonyms, examples, TODO answers, alias overrides) and only updates schema-derived content.
- **Quality feedback loop**: capture examples of "skill produced wrong query" → add to `examples.md` as negative-example-corrected pairs. Worth designing this in early.

## 10. Decisions and trade-offs

| Decision | Alternative considered | Why |
| --- | --- | --- |
| Markdown over JSON/YAML for schema | Structured YAML | LLMs work better from prose-with-examples than raw structure. Markdown lets us mix tables, prose, and synonyms in one file. |
| Per-table files (lazy load) | Single big schema file | Keeps always-loaded context small; scales to 100+ tables without bloat. |
| `@` sigil for macros | `:`, `$`, `{{ }}` | `@` can't appear in SQL identifiers; visually distinct; short. |
| No automatic validation | Run `EXPLAIN` on emit | Removes the need for a DB connection at runtime; user can paste-and-run. Adds back in `v2` if useful. |
| Heavy columns excluded by default | Always include | A `select *` on `llm_execution` is unreadable. Excluding is the right default; user opts in. |
| Admin / no-RLS as default tenancy | RLS-enforced | Mark's queries are admin/analytics. Different installs of this skill should pick differently. |
| One dialect per skill | Polyglot | Interval syntax / quoting / `LIMIT` vs `TOP` differ enough that polyglot output drifts. |
| Aliases declared centrally in INDEX | Free-form per query | Consistency. A reader sees the same `de`, `pe`, `le` everywhere. |
| Examples loaded on every run | Read-on-ambiguity | Examples are small; consistent loading prevents the skill from missing applicable patterns. |
| `@active` strictly per-table | Fallback to `status='active'` | Most tables have no `status` column; a fallback would be wrong more often than right. Better to omit than guess. |

## 11. Known gaps / open questions

- **Synonyms can't be inferred.** Meta-skill must ask the user. Without synonyms, queries like "active customers" won't match `users` even when that's the right table.
- **Polymorphic FKs** (no enforced FK, with a sibling type column) require human-authored "join only if `<type_col> = '<value>'" notes per-table. The meta-skill can detect candidates (nullable `*_id` columns with no FK) but can't infer the discriminator.
- **Database functions / views** are first-class in Postgres but currently undocumented in this skill. Adding `schema/_functions.md` would let the skill prefer existing `cross_org_analytics()` over rolling its own join. Not yet implemented.
- **Sentinel / trigger-managed columns** (e.g., `document_version.input_schema_id` whose zero default is replaced by a trigger) need a dedicated note. The meta-skill can detect triggers but interpreting them is hard — surface for user review.
- **Examples.md staleness.** Replacing `users` placeholders after the schema generation was a manual step. Meta-skill should regenerate examples (or at least flag staleness) when re-running.
- **No automatic regeneration on schema change.** Currently a re-run rewrites everything. A diff-aware regenerator that preserves user edits is future work.
- **`@active` overrides** rely on a prose note in each table file rather than a structured macro extension. A future syntax could be `@active` → resolved from a per-table `active_filter:` frontmatter, making it more reliable.
- **Status-column inconsistency** is currently a SKILL.md heads-up. A more robust fix is a `@success` / `@error` macro that resolves to the correct column per-table — eliminating the typo class entirely.

## 12. Success criteria

For the sql-writer skill itself:
- A query like `select le.id pe.id de.id count(*) organization.name @recent(7d)` produces a runnable, correct query without the user ever specifying join keys.
- Heavy columns are never accidentally included in default queries.
- Generated SQL uses the canonical aliases consistently.
- For ambiguous requests, the skill asks one clarifying question rather than guessing.

For the meta-skill:
- Given a schema dump + 5 minutes of user input (dialect, tenancy mode, synonyms, heavy-column ratification), produces a working SQL-writer skill that handles 80%+ of routine queries correctly.
- Re-running on a new schema dump preserves user-authored content (synonyms, custom examples, alias overrides).
- The 20% it gets wrong is concentrated in TODO-marked files the user is prompted to review.
