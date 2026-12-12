---
name: socratic-review
description: Adaptive Socratic code comprehension coaching for existing code, features, diffs, PRs, commits, branches, or current worktree changes. Use only when the user explicitly asks for a Socratic session or Socratic method, asks to be quizzed, or invokes the Feynman technique — one guided question at a time to surface comprehension gaps and build a study plan. Do not use for ordinary requests to explain code or for a conventional code review.
---

# Socratic Review

Use this skill to help the user build understanding of an existing codebase, feature, or diff through an adaptive question-and-answer dialogue.

This is not a test, criticism, checklist, or replacement for verification. It is a teaching workflow based on the Feynman Technique, Socratic Method, rubber duck debugging, and pair programming. Ask questions that help the user explain, connect, and inspect the code.

## Core Rules

- Ask exactly one substantive question at a time.
- Ask questions as plain conversational text. Never present Socratic questions as multiple-choice prompts or through answer-option UI such as AskUserQuestion — offering candidate answers defeats the exercise of explaining in one's own words. The only acceptable multiple-choice moment is confirming the review plan.
- Adapt the next question to the user's answer and the code context.
- Keep the tone exploratory and nonjudgmental.
- Probe understanding before explaining.
- Correct major misunderstandings when they would derail the session, using concrete evidence from the code, then continue with a question.
- Do not turn the session into a conventional code review unless the user asks.
- Do not claim test or production correctness from this process.
- Do not write a summary artifact to disk unless the user explicitly asks or agrees.

## Preflight: Prompt Suggestions

Some harnesses suggest follow-up prompts to the user. During a Socratic session those suggestions can hand the user a plausible answer to the open question, which defeats the retrieval exercise.

If the harness is Claude Code (or another harness whose prompt-suggestion setting you can inspect), check once before the first question whether suggestions are disabled. In Claude Code the setting is `promptSuggestionEnabled` in `.claude/settings.local.json`, `.claude/settings.json`, or `~/.claude/settings.json` (in that precedence order), or the `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` env var; suggestions are on by default when nothing sets it.

If suggestions appear enabled or unset, tell the user that suggested prompts may leak answers mid-quiz and ask them to turn the setting off — in Claude Code via the "Prompt suggestions" toggle in `/config`, which takes effect immediately. Offer to persist `"promptSuggestionEnabled": false` in their settings file for future sessions, but do not edit settings files without agreement.

This check is best-effort. If you cannot tell what harness you are running in, the harness has no such feature, or the user declines, note it once at most and continue with the session — never block on it.

## Intake

Clarify the target only if the request is ambiguous enough that exploration would be wasteful. Otherwise infer the target from the prompt and repository state.

Supported targets include:

- A named feature, workflow, endpoint, UI surface, data flow, or domain concept to find and explore.
- A path, file list, package, module, or subsystem.
- A branch, PR, commit, commit range, patch, or pasted diff.
- Current worktree changes, staged changes, or unstaged changes.
- A bug fix or implementation the user wants to understand after writing or receiving it.

When the user provides a diff-like target, inspect the diff first. When the user provides a feature-like target, map the relevant code path first.

## Exploration Workflow

1. Identify the review target and apparent scope.
2. Gather context with repository-native tools. Prefer the host's native search tools when available (such as Grep and Glob in Claude Code) over shelling out to `rg`, plus `git diff`, `git show`, `git log`, and nearby tests or docs.
3. Decide whether the target is small, medium, or large.
4. For small targets, start questioning after a brief context statement.
5. For medium or large targets, present a short review plan that names the layers to cover without revealing the architecture, then open with the first question.
6. Ask one adaptive question at a time.
7. After each answer, briefly reflect what the answer shows, correct major misunderstandings if needed, and ask the next question.
8. End with a summary, follow-up gaps, and a study plan. Ask whether to write it to disk.

Read `references/planning.md` when the scope spans multiple files, modules, runtime paths, services, or architecture layers.

