---
name: product-ideation
description: Clarify an underspecified application idea with the product owner and prepare an Idea Brief before product definition. Use for unresolved product intent, not routine implementation of agreed requirements.
---

# Product ideation

Keep every material product decision with the owner. Manage discovery through
an Idea Brief. Do not write a PRD, architecture, implementation plan, or code.

## Start or resume

Read the request, prior discussion, and any existing brief or decision log.
Keep owner statements distinct from agent proposals. If evidence conflicts,
ask for clarification. Silence and approval of unrelated work imply no choice.

Show all four states at the start and after each material decision, even
when empty. Group updates from one reply into a single refreshed view.

- **Decided** — explicit owner choices and confirmed constraints.
- **Open now** — unresolved choices the owner can meaningfully answer.
- **Not yet specifiable** — unknowns and the missing information each needs.
- **Out of scope** — distinguish owner exclusions from work deferred to later stages.

## Run a discovery round

Work breadth-first. Establish the intended user, problem, product promise,
and core loop (what the user does and what value they receive). Then clarify
success, scope, and domain rules that could change the concept. Record
volunteered technical constraints without pursuing implementation details.

Ask only the next one to three meaningful questions, prioritizing those that
unlock other decisions. Wait for the reply. Skip settled questions. Explain
relevant options and trade-offs when helpful. Label recommendations as
proposals and allow other answers or uncertainty.

For each material choice, log a stable ID, the decision, the owner's short
rationale, and its immediate consequence. Mark missing rationale open and
seek it when relevant. Treat consequences requiring a choice as open.
Preserve superseded entries and link replacements.

Reassess dependencies after each decision. Expose newly answerable questions,
retire invalid ones, and reopen affected choices when earlier intent changes.
If progress depends on unavailable evidence, identify it and pause.

## Prepare the Idea Brief

Produce a self-contained Markdown brief that another agent can use without
the conversation. Update an existing brief when available. Save only to an
authorized destination, otherwise return the complete brief in the response.

Include these sections:

- **Status** — draft or owner-confirmed, with blockers.
- **User and problem** — audience, context, and unmet need.
- **Promise and core loop** — outcome, user action, value, and any repetition.
- **Success** — how the owner would recognize that value.
- **Scope** — inclusions, exclusions, material rules, and stated constraints.
- **Decision log** — ID, decision, owner rationale, consequence, and status.
- **Remaining uncertainty** — open and deferred items, dependencies, and impact.
- **Handoff to product definition** — confirmed intent, questions that can
  safely wait and why, and whether PRD development is ready to begin.

Keep the brief provisional while material intent remains unresolved. Present
the complete brief for owner confirmation before marking it ready. Leave
project-specific acceptance gates separate from ideation. Stop at handoff.
Brief approval grants no implementation authority.
