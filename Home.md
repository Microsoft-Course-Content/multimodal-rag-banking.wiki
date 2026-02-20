
=====================================
📄 PAGE NAME: Home
=====================================

# Welcome to the Multimodal RAG Banking Wiki

Upload financial reports containing text, charts, tables, and graphs — then ask questions and get grounded answers with page-level citations.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Ingestion pipeline, query pipeline, component design |
| [Setup Guide](Setup-Guide) | Local, Docker, Azure App Service deployment |
| [API Reference](API-Reference) | Ingest and query endpoints with examples |
| [Ingestion Pipeline](Ingestion-Pipeline) | PDF cracking, chunking, embedding, indexing |
| [Query Pipeline](Query-Pipeline) | Hybrid search, cross-modal retrieval, generation |
| [Embedding Strategy](Embedding-Strategy) | Text embeddings, image embeddings, cross-modal |
| [Index Schema](Index-Schema) | Azure AI Search index design |
| [Configuration](Configuration) | Environment variables and tuning |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |

## What Makes This RAG Different?

1. **Multimodal**: Charts and graphs are embedded as images — GPT-4o reads them visually
2. **Hybrid Search**: Combines keyword (BM25) + vector (cosine) + semantic ranking
3. **Cross-Modal**: Text queries can retrieve relevant chart images (and vice versa)
4. **Banking-Optimized**: Chunking preserves financial tables intact
5. **Cited Answers**: Every claim references a specific page number


=====================================
📄 PAGE NAME: Architecture
=====================================

# Architecture

## Phase 1: Ingestion (Offline)

```
PDF Upload
    │
    ▼
┌──────────────────────┐
│  Document Cracker    │  ← PyMuPDF extracts:
│  (PyMuPDF)           │     • Text blocks per page
│                      │     • Embedded images (charts, graphs)
│                      │     • Tables (spatial analysis)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Semantic Chunker    │  ← Smart chunking:
│                      │     • Respects section boundaries
│                      │     • Keeps tables intact (never splits)
│                      │     • ~500 tokens per chunk with overlap
└──────────┬───────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌──────────┐ ┌──────────────┐
│ Text     │ │ Image        │
│ Embedder │ │ Embedder     │
│ ada-002  │ │ Florence     │
│ 1536-dim │ │ 1024-dim     │
└────┬─────┘ └──────┬───────┘
     │               │
     ▼               ▼
┌──────────────────────────────┐
│  Azure AI Search Index       │
│  • text_vector (1536-dim)    │
│  • image_vector (1024-dim)   │
│  • content (text)            │
│  • metadata (page, source)   │
└──────────────────────────────┘
```

## Phase 2: Query (Online)

```
User Question
    │
    ▼
┌──────────────────────┐
│  Text Embedding      │  ← Embed query with ada-002
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Hybrid Retriever    │  ← Three search modes:
│                      │     1. Keyword (BM25)
│                      │     2. Vector (text_vector)
│                      │     3. Cross-modal (query → image_vector)
│                      │  ← Deduplicate + rerank
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  GPT-4o Generator    │  ← Receives text chunks + chart images
│  (Multimodal)        │  ← Generates grounded answer with citations
└──────────────────────┘
```

## Component Map

| Component | File | Azure Service |
|-----------|------|---------------|
| Document Cracker | `services/document_cracker.py` | — (PyMuPDF) |
| Semantic Chunker | `services/chunker.py` | — (Python) |
| Text Embedder | `services/text_embedder.py` | Azure OpenAI (ada-002) |
| Image Embedder | `services/image_embedder.py` | Azure AI Vision (Florence) |
| Index Manager | `services/index_manager.py` | Azure AI Search |
| Hybrid Retriever | `services/retriever.py` | Azure AI Search |
| Multimodal Generator | `services/generator.py` | Azure OpenAI (GPT-4o) |
| Blob Storage | `services/blob_storage.py` | Azure Blob Storage |
| Pipeline Orchestrator | `services/rag_pipeline.py` | — (coordinates all) |


=====================================
📄 PAGE NAME: Setup-Guide
=====================================

# Setup Guide

## Prerequisites

- Python 3.10+
- Azure OpenAI (GPT-4o + text-embedding-ada-002 deployed)
- Azure AI Search (Basic tier or higher for vector search)
- Azure AI Vision (for Florence image embeddings)
- Azure Blob Storage (optional)

## Local Development

