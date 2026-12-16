# Spec 002: Golden Ticket Evaluation Harness

Status: accepted
Verification: `eval/run_evals.py`, `tests/test_evals.py`

## Problem

Spot checks do not catch threshold regressions when taxonomy rules or lexical weights change.

## Requirements

- **AC-002.1** `eval/run_evals.py` evaluates all 80 cases in `eval/golden_tickets.jsonl` offline with `--backend lexical`.
- **AC-002.2** Metrics separate `accuracy_on_routed` from `review_rate` so high accuracy is never achieved silently by over-abstaining without visibility.
- **AC-002.3** CI runs unit tests, lint, type checks, secret scan, and the offline eval harness on every push to `main`.
