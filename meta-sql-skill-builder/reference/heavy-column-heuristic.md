# Heavy Column Classification

A column is "heavy" if pulling it in a default `select` would clutter or slow results. Heavy columns are listed in a `## Heavy columns` section in the per-table file and excluded from generated default queries.

## Definitely heavy (always flag)

- **`bytea` columns** — binary blobs.
- **`vector` / pgvector columns** — typically 1k+ floats.
- **`JSONB` / `JSON` columns** named to suggest raw payloads:
  - `raw_request`, `raw_response`, `request_body`, `response_body`
  - `messages`, `instructions`, `examples`, `persona`
  - `input`, `output`, `error` (when the type is JSON, not scalar)
  - `result`, `payload`, `response`
- **`text` columns** named to suggest full content bodies:
  - `content`, `body`, `editor_*`, `markdown_*`, `html_*`
  - `prompt_text`, `output_text`, `transcript`
- **Schema columns**: `input_schema`, `output_schema` (serialized JSON schemas can be large).

## Definitely NOT heavy (do not flag)

- **Small JSONB**: `tags`, `metadata`, `params`, `config`, `properties`, `attributes` (when small).
- **Encrypted secrets**: `encrypted_token`, `*_encrypted`, `secret` — small ciphertext.
- **Pointer columns**: `*_location`, `*_key`, `*_url`, `*_path` — these point at the payload, they aren't it.
- **Short prose**: `name`, `description`, `summary`, `slug`, `title`.
- **Identifiers and timestamps** of any kind.

## Borderline (judgment call — default to NOT flagging)

- **Diff columns**: `*_diff` — sometimes large, often modest. Flag only if the table's purpose is bulk content storage.
- **Findings / recommendations**: `findings`, `recommendation`, `suggested_fixes` — per-row prose. Don't flag unless the schema indicates row-level richness.
- **UI / form description JSONB**: `description` (when JSONB on a form-focused table) — flag.

## Heuristic

```
isHeavy(col):
  if type in (bytea, vector): return true
  if type in (json, jsonb):
    if name matches raw|messages|instructions|examples|persona|payload|response: return true
    if name in (input, output, error, result, *_schema): return true
    if name in (tags, metadata, params, config, properties): return false
    return ASK_USER
  if type in (text, varchar):
    if name matches content|body|editor_*|markdown_*|html_*|*_text|transcript: return true
    if name in (name, description, summary, slug, title, *_location, *_key, *_url): return false
    return false  # default text columns are not heavy
  return false
```

When uncertain, surface the column to the user. Better to under-flag (user can ask for inclusion explicitly) than over-flag (user has to override every time).

## Per-flagged-column description

For each flagged column, write a one-liner explaining what's in it and why it's heavy:

- `raw_request` — full provider request payload (JSON), including the entire prompt/messages array.
- `embedding` — pgvector value (~1.5k floats per row).
- `content` — full document body (CKEditor JSON).
- `messages` — constructed message array sent to the model.

Keep these one-liners terse — they're the entire justification for excluding the column.
