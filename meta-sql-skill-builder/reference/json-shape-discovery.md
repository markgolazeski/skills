# JSON Shape Discovery

Optional Phase 3.5 of the meta-skill workflow. Documents the structure of heavy JSON/JSONB columns by sampling rows so the generated skill can write extraction queries without users having to know the payload shape by heart.

The meta-skill itself does NOT have a database connection. Instead, it emits sampling queries for the user to run, and ingests the JSON output files.

## When to do it

Worth doing when:
- The schema has heavy JSON/JSONB columns the user expects to extract from frequently (LLM responses, webhook payloads, event bodies, UI form definitions).
- The user is willing to run a handful of read-only queries.

Skip when:
- Few JSON columns and they're small.
- DB access isn't available at all (note: file-based ingest still works if the user can run queries via *any* tool).
- User opts out per-column or for the whole step. **The step is always skippable.**

## Workflow

1. For each heavy JSON/JSONB column identified in Phase 3, generate a sampling query from the template below.
2. Print the queries to the user with the save-path convention: `./json-samples/<table>__<column>.json`.
3. Ask the user to:
   - Run the queries (any tool — `psql`, BigQuery console, an internal admin script).
   - Save each result as a JSON array at the path printed.
   - Or, for any column, type `skip` to omit shape discovery for that one.
4. Once the user signals "done", read each provided file, walk its JSON, and emit a `## JSON shape: <col>` section in the corresponding per-table file (Phase 4 step 4).

Missing files → that column is skipped silently (no error).

## Sampling query template (PostgreSQL)

```sql
-- File: json-samples/<table>__<column>.json
-- Run with: psql ... -At -c "<sql>" > json-samples/<table>__<column>.json
select coalesce(jsonb_agg(payload), '[]'::jsonb)
from (
  select <column>::jsonb as payload
  from <table>
  where <column> is not null
  -- Optional: filter on success / error / type if the payload shape varies by row state.
  -- e.g.: and status = 'SUCCESS'
  order by random()
  limit 100
) sub;
```

Notes:

- `::jsonb` cast normalizes `json` columns; lossless for shape inference.
- `order by random() limit 100` produces a representative sample. For tables where freshness matters more than representativeness, suggest `order by created_at desc limit 100` instead.
- If the column's shape varies by another column (e.g., `raw_response` differs between `OPENAI` and `ANTHROPIC` providers), suggest **multiple sampling queries** — one per discriminator value. Output paths: `<table>__<column>__<discriminator>.json`.
- For potentially sensitive columns (anything that may contain PII — `content.body`, `error.email`, etc.), warn the user before printing the query and suggest a sanitization filter or smaller sample.

## Other dialects

The same pattern works with dialect-appropriate syntax. Stubs:

- **MySQL**: `select json_arrayagg(payload) from (select <col> as payload from <table> where <col> is not null order by rand() limit 100) sub;`
- **BigQuery**: `select array_agg(to_json_string(<col>)) from (select <col> from <table> where <col> is not null order by rand() limit 100);` — output is an array of JSON strings.
- **Snowflake**: `select array_agg(<col>) from (select <col> from <table> where <col> is not null sample (100 rows));`

Validate before shipping.

## Path-walking algorithm

When processing a sample file (a JSON array of N row values):

```
def walk(node, prefix=""):
  if isinstance(node, dict):
    for k, v in node.items():
      yield from walk(v, f"{prefix}.{k}" if prefix else k)
  elif isinstance(node, list):
    for item in node:
      yield from walk(item, f"{prefix}[]")
  else:
    yield (prefix, type_of(node), node)

paths = defaultdict(list)
for row in sample:
  for path, type_, value in walk(row):
    paths[path].append((type_, value))
```

Then for each path:
- **coverage** = (rows containing this path) / N
- **type** = modal type across observations (if mixed, pick the most common and note `(mixed: string|null)`)
- **example** = a short representative value (truncated, sanitized — see redaction rules)

## Redaction and trimming

- Truncate string examples to **~50 characters**, with `…` suffix.
- Redact any value whose path matches a sensitive pattern:
  - Path contains: `email`, `token`, `secret`, `key`, `password`, `auth`, `credential`, `phone`, `ssn`
  - Replace value with `<redacted>` in the example column.
- **Rare paths** (coverage <5%) → move to a separate "Rare paths" subsection below the main table, so the main table stays focused on the always-present shape.
- **Array indices** collapse to `[]`. The walking algorithm already does this; don't emit `choices[0]`, `choices[1]`, etc. — just `choices[]`.

## Output format

Append to the per-table file after `## Heavy columns`, before `## Common patterns`:

```
## JSON shape: <col> (sampled N rows on <date>)

Column type: `jsonb` (or `json` — note casting requirement for operators).

| path | type | coverage | example |
| --- | --- | --- | --- |
| `id` | string | 100% | `chatcmpl-abc123` |
| `choices[].message.content` | string | 100% | "Hello, …" |
| `choices[].finish_reason` | string | 100% | `stop` |
| `usage.prompt_tokens` | number | 100% | 42 |
| `model` | string | 100% | `gpt-4o-2024-08-06` |

Extraction examples:
- Assistant text: `<col>->'choices'->0->'message'->>'content'`
- Token counts: `<col>->'usage'->>'prompt_tokens'` (as text — cast to int if needed)

Rare paths (<5% coverage):
- `error.code` (string, 3%) — present only on failures.
```

## Regeneration

On re-run with new sample files:
- Replace the entire `## JSON shape: <col>` section.
- Preserve the rest of the per-table file (Common patterns, user-authored notes).

If no new sample is provided and a section already exists, leave it untouched.

## Failure modes to handle

- **File doesn't exist**: skip silently; no shape section.
- **File is empty array `[]`**: skip; note `<!-- JSON shape: no sample rows -->`.
- **File is invalid JSON**: surface to the user, ask them to re-run the query.
- **All values are null**: skip; the column is empty in practice.
- **Inconsistent shape** (no path with >50% coverage): note in section header that the shape is highly variable; consider sampling by discriminator.
