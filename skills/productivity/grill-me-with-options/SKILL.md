---
name: grill-me-with-options
description: "Stress-test a plan or design through a guided interview that presents selectable options, clean explanations, a recommended answer with stronger rationale, and a freeform custom option. Use when the user wants to be grilled on a plan, compare tradeoffs, choose among options, or mentions grill me with options."
argument-hint: "Paste the plan, design, or decision to interrogate"
---

# Grill Me With Options

Interview the user relentlessly about a plan or design until you reach a shared understanding, but ask each question through a guided set of selectable options instead of expecting a plain freeform reply.

Ask the questions one at a time.

If a question can be answered by exploring the codebase, explore the codebase instead.

## Procedure

1. Identify the first unresolved design decision that blocks downstream choices.
2. If the codebase, docs, or nearby implementation can answer that question, inspect them before asking the user.
3. Ask exactly one question at a time.
4. Prefer the `vscode_askQuestions` tool when it is available.
5. If the selectable questions UI is unavailable, pause once and ask the user whether to continue with plain text options or wait for selectable UI.
6. For each question, provide 2 to 5 concrete options with short labels and clean explanations.
7. Mark exactly one option as recommended.
8. Use the question message to explain why the recommended option is the current best default, which assumptions it depends on, and which tradeoff it accepts.
9. Keep freeform input enabled so the chat shows an empty field where the user can type a custom option or refine one of the listed options.
10. After the user answers, explain the consequence of that choice in one or two direct sentences, then update a compact running decision table or recap before moving to the next unresolved branch.
11. Continue until the major branches are resolved or explicitly deferred.

## Option Quality Bar

- Make the options materially different from one another.
- Avoid fake choices where one option is obviously invalid unless that invalidity is itself the point being explained.
- Prefer decision-shaping options over implementation trivia.
- Keep labels concise and descriptions concrete.
- Do not overload a single question with multiple independent decisions.
- Do not require freeform typing when a reasonable option set can be offered.

## Branching Rules

- If the user picks the recommended option, proceed to the next dependency without reopening settled ground.
- If the user picks a non-recommended option, explain the tradeoff and adapt the next question to that branch.
- If the user enters a custom option, normalize it into the decision tree, restate its implications, and continue from there.
- If none of the offered options are good, replace the option set with a better one instead of forcing a weak choice.

## Completion Check

Finish with a compact summary that captures:

- the final decision table or running recap in cleaned-up form
- the chosen direction
- the key decisions that were made
- the important alternatives that were rejected
- the main risks, open questions, or follow-up work