```bash
git clone https://github.com/Microsoft-Course-Content/multimodal-rag-banking.git
cd multimodal-rag-banking
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn src.main:app --reload --port 8001
```

Open `http://localhost:8001` for Web UI.

## Azure Deployment

```bash
az group create --name rg-rag-banking --location uaenorth
az appservice plan create --name plan-rag --resource-group rg-rag-banking --sku B1 --is-linux
az webapp create --name rag-banking-app --resource-group rg-rag-banking \
  --plan plan-rag --runtime "PYTHON:3.11"

az webapp config appsettings set --name rag-banking-app --resource-group rg-rag-banking --settings \
  AZURE_OPENAI_ENDPOINT="..." AZURE_OPENAI_API_KEY="..." \
  AZURE_SEARCH_ENDPOINT="..." AZURE_SEARCH_API_KEY="..." \
  AZURE_VISION_ENDPOINT="..." AZURE_VISION_API_KEY="..."

zip -r deploy.zip . -x "venv/*" "__pycache__/*" ".env"
az webapp deploy --name rag-banking-app --resource-group rg-rag-banking --src-path deploy.zip --type zip
az webapp config set --name rag-banking-app --resource-group rg-rag-banking \
  --startup-file "uvicorn src.main:app --host 0.0.0.0 --port 8000"
```


=====================================
📄 PAGE NAME: API-Reference
=====================================

# API Reference

## POST /api/v1/ingest

Upload and ingest a PDF into the RAG index.

```bash
curl -X POST "http://localhost:8001/api/v1/ingest" \
  -F "file=@annual_report_2024.pdf"
```

**Response:**
```json
{
  "filename": "annual_report_2024.pdf",
  "pages_processed": 42,
  "text_chunks": 128,
  "images_indexed": 15,
  "total_documents_indexed": 143,
  "processing_time_seconds": 18.4
}
```

## POST /api/v1/query

Ask a question over ingested documents.

```bash
curl -X POST "http://localhost:8001/api/v1/query" \
  -H "Content-Type: application/json" \
  -d '{"query": "What was the capital adequacy ratio?", "top_k": 5}'
```

**Response:**
```json
{
  "answer": "The capital adequacy ratio was 17.8% as of Q3 2024 [Page 15], well above the regulatory minimum of 13%.",
  "citations": [
    {"page": 15, "source": "annual_report_2024.pdf", "chunk_type": "text"},
    {"page": 15, "source": "annual_report_2024.pdf", "chunk_type": "image"}
  ],
  "chunks_used": 4,
  "images_used": 1,
  "processing_time_seconds": 3.2
}
```

## GET /api/v1/health

Health and readiness check.


=====================================
📄 PAGE NAME: Ingestion-Pipeline
=====================================

# Ingestion Pipeline

## Step 1: Document Cracking

**File:** `src/services/document_cracker.py`

Uses PyMuPDF (fitz) to extract structured content from PDFs:
- **Text blocks**: Extracted per page with position metadata
- **Images**: Filtered by minimum size (100×100px) to skip icons
- **Tables**: Detected via spatial analysis of text block alignment

### Why PyMuPDF?
10× faster than pdfplumber. Direct access to embedded images without rasterization.

## Step 2: Semantic Chunking

**File:** `src/services/chunker.py`

- **Section boundary detection**: Regex for banking headers ("Financial Highlights", "Risk Management")
- **Table preservation**: Tables are NEVER split — they become standalone chunks
- **Overlap**: 50-token overlap between consecutive chunks

| Parameter | Default |
|-----------|---------|
| `max_chunk_size` | 500 tokens |
| `overlap_size` | 50 tokens |
| `min_chunk_size` | 50 tokens |

## Step 3: Dual Embedding

| Model | Dimensions | Input |
|-------|-----------|-------|
| text-embedding-ada-002 | 1536 | Text chunks |
| Florence vectorize-image | 1024 | Chart/graph images |

## Step 4: Indexing

Documents uploaded to Azure AI Search with:
- `text_vector` (1536-dim) — text similarity
- `image_vector` (1024-dim) — image similarity
- `content` — raw text for keyword search
- `metadata` — page number, source, chunk type


=====================================
📄 PAGE NAME: Query-Pipeline
=====================================

# Query Pipeline

## Hybrid Search Strategy

### 1. Keyword Search (BM25)
Full-text search on `content` field. Best for exact terms, account numbers.

### 2. Vector Search (Text → Text)
Query embedded with ada-002 → searches `text_vector`. Best for semantic similarity.