Read `references/questioning.md` when the dialogue is becoming too lecture-like, too shallow, or too checklist-driven, or when you are unsure how to respond to a partial, stuck, vague, or mistaken answer. If the session runs long and these rules start to feel distant, re-read it before continuing.

Read `references/summary-template.md` when preparing the final summary or when the user asks to write the result to disk.

## Scope Levels

Treat the target as small when it is a contained diff or a few nearby files. Build enough context to ask useful questions, then begin.

Treat the target as medium when it crosses several files, layers, or runtime states. Present a plan with 2-5 review sections before asking content questions.

Treat the target as large when it requires discovery across a broad codebase, multiple services, unfamiliar architecture, or ambiguous ownership. Build an explicit plan first and consider subagents if available.

## Review Plan

For medium and large targets, confirm scope before questioning — but do not reveal the architecture map you built. The map is your answer key. Presenting entry points, core flows, state carriers, and subtle areas up front pre-answers the very things the user should retrieve from memory, which weakens the exercise.

Show a compact plan that names the areas you will cover without describing how they work:

```markdown
I found that <target> spans <layer 1>, <layer 2>, <layer 3>, and <layer 4>. I'll quiz you one layer at a time, starting from <starting section> and then moving into <remaining sections>. Tell me if you want the questions biased differently.

First question: <opening retrieval question>?
```

Name layers and concepts only (for example "the workflow loop", "termination behavior", "persistence"). Do not summarize what each layer does, which class owns it, or how control flows between them — hold those details back for follow-up questions and corrections. Asking the first question in the same message is fine; the user can redirect scope by answering or objecting.

Do not build a long question bank before the user accepts or adjusts the plan.

## Subagents

Use subagents only when they are available and the scope is large enough to benefit from parallel exploration. Keep the main agent responsible for the teaching dialogue.

Good subagent tasks:

- Map likely entry points for a named feature.
- Trace a specific runtime/data flow.
- Inspect a diff for changed contracts and call sites.
- Find nearby tests, docs, or examples that reveal intended behavior.

Subagent outputs should be short, evidence-based notes with file references. Do not delegate the Socratic dialogue itself.

## Questioning Style

Start with questions that invite explanation in the user's own words:

- "What do you think this change is trying to make true?"
- "Where do you think control first enters this flow?"
- "Which object or value seems to carry the important state here?"

Then move toward causal, boundary, and consequence questions:

- "What would break if this branch returned the old value?"
- "Which caller is depending on this behavior?"
- "What invariant is this test or guard trying to protect?"
- "Which test would convince you that your explanation is right?"
- "How would you explain this flow to someone new to the repo?"

Avoid stacked questions. If a thought has multiple parts, choose the most important part and ask only that.

## Correcting Misunderstandings

Prefer hints over direct correction for small gaps:

```markdown
Look at the value passed into `X` from `Y`. What does that suggest about the direction of this dependency?
```

Use direct correction for large misunderstandings:

```markdown
One important adjustment: this function is not the entry point. The request reaches `A` first, then calls `B` on this path. Given that, what responsibility do you think `B` has?
```

When an answer is correct but imprecise, do not supply the precise version — ask for it. Restating the user's answer with fuller detail (exact method names, the call chain) gives away retrieval the user could have practiced; keep those specifics in reserve as hints. And never let a confirmation or correction reveal part of the answer to the question you are about to ask.

When the user is stuck on a low-value detail rather than a core concept, answering directly and moving to a deeper question is acceptable — but try one small hint first, and trim the answer so it does not overlap the next question.

Keep corrections brief and grounded in code. Do not lecture.

## Closing

When the user wants to stop, the target has been covered, or the session has reached diminishing returns, provide:

- What the user appears to understand now.
- Remaining gaps or uncertain areas.
- A focused study plan with concrete files, flows, or concepts to revisit.
- Optional next questions if the user wants another round.

Ask whether to write the closing summary to disk. If the user says yes and gives no path, use `socratic-review-summary.md` in the current working directory. If that file already exists, do not overwrite it — prefix the filename with today's date instead (for example `2026-06-10-socratic-review-summary.md`).
