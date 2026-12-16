# Constitution

1. **Taxonomy-as-data.** Labels live in `src/taxonomy.py` (or external taxonomy config). Adding a category requires zero model retraining.
2. **Closed-world validity gate.** Output labels not present in the active taxonomy are coerced to `abstain` with zero confidence.
3. **Human review on uncertainty or risk.** High-severity, low-confidence, baseline-vs-model disagreement, and abstention cases never auto-route.
4. **Append-only audit trail.** Every triage decision and human override is recorded with timestamps and rationale.
5. **Keyless fallback.** Tests and local demos run offline with the deterministic lexical backend; provider outages degrade cleanly to abstention.
