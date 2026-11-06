# Architecture (proposal baseline)

```text
User upload + claim
       |
Streamlit dashboard (preview / crop / OCR correction)
       |
Python processing services
       |------------------------------|
Image processing                 OCR + NLP
(SHA-256, pHash, CLIP)          (caption, place, date)
       |------------------------------|
       |
Hybrid candidate retrieval (SQL + pgvector)
       |
PostgreSQL provenance layer (images, sources, metadata assertions)
       |
Geo-temporal alignment (place, date intervals, conflicts)
       |
Explainable result + evidence links
```

**Separate ingestion path:** Wikimedia/reference ingestion -> licensing and source attribution -> image/metadata assertions in PostgreSQL.

Proposed entities: screenshots, claims, images, sources, metadata_assertions, events, image_events, verification_results, result_evidence.

**Design principle:** never silently replace source assertions with inferred fields; preserve lineage and conflicts.

Status: architecture is proposed. Add an implemented schema diagram and code references when available.
