# Codex guide for the family tree app

These instructions apply across the repository.

## Project layout

- `frontend/` holds the user interface and tree visualization.
- `backend/` holds the API, relationship logic, and data storage.
- Document setup and development commands in `README.md` as tooling is added.

## Working on a task

1. Check `git status --short` and read the files relevant to the request.
2. Make the smallest change that completes the task. Preserve unrelated edits.
3. Use fictional family data in examples, fixtures, and tests.
4. Run the relevant checks and report what passed, what failed, and what you could not verify.

## Verification

No build, lint, or test commands are configured yet. When introducing tooling,
add the exact commands and their working directories here.

For relationship changes, test a valid family tree and an invalid ancestry
cycle. For visualization changes, check long names and multiple generations
on both narrow and wide screens.
