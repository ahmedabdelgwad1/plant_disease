---
title: Plant Disease API
emoji: 🌿
colorFrom: green
colorTo: blue
sdk: docker
pinned: false
---

# Plant Disease Diagnosis Assistant

Bilingual (Arabic/English) plant health assistant: upload a leaf photo and describe the problem, and get a diagnosis with treatment guidance grounded in a curated knowledge base for five crops.

**Live demo:** https://ahmedabdelgwad1.github.io/plant_disease/

## What it does
- Covers apple, potato, rice, tomato and wheat, each with its own disease knowledge base (`data_*.json`).
- Reads the leaf image with a vision model, retrieves matching disease entries, cross-checks the species with the PlantNet API, verifies the answer, then writes a bilingual reply.
- Chat and crop selection in Streamlit; the same pipeline is exposed as a FastAPI service.

## Architecture
A LangGraph pipeline of six agents:
```
vision -> retriever -> evidence -> plantnet -> verify -> response
```
- `vision_agent` reads the uploaded image with a Groq vision model.
- `retriever_agent` searches ChromaDB, built from the crop JSON files with `BAAI/bge-base-en-v1.5` embeddings (MMR retrieval).
- `evidence_agent` and `plantnet_agent` add supporting evidence and species identification.
- `verify_agent` checks the diagnosis before `response_agent` writes the answer in the user's language.

## How to run
```bash
pip install -r requirements.txt
cp .env.example .env    # GROQ_API_KEY required; TAVILY_API_KEY and PLANTNET_API_KEY optional
python -c "from infrastructure.create_db import create_database; create_database()"
streamlit run app.py
```
API: `uvicorn api:app --reload`, with routes for health, crop list, chat and image analysis. `Dockerfile` deploys the API to Hugging Face Spaces. See `INTEGRATION_GUIDE.md` for wiring the frontend to the API.

## Tech stack
Python, LangGraph, LangChain, Groq, ChromaDB, sentence-transformers, PlantNet API, Streamlit, FastAPI, Docker.
