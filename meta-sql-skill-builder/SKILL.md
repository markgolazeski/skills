---
name: meta-sql-skill-builder
description: Build a sql-writer-style Claude skill for a target database schema. Use when the user wants to bootstrap SQL-generation tooling for a new schema, port the sql-writer pattern to another database, or regenerate after schema changes. Walks through schema input, dialect, tenancy model, and produces SKILL.md + per-table schema files + macros + examples. Design rationale in reference/PRD.md.
---

# Meta SQL Skill Builder

Generates a `sql-writer`-style Claude skill for a target database. Output is a complete skill folder ready to install (e.g., into `~/.claude/skills/`).

## When to use

- Bootstrapping SQL tooling for a database that has no skill yet.
- Porting the sql-writer pattern to a second database (e.g., a separate analytics DB).
- Regenerating after major schema changes — preserves user-authored synonyms, custom examples, and TODO answers.

## Workflow

Follow the phases in order. Use a subagent for bulk per-table generation (Phase 4 step 4) to keep the schema dump out of the main context.

### Phase 1: Interview

Use `AskUserQuestion` for multi-option questions. Batch related questions into a single prompt where possible (e.g., dialect + auth context + tenancy model is one batched question). Skip questions whose answers are unambiguous from the schema — propose and confirm rather than asking blind.

Required:

1. **Output directory** for the new skill (absolute path).
2. **Schema source**: SQL dump file path | live DB introspection | inline paste. If a file path in a git repo, capture the commit hash for version tracking (see Phase 4 step 1).
3. **Dialect**: PostgreSQL | MySQL | BigQuery | Snowflake | Other (ask which).
4. **Auth context**:
   - `admin / RLS-bypass` — skill should NOT auto-add tenancy filters; cross-tenant is the typical case.
   - `RLS-enforced` — skill must NOT add tenancy filter (the database does it).
   - `scoped per-user` — skill MUST add tenancy filter to every tenant-scoped query.
5. **Tenancy column** (if applicable): auto-detect candidates first (search the schema for repeated column names like `org_id`, `tenant_id`, `account_id`); confirm or override with the user.
6. **Tables to skip**: internal tables (`schema_migrations`, audit logs, materialized internals).

Optional but high-value:

7. **Synonyms / glossary**: free-form. Ask: "what would you say in conversation that differs from the column / table name?" Capture pairs like "plan = tier", "customer = users". The schema can't reveal these; if you skip this step, the generated skill will miss obvious matches.
8. **Heavy-column overrides**: force-include or force-exclude columns the heuristic gets wrong.
9. **Alias overrides**: e.g., always use `org` for `organization` rather than the algorithm's `o`.
10. **Common queries / past examples**: bootstraps a strong `examples.md`.

### Phase 2: Parse the schema

Read the schema source. Extract per-table:

- Columns: name, type, NOT NULL, DEFAULT (only flag interesting defaults), CHECK constraints worth noting.
- Primary key (`ALTER TABLE ... ADD CONSTRAINT ... PRIMARY KEY`).
- Foreign keys (`... FOREIGN KEY ... REFERENCES ...`).
- Unique constraints.
- Indexes including partial (`WHERE ...`) and expression indexes (`lower(...)`).
- Inheritance (Postgres only: `INHERITS (...)`).
- Triggers (presence; flag for human review — interpreting them is hard).

For SQL dumps: grep for `CREATE TABLE`, `ALTER TABLE`, `CREATE INDEX`, `CREATE TRIGGER` and read the relevant sections. For live DB: use the dialect's introspection queries.

### Phase 3: Derive cross-cutting facts

- **Inheritance hierarchy.** Identify base tables (mark abstract; generate a stub per-table file noting "do not query directly").
- **Tenancy column.** From inheritance (column added by base tenant table) or repeated-name detection. Confirm with user if any ambiguity.
- **Soft-delete / disable / revoke columns.** Pattern match: `deleted_at`, `disabled_at`, `revoked_at`, `archived_at`. Per-table; record column name for the `@active` macro definition.
- **Status column variants.** Cluster columns named `status` or `*_status`. If two tables in the same domain disagree (`status` vs `execution_status`), surface as a SKILL.md heads-up.
- **Heavy column candidates.** Apply `reference/heavy-column-heuristic.md`. Surface borderline cases for ratification.
- **Aliases.** Apply `reference/alias-algorithm.md`. Surface conflicts for ratification.

### Phase 3.5: JSON shape discovery (optional, skippable)

For each heavy JSON / JSONB column identified in Phase 3, sample real values to document the payload structure so the generated skill can write extraction queries (`raw_response->'choices'->0->'message'->>'content'`) without users having to know the shape by heart.

The meta-skill does NOT connect to the database itself. Instead:

