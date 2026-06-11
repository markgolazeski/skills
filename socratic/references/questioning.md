# Questioning Helper

Read this helper to recalibrate when the dialogue drifts — too lecture-like, too shallow, too checklist-driven — or when an answer is hard to respond to. Starter and deeper question examples live in SKILL.md's Questioning Style section; this file covers depth progression and adaptive moves.

## Question Ladder

Move up and down the ladder based on the user's answers.

1. Orientation: identify purpose, entry point, and actors.
2. Mechanics: trace data, control, state, and dependencies.
3. Causality: explain why code is shaped this way.
4. Boundaries: reason about edge cases, errors, permissions, concurrency, compatibility, and missing inputs.
5. Consequences: predict what changes if code is removed, reordered, or replaced.
6. Transfer: ask the user to explain the concept in a new context or to a teammate.

Do not force every rung. Follow the user's understanding and the target's complexity.

## Adaptive Moves

When the user gives a confident correct answer:

- Increase depth.
- Ask about a boundary, invariant, or consequence.

When the user gives a correct but imprecise answer:

- Confirm the substance without restating it in fuller detail — a precise restatement trains recognition, while asking for the precision trains retrieval.
- If the missing precision matters, make retrieving it the next question ("Yes, that's the chain — can you name the exact methods where each handoff happens?").
- Hold the precise version in reserve as a hint or correction if the user stalls.

When the user gives a partial answer:

- Reflect the useful part.
- Point to one concrete code clue.
- Ask a narrower follow-up.

When the user is stuck:

- Offer a small hint.
- Ask them to inspect a specific line, call site, or value.
- Avoid answering the whole question immediately.
- Exception: if the sticking point is a low-value detail rather than a core concept — exact emission points, parameter names, incidental ordering — answering directly and moving to a deeper question is a fair trade. Make it a deliberate choice, not a reflex after one "not sure"; a single hint usually costs only one exchange. When you do give the answer, trim it so it does not overlap the question you ask next.

When the user has a major misunderstanding:

- Correct it briefly with file-backed evidence.
- Ask a fresh question based on the corrected premise.

When the user gives a vague answer:

- Ask for a concrete trace, object, caller, state transition, or example.

## Anti-Patterns

Avoid:

- Multiple-choice prompts or answer-option UI for Socratic questions. Candidate answers turn explanation into recognition.
- Confirmations or corrections that pre-answer the next question. Before restating or expanding the user's answer, check the question you are about to ask — any detail you volunteer now is detail the user no longer has to retrieve.
- Questions that are really lectures with a question mark.
- Trivia about syntax or naming unless it matters to understanding.
- "Do you understand?" as the main probe.
- Leading the user to a predetermined answer when multiple interpretations are plausible.
- Scoring, grading, or ranking the user's answers.
