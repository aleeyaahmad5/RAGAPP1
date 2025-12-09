# RAG System Migration Plan
## ChromaDB → Upstash Vector & Ollama → Groq Cloud

**Document Version:** 1.0  
**Date:** December 9, 2025  
**Author:** Aleeya Ahmad

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Current Architecture Analysis](#current-architecture-analysis)
3. [Target Architecture](#target-architecture)
4. [Architecture Comparison](#architecture-comparison)
5. [Vector Database Migration (ChromaDB → Upstash Vector)](#vector-database-migration-chromadb--upstash-vector)
6. [LLM Migration (Ollama → Groq Cloud)](#llm-migration-ollama--groq-cloud)
7. [Implementation Plan](#implementation-plan)
8. [Code Structure Changes](#code-structure-changes)
9. [Error Handling Strategies](#error-handling-strategies)
10. [Performance Considerations](#performance-considerations)
11. [Cost Analysis](#cost-analysis)
12. [Security Considerations](#security-considerations)
13. [Testing Strategy](#testing-strategy)
14. [Rollback Plan](#rollback-plan)
15. [Migration Checklist](#migration-checklist)

---

## Executive Summary

This document outlines a comprehensive migration plan for transitioning a Python-based RAG (Retrieval-Augmented Generation) system from:

| Component | Current | Target |
|-----------|---------|--------|
| **Vector Database** | ChromaDB (local) | Upstash Vector (cloud) |
| **Embedding Model** | Ollama mxbai-embed-large (local) | Upstash built-in mixedbread-ai/mxbai-embed-large-v1 |
| **LLM** | Ollama llama3.2 (local) | Groq Cloud llama-3.1-8b-instant |

### Key Benefits of Migration

- ✅ **Serverless Architecture** - No local infrastructure to maintain
- ✅ **Simplified Embedding** - Automatic text vectorization (no manual embedding)
- ✅ **Faster Inference** - Groq's LPU technology for ultra-fast LLM responses
- ✅ **Scalability** - Cloud-native services scale automatically
- ✅ **Reduced Complexity** - Fewer moving parts in the system

---

## Current Architecture Analysis

### System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CURRENT ARCHITECTURE (Local)                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐    ┌─────────────────┐    ┌───────────────────┐  │
│  │  foods.json  │───▶│  Ollama Server  │───▶│    ChromaDB       │  │
│  │  (90 items)  │    │  (Embeddings)   │    │  (Local Storage)  │  │
│  └──────────────┘    │  mxbai-embed    │    │  chroma_db/       │  │
│                      └─────────────────┘    └───────────────────┘  │
│                              │                        │             │
│                              │                        │             │
│  ┌──────────────┐            │                        │             │
│  │  User Query  │────────────┼────────────────────────┘             │
│  └──────────────┘            │                                      │
│         │                    ▼                                      │
│         │           ┌─────────────────┐                             │
│         └──────────▶│  Ollama Server  │                             │
│                     │  (LLM Response) │                             │
│                     │  llama3.2       │                             │
│                     └─────────────────┘                             │
│                              │                                      │
│                              ▼                                      │
│                     ┌─────────────────┐                             │
│                     │   RAG Answer    │                             │
│                     └─────────────────┘                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Current Implementation Details

| Aspect | Details |
|--------|---------|
| **Data Source** | `foods.json` - 90 food items with text, region, and type |
| **Vector DB** | ChromaDB PersistentClient at `./chroma_db` |
| **Collection** | `foods` collection |
| **Embedding Model** | Ollama `mxbai-embed-large` |
| **Embedding Endpoint** | `http://localhost:11434/api/embeddings` |
| **LLM Model** | Ollama `llama3.2` |
| **LLM Endpoint** | `http://localhost:11434/api/generate` |
| **Similarity Metric** | Cosine similarity (ChromaDB default) |
| **Top K Results** | 3 documents per query |

### Current Code Flow

```python
# 1. Embedding Generation
def get_embedding(text):
    response = requests.post("http://localhost:11434/api/embeddings", json={
        "model": "mxbai-embed-large",
        "prompt": text
    })
    return response.json()["embedding"]

# 2. Document Indexing (Manual)
emb = get_embedding(enriched_text)
collection.add(
    documents=[item["text"]],
    embeddings=[emb],
    ids=[item["id"]]
)

# 3. Query Processing
q_emb = get_embedding(question)
results = collection.query(query_embeddings=[q_emb], n_results=3)

# 4. LLM Generation
response = requests.post("http://localhost:11434/api/generate", json={
    "model": "llama3.2",
    "prompt": prompt,
    "stream": False
})
```

### Current Dependencies

```
- chromadb (vector storage)
- requests (HTTP client for Ollama)
- json (data loading)
- os (file system operations)
```

---


## Target Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TARGET ARCHITECTURE (Cloud)                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────────┐         ┌────────────────────────────────────┐   │
│  │  foods.json  │────────▶│        Upstash Vector               │   │
│  │  (90 items)  │  Text   │  ┌──────────────────────────────┐  │   │
│  └──────────────┘  Only   │  │  Built-in Embedding Model    │  │   │
│                           │  │  mixedbread-ai/mxbai-embed   │  │   │
│                           │  │  1024 dim, 512 seq length    │  │   │
│                           │  └──────────────────────────────┘  │   │
│                           │              │                      │   │
│                           │              ▼                      │   │
│                           │  ┌──────────────────────────────┐  │   │
│                           │  │    Vector Storage (Cloud)    │  │   │
│                           │  │    Cosine Similarity         │  │   │
│                           │  └──────────────────────────────┘  │   │
│                           └────────────────────────────────────┘   │
│                                          │                          │
│  ┌──────────────┐                        │                          │
│  │  User Query  │────────────────────────┘                          │
│  └──────────────┘                                                   │
│         │                                                           │
│         │              ┌────────────────────────────────────┐      │
│         └─────────────▶│          Groq Cloud API            │      │
│                        │  ┌──────────────────────────────┐  │      │
│                        │  │   llama-3.1-8b-instant       │  │      │
│                        │  │   LPU Inference Engine       │  │      │
│                        │  └──────────────────────────────┘  │      │
│                        └────────────────────────────────────┘      │
│                                          │                          │
│                                          ▼                          │
│                               ┌─────────────────┐                   │
│                               │   RAG Answer    │                   │
│                               └─────────────────┘                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Target Configuration

| Component | Configuration |
|-----------|---------------|
| **Upstash Vector URL** | `https://communal-garfish-93384-gcp-usc1-vector.upstash.io` |
| **Embedding Model** | `mixedbread-ai/mxbai-embed-large-v1` (built-in) |
| **Embedding Dimensions** | 1024 |
| **Max Sequence Length** | 512 tokens |
| **MTEB Score** | 64.68 |
| **Similarity Metric** | Cosine similarity |
| **Groq Model** | `llama-3.1-8b-instant` |
| **Groq Max Tokens** | 1024 |

---


## Architecture Comparison

### Side-by-Side Comparison

| Feature | Current (Local) | Target (Cloud) |
|---------|-----------------|----------------|
| **Vector Storage** | ChromaDB (local SQLite) | Upstash Vector (serverless) |
| **Embedding Generation** | Manual via Ollama API | Automatic (Upstash built-in) |
| **Embedding Model** | mxbai-embed-large | mixedbread-ai/mxbai-embed-large-v1 |
| **Embedding Dimensions** | Variable | 1024 (fixed) |
| **LLM Provider** | Ollama (local) | Groq Cloud |
| **LLM Model** | llama3.2 | llama-3.1-8b-instant |
| **Infrastructure** | Local machine | Cloud-hosted |
| **Scaling** | Limited by hardware | Auto-scaling |
| **Availability** | Depends on local uptime | 99.9% SLA |
| **Latency** | Network + local compute | Network only |
| **Cost** | Electricity + hardware | Usage-based pricing |

### Data Flow Comparison

#### Current Data Flow (7 steps)
```
1. Load food item from JSON
2. Enrich text with metadata
3. Send to Ollama for embedding
4. Receive embedding vector
5. Store embedding + document in ChromaDB
6. Query: Send question to Ollama for embedding
7. Search ChromaDB with query embedding
```

#### Target Data Flow (4 steps)
```
1. Load food item from JSON
2. Enrich text with metadata
3. Send raw text to Upstash (auto-embeds)
4. Query: Send question text to Upstash (auto-embeds + searches)
```

---
## Vector Database Migration (ChromaDB → Upstash Vector)

### Architecture Changes: ChromaDB → Upstash Vector

| Aspect | ChromaDB | Upstash Vector |
|--------|----------|----------------|
| **Storage Type** | Local SQLite | Cloud-hosted |
| **Authentication** | None (local) | REST Token |
| **Infrastructure** | Self-managed | Serverless |
| **Scaling** | Manual | Automatic |
| **Availability** | Local uptime | 99.9% SLA |

### Upstash Vector Client Setup

```python
from upstash_vector import Index
from dotenv import load_dotenv
import os

load_dotenv()

index = Index(
    url=os.getenv("UPSTASH_VECTOR_REST_URL"),
    token=os.getenv("UPSTASH_VECTOR_REST_TOKEN")
)
```

---

### Embedding Strategy: Ollama → Upstash Built-in Embeddings

| Aspect | Before (Ollama) | After (Upstash) |
|--------|-----------------|-----------------|
| **Model** | mxbai-embed-large | mixedbread-ai/mxbai-embed-large-v1 |
| **Location** | Local API call | Built-in (automatic) |
| **Input** | Text → Manual API → Vector | Text → Auto-vectorized |
| **Code Required** | `get_embedding()` function | None (deleted) |
| **Data Format** | Pre-computed embeddings | Raw text |

#### BEFORE: Manual Embedding with Ollama

```python
# REMOVE - This entire function is no longer needed
def get_embedding(text):
    response = requests.post("http://localhost:11434/api/embeddings", json={
        "model": "mxbai-embed-large",
        "prompt": text
    })
    return response.json()["embedding"]

# Manual embedding before storage
emb = get_embedding(enriched_text)
collection.add(documents=[text], embeddings=[emb], ids=[id])
```

#### AFTER: Automatic Embedding with Upstash

```python
# Upstash handles embedding automatically - just send text!
index.upsert(vectors=[{
    "id": item["id"],
    "data": enriched_text,  # Raw text - auto-embedded
    "metadata": {"text": item["text"], "region": region}
}])

# Query with raw text - auto-embedded
results = index.query(data=question, top_k=3)
```

#### Key Benefits

- ✅ **Delete `get_embedding()` function** - No longer needed
- ✅ **Remove Ollama dependency** - No localhost:11434 calls
- ✅ **Simplified upsert** - Send `data` (text) not `embeddings` (vectors)
- ✅ **Simplified query** - Send `data` (text) not `query_embeddings`
- ✅ **Same model quality** - Both use mxbai-embed-large architecture

---


### Migration Steps for Vector Database

#### Step 1: Install Upstash Vector SDK

```bash
pip install upstash-vector
```

#### Step 2: Remove ChromaDB Dependencies

```python
# REMOVE these lines:
import chromadb
chroma_client = chromadb.PersistentClient(path=CHROMA_DIR)
collection = chroma_client.get_or_create_collection(name=COLLECTION_NAME)
```

#### Step 3: Update Upsert Logic

```python
# BEFORE (ChromaDB with manual embeddings):
emb = get_embedding(enriched_text)
collection.add(
    documents=[item["text"]],
    embeddings=[emb],
    ids=[item["id"]]
)

# AFTER (Upstash with auto-embeddings):
index.upsert(
    vectors=[{
        "id": item["id"],
        "data": enriched_text,  # Raw text - Upstash handles embedding
        "metadata": {
            "text": item["text"],
            "region": item.get("region", "Unknown"),
            "type": item.get("type", "Unknown")
        }
    }]
)
```

#### Step 4: Update Query Logic

```python
# BEFORE (ChromaDB):
q_emb = get_embedding(question)
results = collection.query(query_embeddings=[q_emb], n_results=3)
top_docs = results['documents'][0]
top_ids = results['ids'][0]

# AFTER (Upstash):
results = index.query(
    data=question,  # Raw text - Upstash handles embedding
    top_k=3,
    include_metadata=True,
    include_data=True
)
top_docs = [r.metadata["text"] for r in results]
top_ids = [r.id for r in results]
```

### Data Migration Strategy

Since we're moving from local to cloud storage, we need to re-index all documents:

```python
def migrate_data_to_upstash(food_data, index):
    """Migrate all food data to Upstash Vector"""
    vectors = []
    
    for item in food_data:
        # Build enriched text (same as before)
        enriched_text = item["text"]
        if "region" in item:
            enriched_text += f" This food is popular in {item['region']}."
        if "type" in item:
            enriched_text += f" It is a type of {item['type']}."
        
        vectors.append({
            "id": item["id"],
            "data": enriched_text,
            "metadata": {
                "text": item["text"],
                "region": item.get("region", "Unknown"),
                "type": item.get("type", "Unknown")
            }
        })
    
    # Batch upsert for efficiency (Upstash supports up to 1000 per batch)
    batch_size = 100
    for i in range(0, len(vectors), batch_size):
        batch = vectors[i:i + batch_size]
        index.upsert(vectors=batch)
        print(f"✅ Uploaded batch {i//batch_size + 1}")
    
    print(f"🎉 Migration complete! {len(vectors)} documents indexed.")
```

---