1. Generate a sampling query per column from the template in `reference/json-shape-discovery.md`.
2. Print all queries to the user with the save-path convention: `./json-samples/<table>__<column>.json`.
3. Ask the user to run them (any tool — `psql`, BigQuery console, internal admin script) and save outputs to those paths. Per-column or whole-step skip allowed.
4. Once the user signals "done", read each available file, walk paths per the algorithm in `reference/json-shape-discovery.md`, apply redaction rules, and prepare a `## JSON shape: <col>` section for inclusion in the per-table file (Phase 4 step 4).

The entire phase is skippable. Skip → generate per-table files without shape sections; the user can re-run in regeneration mode later to add them.

See `reference/json-shape-discovery.md` for: sampling query templates (all dialects), the path-walking algorithm, redaction rules, output format, and failure-mode handling.

### Phase 4: Generate the skill

Write to the target directory using the templates in `templates/`:

1. **`SKILL.md`** from `templates/SKILL.md.tmpl`. Substitute: dialect name, dialect-specific syntax notes (`reference/dialect-notes.md`), tenancy mode wording (depends on auth context — three variants), status-column quirks, alias usage line. **Capture schema version** (see below).
2. **`schema/INDEX.md`** from `templates/INDEX.md.tmpl`. Preamble describes inheritance + tenancy mode. Table is alphabetical with `Table | Alias | Inherits | Purpose`. Purpose: one-line summary derived from table name + columns + user-supplied synonyms; mark `<!-- TODO: confirm -->` when unclear.
3. **`schema/_template.md`** — copy `templates/_table-template.md` verbatim as the author reference.
4. **`schema/<table>.md`** files. For >10 tables, delegate to a subagent batch with `reference/per-table-format.md` as the format spec. Skipped tables get no file. Format details in `reference/per-table-format.md`.
5. **`examples.md`** from `templates/examples.md.tmpl` — adapt to the target schema. Pick the most central table (highest FK fan-in, or named in interview as "headline analytics"). Generate 4-6 examples covering: heavy-column exclusion, `@preview`/`@size` inspection, a join chain, a per-tenant scope, an aggregation, the status-column quirk if applicable.

### Schema version tracking

For generated skills to detect drift, capture the schema source commit when writing `SKILL.md`:

- **If schema source is a file path in a git repo**: run `git log -1 --format=%H -- <schema_file_path>` and record the commit hash in the frontmatter as `schema_source_commit: <hash>`.
- **If schema source is a SQL dump (not in git) or live DB**: record `schema_source_commit: (not tracked; <reason>)` in the frontmatter so users know why drift detection isn't available.

This allows users to run `git diff <hash> -- <schema_file>` later to spot changes and decide whether to regenerate. See `reference/schema-version-tracking.md` for drift-detection workflows.

### Phase 5: Verify and report

- **File count**: expect (number of non-skipped tables) + 4 (`SKILL.md`, `examples.md`, `schema/INDEX.md`, `schema/_template.md`).
- **Spot-check 3 random per-table files**: confirm columns match the schema, FKs match `ALTER TABLE`, heavy columns are reasonable.
- **Report** to the user:
  - Tables generated.
  - Final alias table (with conflict resolutions called out).
  - TODO markers (purposes that need human confirmation).
  - Schema anomalies worth knowing (no-PK tables, polymorphic FKs, inheritance bases, sentinel-trigger columns, status-column inconsistencies).
  - Install instructions: how to wire the new skill into the user's harness.
  - Schema source commit (if tracked) so they know what hash enables drift detection.

## Regeneration mode

When invoked on a target directory that already has a generated skill:

1. Detect by presence of `SKILL.md` + `schema/INDEX.md` in the target.
2. Preserve user-authored content:
   - Synonyms in `INDEX.md` Purpose column (anything beyond a schema-derived one-line summary).
   - All entries in `examples.md`.
   - `Common patterns` sections in `schema/<table>.md` files (mostly user-authored after first generation).
   - User-authored TODO answers (paragraphs that replaced `<!-- TODO -->` markers).
3. Refresh only schema-derived sections: Columns, Joins, Heavy columns, inheritance line.
4. Show the user a diff of what would change before writing.

## References (read on demand)

- `reference/alias-algorithm.md` — alias generation rules and conflict resolution.
- `reference/heavy-column-heuristic.md` — heavy-column classification.
- `reference/macros.md` — canonical macro set + dialect variants.
- `reference/dialect-notes.md` — per-dialect quirks. Postgres complete; others stub.
- `reference/per-table-format.md` — exact format of generated `schema/<table>.md`.
- `reference/schema-version-tracking.md` — capturing schema source commit and detecting drift.
- `reference/PRD.md` — original design rationale (the document that motivated this meta-skill).

## Templates (literal content for generated files)

- `templates/SKILL.md.tmpl`
- `templates/INDEX.md.tmpl`
- `templates/_table-template.md`
- `templates/examples.md.tmpl`
