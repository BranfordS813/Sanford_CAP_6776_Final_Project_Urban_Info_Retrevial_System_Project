# CAP 6776: Geospatial & Academic Information Retrieval for Sustainable Urbanism

This repository contains the analysis codebase, mapping scripts, project walkthrough, and final report for an Information Retrieval System (IRS) designed to support evidence-based urban planning. 

The project addresses car-dependency and urban sprawl by bridging traditional document retrieval for urban planning literature with spatial graph visualization and Isochrone analysis.

---

## 📌 Project Overview

Urban planning towards human-centric, walkable environments ("15/20-Minute Cities", Active Mobility, TOD) requires synthesizing both scholarly research and real-world spatial infrastructure. This repository implements a two-fold approach:

1. **Scholarly Paper IRS:** A hybrid document retrieval pipeline comparing BM25 keyword search, Dense Retrieval (Sentence Embeddings + FAISS), and Retrieval-Augmented Generation (RAG via Groq) using expanded PDF full-text data from open academic APIs.
2. **Geospatial Mapping Module:** Graph-based spatial data processing utilizing OpenStreetMap to retrieve, plot, and compare street network topologies and temporal Isochrones across different transit modes (Driving, Cycling, Walking).

---

## 📂 Repository Contents

* `Sanford_Mapping_Module.ipynb`: Primary Jupyter notebook covering geospatial data retrieval, OSMnx/NetworkX graph extraction, and interactive Folium visualizations.
* `Sanford_Project_Paper.pdf`: Complete academic report detailing urban planning background, system architecture, performance metrics (P@10, MAP, nDCG@10), and results.
* `6776_Project.mm`: Project mindmap and execution workflow diagram detailing the overall project structure.
* **Project Walkthrough:** A step-by-step walkthrough detailing how to run and navigate the codebase.

---

## 🚀 Key Features

* **Multimodal Spatial Mapping:** Plotting modal paths (drive, walk, bike) overlaid with satellite imagery.
* **Isochrone Retrieval (IR):** Generating polygon boundary maps representing temporal travel ranges for urban walkability analysis.
* **Rich Text Augmented Retrieval:** Integrating full-text PDF extractions into document abstracts to improve BM25 ranking precision and reduce hallucination in RAG pipelines.

---

## 🛠️ Implementation Status

* **Completed:**
  * Core geospatial mapping functions using OSMnx, NetworkX, and Folium.
  * BM25, Dense Semantic Search (FAISS), and Groq LLM-driven RAG pipelines.
  * Evaluation benchmarks (Precision@10, MAP, nDCG@10) across tuned vs. default parameters.

* **Ongoing & Future Work:**
  * **Road Categorization:** Automated categorization of street infrastructure into *street*, *road*, or *stroad* based on walkability metrics.
  * **Corpus Scaling:** Expanding text-crawling pipelines to ingest full-length PDFs beyond the initial 5,000-word window.
  * **Unified Interface:** Consolidating the backend analytics pipeline into a standalone web application.

---

## 🧰 Dependencies & Requirements

To run the notebook locally, install the required python packages:

```bash
pip install osmnx networkx folium matplotlib pandas numpy sentence-transformers faiss-cpu groq
