# Merchant-settlement-risk-radar
End-to-end risk intelligence pipeline for Indian payment gateways - data hygiene, EDA, leakage-free ML scoring, Gen-AI dispute triage, and grounded RAG for chargeback and settlement anomalies.
# Merchant Settlement & Chargeback Anomaly Radar

A complete risk intelligence pipeline built for an Indian payment-gateway style dataset.  
It takes raw transaction, merchant, and dispute-note data and turns it into clean tables, exploratory insights, ML risk scores, GenAI dispute triage, and a grounded RAG assistant that analysts can actually use.

---

## What this project does

Payment gateways deal with thousands of transactions every day. A small percentage turn into chargebacks or settlement issues. Finding the risky ones early (and understanding *why*) is hard when the data is messy and the notes are written in a mix of English and Hinglish.

This project walks through the full flow:

1. **Clean and enrich the data** so every transaction has reliable settlement lag, chargeback flags, and merchant-level metrics.
2. **Explore the patterns** - which payment rails, merchants, and lag buckets show elevated chargeback rates.
3. **Score every transaction** with a leakage-free model and map the scores into clear priority tiers (P1 / P2 / P3).
4. **Triage the dispute notes** with a structured GenAI + deterministic fallback pipeline, then generate short analyst briefs for the highest-risk cases.
5. **Answer questions over the dispute corpus** with a grounded RAG layer that cites real note and transaction IDs.

Everything is designed so the outputs can be audited and re-run.

---

## Pipeline overview

| Step | Notebook | Main outputs |
|------|----------|--------------|
| 1. Data hygiene & enrichment | `1_data_prep.ipynb` / `01_chargeback_radar_ingest_clean.ipynb` | `transactions_clean.csv`, `merchants_enriched.csv`, `dispute_notes.csv`, `load_data.sql` |
| 2. EDA & anomaly profiling | `02_chargeback_radar_eda_profiling.ipynb` | `step2_eda_findings.csv`, `step2_merchant_watchlist.csv`, risk diagnostics chart |
| 3. Leakage-free risk scoring | `03_chargeback_radar_ml_scoring.ipynb` | `transactions_scored.csv` (scores + P1/P2/P3 tiers) |
| 4. GenAI triage, case briefs, RAG & audit | `04_merchant_settlement_chargeback_genai.ipynb` | `step4_1_dispute_triage.csv`, `step4_2_case_briefs.csv`, `step4_4_pipeline_audit.csv` |

---

## Key design choices

- **No leakage** - the scoring model never sees post-outcome fields such as final status or chargeback labels that would not be available at decision time.
- **Deterministic risk tiers**  
  - ≥ 0.75 → `P1_IMMEDIATE`  
  - 0.50 – 0.75 → `P2_HIGH`  
  - < 0.50 → `P3_MONITOR`
- **Resilient triage** - tries a structured LLM call; if the API is unavailable or rate-limited, a keyword + rule-based fallback still produces valid categories, severity, language tags, and recommended actions.
- **Grounded RAG** - retrieval uses `all-MiniLM-L6-v2` embeddings and only answers from the indexed dispute + transaction documents (with note_id / txn_id citations).
- **Audit trail** - the final audit file flags mismatches between high ML tiers and low triage severity so a human can review them.

---

## Data snapshot

- ~1,000 transactions across 8 merchants  
- Settlement lag typically 1–11 days  
- Overall chargeback rate around 11–12%  
- 30 dispute notes (mix of English and Hinglish) covering stolen cards, missing OTP/2FA, duplicate debits, non-delivery, delayed refunds, etc.

---

## How to run

1. Place the raw CSVs (or the cleaned Step-1 outputs) in the working directory or a `data/` folder.
2. Run the notebooks in order (Step 1 → 2 → 3 → 4).  
   Each notebook looks for the previous stage’s artifacts and writes the next set of deliverables.
3. Optional: set `GEMINI_API_KEY` if you want the live GenAI path for triage; otherwise the deterministic fallback is used automatically.

Python dependencies are the usual stack: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `pydantic`, `sentence-transformers`, and (optionally) the Google GenAI client.

---

## What the outputs look like

- **Merchant watchlist** ranked by chargeback rate and settlement lag exposure  
- **Scored transactions** with a continuous risk score and an actionable priority tier  
- **Triage table** that turns free-text dispute notes into root cause, severity, language, English summary, and recommended next action  
- **Top-10 case briefs** ready for an analyst queue  
- **Pipeline audit** that confirms row parity, schema validity, and highlights tier-vs-severity mismatches  

---

## Notes

This was built as a course / portfolio project against a defined set of corporate acceptance criteria (data hygiene, anti-leakage scoring, structured GenAI outputs, grounded retrieval, and full reproducibility). The goal was not just to train a model, but to produce a pipeline that a risk or operations team could actually inspect and trust.

If you find issues or want to extend it (more merchants, live streaming, stronger LLM prompts, etc.), feel free to open an issue or PR.