### 3. Cross-Modal Search (Text → Image)
Query embedded with Florence text vectorizer → searches `image_vector`. Best for "show me the revenue chart".

### Result Fusion
- Deduplicate across all three methods
- Filter by similarity threshold (default: 0.7)
- Rerank by combined relevance
- Return top-K (default: 5)

## Multimodal Generation

GPT-4o receives:
```
[System: Financial analyst. Answer based ONLY on provided context.]

[Text Context]
Chunk 1 (Page 4): "Revenue grew 12.3% to AED 8.2B..."
Chunk 2 (Page 8): "Net interest margin improved to 3.2%..."

[Image Context]
[base64 chart image from Page 6]

[User Question]
What was the revenue growth trend?
```

GPT-4o reads text + visually interprets charts + generates cited answer.


=====================================
📄 PAGE NAME: Embedding-Strategy
=====================================

# Embedding Strategy

## Dual Vector Space

| Model | Dimensions | Input | Use Case |
|-------|-----------|-------|----------|
| text-embedding-ada-002 | 1536 | Text chunks | Text → text similarity |
| Florence vectorize-image | 1024 | Chart images | Image → image similarity |
| Florence vectorize-text | 1024 | Text queries | Text → image cross-modal |

## Cross-Modal Search (Key Innovation)

Florence supports both `vectorize-image` and `vectorize-text` in the **same 1024-dim space**.

This means:
- Text query "revenue growth chart" → Florence text vector
- Chart image of revenue → Florence image vector
- These vectors are **comparable** via cosine similarity

A text query finds relevant chart images without any text description of the chart.


=====================================
📄 PAGE NAME: Index-Schema
=====================================

# Azure AI Search Index Schema

## Index: `banking-rag-index`

| Field | Type | Searchable | Filterable | Vector |
|-------|------|-----------|-----------|--------|
| `id` | String | — | Yes | — |
| `content` | String | Yes (full-text) | — | — |
| `text_vector` | Collection(Single) | — | — | 1536-dim, HNSW |
| `image_vector` | Collection(Single) | — | — | 1024-dim, HNSW |
| `metadata_source` | String | — | Yes | — |
| `metadata_page` | Int32 | — | Yes | — |
| `metadata_chunk_type` | String | — | Yes | — |
| `metadata_has_image` | Boolean | — | Yes | — |
| `image_base64` | String | — | — | — |

## HNSW Configuration

```json
{
  "m": 4,
  "efConstruction": 400,
  "efSearch": 500,
  "metric": "cosine"
}
```

Semantic ranking enabled on `content` field for additional relevance boosting.


=====================================
📄 PAGE NAME: Configuration
=====================================

# Configuration

## Required

| Variable | Service |
|----------|---------|
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | GPT-4o deployment |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | ada-002 deployment |
| `AZURE_SEARCH_ENDPOINT` | Azure AI Search |
| `AZURE_SEARCH_API_KEY` | Azure AI Search |
| `AZURE_SEARCH_INDEX_NAME` | Index name (default: `banking-rag-index`) |
| `AZURE_VISION_ENDPOINT` | Azure AI Vision |
| `AZURE_VISION_API_KEY` | Azure AI Vision |

## Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `AZURE_STORAGE_CONNECTION_STRING` | — | Blob storage for PDFs |
| `CHUNK_SIZE` | `500` | Max tokens per chunk |
| `CHUNK_OVERLAP` | `50` | Token overlap |
| `TOP_K` | `5` | Default retrieval count |
| `SIMILARITY_THRESHOLD` | `0.7` | Minimum similarity |


=====================================
📄 PAGE NAME: Troubleshooting
=====================================

# Troubleshooting

### "Index creation failed"
Azure AI Search must be **Basic tier or higher** for vector search. Free tier does NOT support vector fields.

### "Image embedding failed"
Azure AI Vision Florence endpoint requires specific API version. Ensure endpoint ends with `/` and API version is `2024-02-01`.

### "No relevant results found"
- Check if documents were actually ingested (look for chunk count in response)
- Lower `SIMILARITY_THRESHOLD` to 0.5
- Rephrase query

### "Answer doesn't cite sources"
Ensure GPT-4o deployment is working. The generator prompt explicitly requests citations.

### Large PDF ingestion timeout
PDFs over 100 pages may take 2-5 minutes. For production, consider async processing with Azure Queue + Functions.
