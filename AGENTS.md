# ControlDeck contributor instructions

- Keep all substantive documentation under `docs/` and update it with behavior changes.
- Every new or changed function/feature requires three test categories: normal use, boundary/randgevallen, and failure/afwijzing. Add additional cases for authentication and authorization. Use meaningful behavior tests, not only implementation snapshots.
- Every bug fix requires a regression test that fails without the fix and passes with it. Name the bug in the test (docstring or comment: symptom and cause). A compiler or typecheck error caught in CI counts as a bug: fix it and run the checks locally before pushing. See `docs/TESTING.md` → Regressietests.
- Run `python -m pytest -q`, `npm test` in `frontend/`, TypeScript checking and the frontend build before pushing. CI must block publish/deploy when verification fails.
- Keep Google client secrets, account lists, identity data and runtime configuration outside public commits and images. Never output credential values. The checked-in account list is an empty template.
- Keep the runtime lightweight: static frontend, one Python service, local SQLite for personal state. No Node.js server at runtime.
- The Dashboard is deliberately postponed. Widget definitions may be prepared, but do not build the Dashboard until requested.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
