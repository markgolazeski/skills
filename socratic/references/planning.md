# Planning Helper

Use this helper when the review target is medium or large, when the feature must be discovered, or when the user asks about a broad diff.

## Codebase Mapping

Build only enough map to teach effectively.

Prefer this order:

1. User-provided target: names, paths, branches, commits, PRs, pasted diff.
2. Repository inventory: top-level directories, package manifests, framework files, routing/config files.
3. Search terms: feature labels, endpoint names, component names, user-facing copy, command names, domain nouns.
4. Entry points: routes, controllers, commands, jobs, event handlers, UI pages, public APIs.
5. Core collaborators: services, models, state stores, schema definitions, generated clients, config.
6. Evidence of intended behavior: tests, fixtures, docs, examples, migration notes.

Stop mapping when you can explain the target's likely path and ask a useful first question.

## Diff Mapping

For a diff, identify:

- Changed files and their roles.
- New or removed contracts.
- Callers and callees touched by the change.
- Tests or docs added, removed, or missing.
- Behavior that changed without nearby tests.
- Any migration, config, or generated-code implication.

Do not convert this into a findings-first review. Use the map to shape comprehension questions.

## Review Plan Shape

Keep plans short. Use 2-5 sections. Each section should correspond to an understandable concept, not a file-by-file checklist.

The map you built is for your own use. The plan shown to the user should name the sections without explaining them — listing entry points, core flows, and state carriers in the plan gives away the conceptual map before the user has had to retrieve it. Reserve those specifics for shaping questions, evaluating answers, and grounding corrections.

Useful section types:

- Entry points and user/runtime trigger.
- Core data or control flow.
- State, persistence, or external dependencies.
- Error handling, edge cases, and fallbacks.
- Changed contracts and compatibility.
- Tests, examples, and observable behavior.

Invite the user to redirect the plan, but do not block on explicit confirmation — pairing the plan with the first question and letting the user adjust by answering or objecting keeps momentum.

## Subagent Use

Use subagents when the main agent would otherwise spend too long mapping instead of teaching.

Give each subagent a bounded exploration task and ask for concise evidence:

```text
Explore the repository for the feature named "<feature>". Return likely entry points, core files, and any tests/docs that reveal intended behavior. Keep the output concise and include file references.
```

```text
Inspect this diff target: "<branch/commit/range/path>". Return changed contracts, important call sites, and subtle behavior changes. Keep the output concise and include file references.
```

Synthesize subagent notes yourself. Do not expose raw parallel notes unless they help the user.
