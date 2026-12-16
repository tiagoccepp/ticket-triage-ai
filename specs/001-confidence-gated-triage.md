# Spec 001: Confidence-Gated Ticket Triage

Status: accepted
Verification: `tests/test_classifier.py`, `tests/test_hybrid.py`, `tests/test_taxonomy.py`, `tests/test_rotation.py`, `tests/test_api.py`

## Problem

Auto-routing every support ticket from raw model output pushes misclassified urgent tickets into the wrong queue and hides model uncertainty.

## Requirements

- **AC-001.1** Active categories and severities are defined as data in `src/taxonomy.py`.
- **AC-001.2** `validity_gate` coerces any label outside the taxonomy to `abstain` (`confidence = 0.0`).
- **AC-001.3** `HybridPolicy` cross-checks the deterministic baseline against the classifier output and routes `HIGH_SEVERITY`, `LOW_CONFIDENCE`, `DISAGREEMENT`, and `ABSTENTION` to the human review queue.
- **AC-001.4** OpenAI-compatible HTTP calls rotate across configured candidate models on retryable HTTP failures (`404`, `429`, `5xx`, or model-gone `400`) and abstain if all fail.
- **AC-001.5** Duplicate detection flags similar open tickets via TF-IDF cosine similarity without mutating closed records.
- **AC-001.6** Every submitted ticket and review action appends an immutable audit log entry in storage.
