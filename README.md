# Multimodal RAG Evidence Orchestrator

Document-heavy teams need multimodal retrieval that orchestrates evidence across formats before a decision is made.

Inspired by [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/multimodal-rag-evidence-orchestrator/`
