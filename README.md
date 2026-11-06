# GeoTemporal

**An Intelligent Provenance-Aware Data Management System for Screenshot-Based Image Context Verification**

**Project:** CO3554 — Data Management Project, Faculty of Engineering, University of Sri Jayewardenepura  
**Student:** W.U.S.D. Bandara (23/ENG/019)  
**Status:** Proposal-stage repository; implementation is planned and not yet provided in this starter package.

## Overview

GeoTemporal is a proposed web application for examining whether a photograph is being presented with a potentially misleading claim about its **location** or **date**. Users will upload a photograph or a screenshot containing one photograph and a caption, review or correct the extracted image region and text, and inspect matching reference evidence and its original sources.

The project emphasizes **data management**: ingesting and normalizing source records, preserving provenance and conflicting assertions, designing an indexed PostgreSQL evidence repository, and retrieving traceable evidence. OCR, NLP, image processing and pretrained visual representations are supporting tools. The system is intended to support human review, **not** issue unqualified real/fake judgments.

## Planned user workflow

1. **Upload** a JPG, PNG or WebP image/screenshot and provide a contextual claim.
2. **Prepare and review** the embedded photograph crop and OCR-extracted caption; correct errors manually.
3. **Extract features** using image fingerprints (SHA-256/pHash), pretrained CLIP embeddings, and location/date parsing.
4. **Retrieve evidence** from a curated reference collection using SQL metadata filters and visual similarity candidates.
5. **Compare context** using place hierarchy, date type/precision/intervals, and source-attributed assertions.
6. **Explain the result** with references, supporting or contradictory evidence, and uncertainty (e.g., supported, possible location/time mismatch, or insufficient evidence).

A missing match or similar-looking photograph alone is not proof that a claim is false.

## Scope and planned milestones

| Stage | Intended output |
| --- | --- |
| Semester 6: requirements and dataset | Requirements, data-source and license records |
| Semester 6: database foundation | Architecture, normalized PostgreSQL schema, ingestion and seed records |
| Semester 6: initial prototype | Screenshot upload, crop, OCR correction, stored case records |
| Semester 7: matching and parsing | pHash/CLIP, NLP, metadata/visual/hybrid retrieval |
| Semester 7: alignment | Location and date consistency checks, conflict/uncertainty handling |
| Semester 7: delivery | Evidence report UI, tests, sample data, demo and reproducible setup |

These are **planned** outputs, not claims that the features already exist.

## Proposed technology stack

| Layer | Planned technology |
| --- | --- |
| Interface | Streamlit |
| Application logic | Python; FastAPI only if needed |
| Data storage / search | PostgreSQL with pgvector |
| Image processing | Pillow, OpenCV, imagehash |
| OCR | EasyOCR **or** PaddleOCR (to be selected) |
| Text and date parsing | spaCy, dateparser, explicit rules |
| Image representation | Pretrained CLIP |
| Testing | pytest, PostgreSQL EXPLAIN / EXPLAIN ANALYZE |

## Dataset and provenance

The proposal targets approximately **80–150 well-documented reference images**, primarily from Wikimedia Commons, subject to availability, rights, and metadata quality. Each reference record should retain source URL, author, license, retrieval timestamp, raw metadata and validated assertions. Development and evaluation screenshots will include correct and deliberately altered date/location claims, with source-image-disjoint evaluation splits.

Only redistributable samples will be committed. Any external dataset locations and updates must be recorded in [`docs/external-assets.md`](docs/external-assets.md), with lecturer notification when required. A sample dataset sufficient for end-to-end demonstration must be included by the mid-term and final evaluations.

## Repository layout

```text
GeoTemporal/
├── README.md
├── .gitignore
├── .env.example
├── requirements.txt
├── docs/
│   ├── proposal/
│   ├── architecture.md
│   ├── requirements.md
│   ├── implementation-progress.md
│   ├── external-assets.md
│   ├── ai-usage-log.md
│   └── setup-guide.md
├── src/                 # Add modules as implementation starts
├── data/                # Licensed sample data and manifests
├── tests/               # Automated tests
├── demos/               # Screenshots / demo recordings
└── scripts/             # Dataset and database setup utilities
```

## Setup and installation

**Current state:** This initial repository package contains documentation, not a runnable application. The installation steps below are deliberately placeholders and **must be replaced and verified before the mid-term evaluation**.

Planned reproducible setup:

1. Install a documented compatible version of Python and PostgreSQL, with the pgvector extension.
2. Clone this repository.
3. Create a Python virtual environment and install pinned dependencies from `requirements.txt` once added.
4. Copy `.env.example` to `.env` and configure a local database (never commit `.env`).
5. Initialize the database schema, load the committed sample dataset and any required cached model assets using documented scripts.
6. Start the Streamlit application using the verified command published here when `src/app.py` exists.
7. Run automated tests and follow an included example screenshot-to-report case.

See [`docs/setup-guide.md`](docs/setup-guide.md) for the evaluator handover checklist. **Do not assume the application runs yet.**

## Documentation

- [Submitted proposal and presentation](docs/proposal/)
- [Requirements](docs/requirements.md)
- [Architecture](docs/architecture.md)
- [Implementation progress](docs/implementation-progress.md)
- [Setup / handover](docs/setup-guide.md)
- [External assets register](docs/external-assets.md)
- [AI usage disclosure log](docs/ai-usage-log.md)

## Limitations and responsible use

- Only a **curated reference collection** is in scope, not comprehensive real-time internet-wide fact-checking.
- A photograph's upload/publication date is **not** automatically its capture or event date.
- Source metadata can be incomplete or contradictory; the system must preserve uncertainty.
- Screenshot text and model similarity scores are not independently verified evidence.
- Image licensing, attribution and user privacy must be respected.

## Academic evaluation

This repository is intended to provide a continuous record of meaningful development commits, complete code and sample data, demo evidence, and instructions enabling evaluators to run the implemented project independently. For private repositories, the module coordinator and all instructors must have collaborator access. The repository URL must also be submitted through the compulsory module Google Form.

## References

- [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)
- [MediaWiki API: Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo)
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [pgvector](https://github.com/pgvector/pgvector)
- [NewsCLIPpings](https://github.com/g-luo/news_clippings)
- [COVE (NAACL 2025)](https://aclanthology.org/2025.naacl-long.102/)
