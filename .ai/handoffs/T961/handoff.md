# Task Handoff: T961

- task_id: T961 (CI workflow and README code section)
- agent: claude (claude-fable-5-2)
- status: complete_pending_merge
- updated_at: 2026-12-09

## Files changed

- `.github/workflows/validate.yml`: runs `pytest` and `git diff --check` on pull requests and `main`
- `README.md`: new sections describing what `src/` does and how to run the tests

## Decisions made

- Documentation and CI only. No source code, study content, claims or status language changed.
- The README section describes only behavior that an existing test covers.
- No licence file was added; that is the owner's decision.

## Next agent instruction

Keep the README table in step with `src/` when modules are added.
