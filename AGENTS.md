# AGENTS.md

Working agreement for contributors and coding assistants.

## Workflow

1. Behavior changes start in `specs/`. Update the spec before changing code.
2. Write or update a failing test in `tests/` or a golden ticket in `eval/golden_tickets.jsonl`.
3. Implement the smallest change that passes.
4. Keep `docs/traceability.md` and `README.md` aligned with verified behavior.
5. One concern per commit: `docs(specs)`, `test`, `feat`, `fix`, `ci`.

## Invariants

- The model never writes to the database or invents labels outside `src/taxonomy.py`.
- Any label outside the active taxonomy is rejected (`confidence = 0`, routed to `abstain`).
- `HIGH_SEVERITY`, `LOW_CONFIDENCE`, `DISAGREEMENT`, and `ABSTENTION` always route to the human review queue.
- Every classification and human review writes an append-only audit event.
- No secrets in tracked files. `scripts/check_secrets.py` runs in CI.

## Verification

```text
ruff check src tests eval scripts
mypy src --ignore-missing-imports
pytest -q
python eval/run_evals.py --backend lexical
python scripts/check_secrets.py
```
