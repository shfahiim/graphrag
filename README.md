# GraphRAG — RAG + Knowledge Graphs

A curated reference on **GraphRAG** (Graph-based Retrieval-Augmented Generation): how knowledge graphs, vector search, and LLM orchestration combine to improve reasoning over connected, private, and multi-document corpora.

This repository collects foundational papers, vendor research, and a deep-dive report on production GraphRAG systems as they stand in 2025–2026.

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for detailed Mermaid diagrams of indexing pipelines, query modes, deployment patterns, and component stacks.

---

## What is GraphRAG?

GraphRAG extends standard RAG by building a **knowledge graph** from your documents and using that graph—along with community summaries and vector embeddings—to retrieve richer, more explainable context at query time.

Instead of retrieving isolated text chunks by semantic similarity alone, GraphRAG can:

- **Traverse relationships** between entities across documents
- **Summarize themes** at corpus or community level (global search)
- **Answer entity-specific questions** by combining graph neighborhoods with source text (local search)
- **Provide provenance** through auditable relation structures

Microsoft Research popularized the canonical pattern: **extract entities and relations → detect communities → summarize communities → combine graph and vector retrieval**. Since then, the ecosystem has expanded to include managed cloud offerings (AWS Bedrock + Neptune), graph-native platforms (Neo4j, Memgraph), and lighter open-source alternatives (LightRAG, HippoRAG, Fast-GraphRAG).

---

## When GraphRAG Makes Sense

GraphRAG is **not** a drop-in replacement for every RAG use case. Recent benchmarks suggest a practical rule of thumb:


| Scenario                                                            | Better fit                           |
| ------------------------------------------------------------------- | ------------------------------------ |
| Simple fact lookup ("find one relevant paragraph")                  | **Baseline RAG** with good reranking |
| Multi-hop reasoning ("how do these facts relate?")                  | **GraphRAG**                         |
| Cross-document synthesis and holistic summarization                 | **GraphRAG**                         |
| Entity-centric exploration and explainable navigation               | **GraphRAG**                         |
| Large, noisy corpora where graph methods stay stable as scale grows | **GraphRAG**                         |


The hard problem is usually **relations**, not just **similarity**. If your application only needs semantic search over documents, start with strong baseline RAG and add graph layers selectively.

---

## Production Architecture (High Level)

Most production GraphRAG stacks follow a pipeline with two broad deployment patterns:

**Dual-store** — a specialized vector database paired with a graph database (e.g., Pinecone + Neo4j). Best-of-breed at each layer, but requires explicit sync and consistency management.

**Converged** — one platform with both vector and graph capabilities (e.g., Neo4j with vector indexes, Amazon Neptune Analytics). Simpler operations, potentially less specialized at either extreme.

```
Source systems (PDFs, SaaS, DBs, streams)
        │
        ▼
Ingestion & parsing (chunking, OCR, metadata)
        │
        ├──► Graph extraction (entities, relations, claims)
        │         │
        │         ▼
        │    Graph store + community detection & summaries
        │
        └──► Embedding pipeline (chunks, entities, summaries)
                  │
                  ▼
             Vector store (dense / hybrid indexes)
                  │
                  ▼
        Query planner ──► Reranking & context assembly ──► LLM
                  │
                  └── Tracing, evals, caches, policy checks
```

Key production bottlenecks to plan for upfront:

- **Indexing cost** and graph extraction quality (often the biggest quality lever)
- **Graph freshness** — keeping graph and vector stores in sync via CDC or batch refresh
- **Query-time latency** — graph traversal, community map-reduce, and LLM orchestration add overhead
- **Tenant isolation and ACLs** across graph, vector, and LLM layers
- **Observability** — OpenTelemetry tracing and LLM-specific evals (Ragas, TruLens, Promptfoo)

---

## Technology Landscape

### Open-source / reference implementations


| Project                                                                     | Focus                                                              |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Microsoft GraphRAG](https://github.com/microsoft/graphrag)                 | Foundational reference: graph extraction + community summarization |
| [Neo4j GraphRAG for Python](https://github.com/neo4j/neo4j-graphrag-python) | Graph-native retrieval with Cypher and vector indexes              |
| [LightRAG](https://github.com/HKUDS/LightRAG)                               | Lighter alternative with server/Web UI and Ollama support          |
| [HippoRAG 2](https://github.com/OSU-NLP-Group/HippoRAG)                     | Memory-oriented retrieval using Personalized PageRank              |
| [Fast-GraphRAG](https://github.com/circlemind-ai/fast-graphrag)             | Agent-driven retrieval workflows                                   |


### Vector stores (dual-store side)

Pinecone, Weaviate, Qdrant, Milvus/Zilliz, pgvector — typically store embeddings for text chunks, entity descriptions, and community reports.

### Graph databases (reasoning side)

Neo4j, Amazon Neptune, TigerGraph, JanusGraph, Memgraph — expand entities, run path queries, enforce schema logic, and expose explainable relations.

### Orchestration

LangGraph, LlamaIndex Workflows, Haystack, DSPy — route queries between vector-only, local graph, global community, and hybrid retrieval plans.

---

## Common Use Cases

- Enterprise knowledge assistants and internal copilots
- Customer support with entity-aware context
- Compliance, investigation, and audit workflows
- Cybersecurity analysis over connected events
- Life sciences and medical research assistants
- Customer-360 and recommendation systems where relationships matter

---

## Deep Research Report

The `[gpt-deepresearch/](gpt-deepresearch/)` directory contains a comprehensive report:

**[Production GraphRAG Technologies in 2026](gpt-deepresearch/GPT-5.5H-Production%20GraphRAG%20Technologies%20in%202026.pdf)**

Topics covered include:

- Executive summary and production architecture patterns
- Component-by-component trade-offs (ingestion, extraction, embeddings, retrieval, orchestration)
- Vector DB and graph DB comparisons (Pinecone, Weaviate, Qdrant, Neo4j, Neptune, and others)
- Deployment modes: managed cloud, self-managed Kubernetes, on-prem regulated, hybrid
- Performance, security (including graph-specific poisoning risks), and governance
- Practical recommendations by team profile (cloud-first, existing graph estate, regulated, SQL-first)

---

## Quick Recommendations


| Your situation                                         | Suggested starting point                                                               |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Cloud-first, no existing graph platform                | Strong baseline RAG first; add GraphRAG for entity-heavy or corpus-level questions     |
| Existing knowledge graph or explainability requirement | Graph-native stack (Neo4j, Neptune, Memgraph) with vector search as a supporting layer |
| Regulated / on-prem environment                        | Open-weight LLMs (vLLM, NIM), self-managed stores, schema-guided extraction, lineage   |
| SQL-first org, minimal new infra                       | pgvector or managed vector DB; add a graph engine only when relations become critical  |


---

## Readings - Following the given order is suggested

1.[Introducing Knowledge Graphs - Google Search](https://blog.google/products-and-platforms/products/search/introducing-knowledge-graph-things-not)

2.[GraphRAG - Microsoft](https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data)

3.[RAG with Knowledge Graphs for customer service question answering](https://arxiv.org/pdf/2404.17723)

4.[RAG with graphs - Meta Research](https://arxiv.org/pdf/2501.00309)

5.[A GraphRAG Approach to Query-Focused Summarization - Microsoft](https://arxiv.org/pdf/2404.16130)