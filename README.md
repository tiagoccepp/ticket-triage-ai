# Ticket Triage AI

Confidence-gated support ticket classifier. High-confidence items auto-route to the matching queue; uncertain, high-severity, or contested tickets go to a human review queue with an append-only audit trail.

## Design choices

- **Taxonomy as data (`src/taxonomy.py`):** Categories and severities live in data rather than model weights, so adding a label requires zero retraining.
- **Closed-world validity gate:** Any label outside the active taxonomy is coerced to `abstain` with `0.0` confidence.
- **Hybrid cross-check (`src/hybrid.py`):** A deterministic lexical baseline cross-checks the model output. `HIGH_SEVERITY`, `LOW_CONFIDENCE`, `DISAGREEMENT`, and `ABSTENTION` route to human review.
- **Duplicate detection and audit trail:** TF-IDF cosine similarity flags similar open tickets, and every triage decision or human override appends an immutable log entry.
- **Keyless fallback and model rotation:** Supports OpenAI-compatible HTTP endpoints (stdlib, no SDK) with rotation on retryable errors (`404`, `429`, `5xx`) and falls back to `abstain` or the offline lexical backend.

## Running locally

```bash
pip install -r requirements.txt
./demo.sh   # API on :8002 in keyless offline mode, UI at /ui
```

```bash
curl -X POST http://localhost:8002/tickets/submit \
  -H 'Content-Type: application/json' \
  -d '{"title":"Double charge","body":"I was charged twice, please refund."}'
curl http://localhost:8002/review-queue
curl http://localhost:8002/metrics
```

## Evaluation and checks

```bash
pytest -q
ruff check src tests eval scripts
mypy src
python eval/run_evals.py --backend lexical
python scripts/check_secrets.py
```

Offline evaluation (`eval/run_evals.py --backend lexical`) runs 80 golden tickets and reports `accuracy_on_routed` separately from `review_rate`.

## Repository layout

```text
specs/    behavior contracts (001, 002)
docs/     constitution, traceability, architecture notes
src/      config, taxonomy, baseline, classifier, hybrid policy, db, api
tests/    offline unit and API tests
eval/     80 golden tickets and evaluation runner
scripts/  secret scanner
```

MIT License. See [LICENSE](LICENSE).
