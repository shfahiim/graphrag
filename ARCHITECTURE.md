# GraphRAG Architecture Diagrams

Visual reference for the main components, data flows, and deployment patterns in production GraphRAG systems. Companion to the [README](README.md) and the [deep research report](gpt-deepresearch/GPT-5.5H-Production%20GraphRAG%20Technologies%20in%202026.pdf).

---

## 1. Baseline RAG vs GraphRAG

```mermaid
flowchart LR
    subgraph baselineRAG ["Baseline RAG"]
        direction TB
        Q1[User Query] --> E1[Embed Query]
        E1 --> VS1[Vector Search]
        VS1 --> C1[Top-K Chunks]
        C1 --> L1[LLM Answer]
    end

    subgraph graphRAG ["GraphRAG"]
        direction TB
        Q2[User Query] --> P2[Query Planner]
        P2 --> VS2[Vector Search]
        P2 --> GS2[Graph Search]
        VS2 --> M2[Merge Context]
        GS2 --> M2
        M2 --> L2[LLM Answer with Citations]
    end
```

**Takeaway:** Baseline RAG retrieves by similarity alone. GraphRAG adds structured graph traversal, community summaries, and hybrid retrieval for multi-hop and corpus-level questions.

---

## 2. End-to-End Production Pipeline

The canonical offline indexing + online query split used across Microsoft GraphRAG, Neo4j GraphRAG, and most managed offerings.

```mermaid
flowchart TB
    subgraph sources ["Source Systems"]
        PDF[PDFs and Docs]
        SaaS[SaaS Apps]
        DB[Databases]
        Stream[Event Streams]
    end

    subgraph indexing ["Indexing Pipeline — Offline / Batch"]
        Ingest[Ingestion and Parsing]
        Norm[Normalization and Metadata]
        Extract[Graph Extraction]
        Embed[Embedding Pipeline]
        GraphStore[(Graph Store)]
        VectorStore[(Vector Store)]
        Community[Community Detection and Summaries]

        Ingest --> Norm
        Norm --> Extract
        Norm --> Embed
        Extract --> GraphStore
        Extract --> Community
        Community --> GraphStore
        Embed --> VectorStore
        Community --> Embed
    end

    subgraph query ["Query Pipeline — Online"]
        UserQ[User Query]
        Planner[Query Planner]
        VecRet[Vector Retriever]
        GraphRet[Graph Retriever]
        Rerank[Reranking]
        Context[Context Assembly]
        LLM[LLM Orchestration]
        Answer[Answer with Evidence]

        UserQ --> Planner
        Planner --> VecRet
        Planner --> GraphRet
        VecRet --> VectorStore
        GraphRet --> GraphStore
        VecRet --> Rerank
        GraphRet --> Rerank
        Rerank --> Context
        Context --> LLM
        LLM --> Answer
    end

    subgraph ops ["Operations Layer"]
        Trace[OpenTelemetry Tracing]
        Eval[Evals — Ragas / TruLens]
        Cache[Prompt and Retrieval Caches]
        ACL[Tenant ACLs and Policy]
    end

    PDF --> Ingest
    SaaS --> Ingest
    DB --> Ingest
    Stream --> Ingest

    LLM -.-> Trace
    LLM -.-> Eval
    LLM -.-> Cache
    Planner -.-> ACL
```

---

## 3. Indexing Pipeline — Component Detail

What happens between raw documents and query-ready indexes.

```mermaid
flowchart LR
    subgraph ingestLayer ["Ingestion Layer"]
        Conn[Connectors — Airbyte / Kafka / CDC]
        Parse[Parsing — Docling / Tika / LlamaParse]
        Chunk[Chunking and Structure]
    end

    subgraph enrichLayer ["Enrichment Layer"]
        Meta[IDs / Provenance / ACLs / Timestamps]
        IE[Entity and Relation Extraction]
        Claims[Optional Claim Extraction]
    end

    subgraph graphLayer ["Graph Layer"]
        PG[(Property Graph or RDF)]
        GDS[Community Detection — GDS / Leiden]
        Summaries[Community Summaries via LLM]
    end

    subgraph vectorLayer ["Vector Layer"]
        EmbModel[Embedding Model]
        ChunksEmb[Chunk Embeddings]
        EntityEmb[Entity Description Embeddings]
        CommEmb[Community Report Embeddings]
        ANN[(ANN / Hybrid Vector Index)]
    end

    Conn --> Parse --> Chunk --> Meta
    Meta --> IE
    Meta --> EmbModel
    IE --> Claims
    IE --> PG
    PG --> GDS --> Summaries
    Summaries --> PG
    Summaries --> EmbModel
    IE --> EmbModel
    EmbModel --> ChunksEmb
    EmbModel --> EntityEmb
    EmbModel --> CommEmb
    ChunksEmb --> ANN
    EntityEmb --> ANN
    CommEmb --> ANN
```

---

## 4. Microsoft GraphRAG Indexing Pattern

The reference pattern: extract a graph, cluster it into communities, and summarize at multiple granularities.

```mermaid
flowchart TB
    Corpus[Private Document Corpus]
    Corpus --> TU[Text Units — Chunks]
    TU --> LLMExtract[LLM Graph Extraction]
    LLMExtract --> Entities[Entities]
    LLMExtract --> Relations[Relationships]
    LLMExtract --> ClaimsOpt[Claims — optional]

    Entities --> KG[Knowledge Graph]
    Relations --> KG
    ClaimsOpt --> KG

    KG --> Leiden[Community Detection — Leiden]
    Leiden --> L0[Level 0 Communities]
    Leiden --> L1[Level 1 Communities]
    Leiden --> L2[Level 2 Communities]

    L0 --> SR0[Community Summaries]
    L1 --> SR1[Community Summaries]
    L2 --> SR2[Community Summaries]

    TU --> EmbTU[Embed Text Units]
    Entities --> EmbEnt[Embed Entity Descriptions]
    SR0 --> EmbComm[Embed Community Reports]
    SR1 --> EmbComm
    SR2 --> EmbComm

    EmbTU --> Parquet[Parquet Artifacts + Vector Store]
    EmbEnt --> Parquet
    EmbComm --> Parquet
    KG --> Parquet
```

---

## 5. Query-Time Retrieval Modes

How the orchestrator routes different question types.

```mermaid
flowchart TB
    Query[Incoming Query]
    Query --> Router{Query Router}

    Router -->|Simple fact lookup| VectorOnly[Vector-Only RAG]
    Router -->|Entity-specific| LocalSearch[Local Search]
    Router -->|Corpus-wide themes| GlobalSearch[Global Search]
    Router -->|Entity + context| DriftSearch[DRIFT Search]

    VectorOnly --> VS[(Vector Store)]
    VS --> Chunks[Top-K Text Chunks]

    LocalSearch --> VS
    LocalSearch --> GS[(Graph Store)]
    GS --> Neighborhood[Entity Neighborhood]
    VS --> LocalEvidence[Matching Text Units]
    Neighborhood --> LocalMerge[Merge Evidence]
    LocalEvidence --> LocalMerge

    GlobalSearch --> GS
    GS --> CommReports[Community Reports]
    CommReports --> MapPhase[Map — per-community LLM calls]
    MapPhase --> ReducePhase[Reduce — synthesize answer]

    DriftSearch --> LocalSearch
    DriftSearch --> CommReports

    Chunks --> FinalCtx[Context Assembly]
    LocalMerge --> FinalCtx
    ReducePhase --> FinalCtx
    FinalCtx --> LLM[LLM Generation]
    LLM --> Response[Answer + Citations]
```

| Mode | Best for | Primary data sources |
|------|----------|----------------------|
| **Vector-only** | Quick fact lookup, narrow questions | Text chunk embeddings |
| **Local search** | "What do we know about entity X?" | Entity neighborhood + related chunks |
| **Global search** | "What are the main themes in this corpus?" | Community reports (map-reduce) |
| **DRIFT search** | Entity questions needing broader context | Local expansion + community context |

---

## 6. Dual-Store vs Converged Architecture

The two dominant deployment patterns in production.

```mermaid
flowchart TB
    subgraph dualStore ["Dual-Store Architecture"]
        direction TB
        DSIngest[Ingestion Pipeline]
        DSExtract[Graph Extractor]
        DSGraph[(Graph DB — Neo4j / Neptune / JanusGraph)]
        DSVector[(Vector DB — Pinecone / Qdrant / Weaviate)]
        DSSync[Sync and Consistency Layer]
        DSOrch[Orchestrator — LangGraph / LlamaIndex]

        DSIngest --> DSExtract
        DSExtract --> DSGraph
        DSExtract --> DSVector
        DSGraph <-->|CDC / batch refresh| DSSync
        DSVector <-->|CDC / batch refresh| DSSync
        DSOrch --> DSGraph
        DSOrch --> DSVector
    end

    subgraph converged ["Converged Architecture"]
        direction TB
        CVIngest[Ingestion Pipeline]
        CVExtract[Graph Extractor]
        CVPlatform[(Unified Platform — Neo4j + vectors / Neptune Analytics / Memgraph)]
        CVOrch[Orchestrator]

        CVIngest --> CVExtract
        CVExtract --> CVPlatform
        CVOrch --> CVPlatform
    end
```

```mermaid
flowchart LR
    subgraph prosDual ["Dual-Store — Pros"]
        D1[Best-of-breed ANN performance]
        D2[Best-of-breed graph traversal]
        D3[Independent scaling per store]
    end

    subgraph consDual ["Dual-Store — Cons"]
        C1[Graph / vector sync complexity]
        C2[ACL enforcement across two systems]
        C3[More operational surface area]
    end

    subgraph prosConv ["Converged — Pros"]
        P1[Simpler consistency model]
        P2[Fewer moving parts]
        P3[Native graph + vector joins]
    end

    subgraph consConv ["Converged — Cons"]
        CC1[Less specialized at either extreme]
        CC2[Vendor lock-in risk]
    end
```

---

## 7. Data Freshness and Sync Flow

How production systems keep graph and vector indexes aligned over time.

```mermaid
sequenceDiagram
    participant Src as Source System
    participant CDC as CDC / Batch Layer
    participant Parser as Parser
    participant Extractor as Graph Extractor
    participant GraphDB as Graph DB
    participant Embedder as Embedder
    participant VectorDB as Vector DB
    participant Orch as Query Orchestrator

    Src->>CDC: Document created or updated
    CDC->>Parser: Normalized payload
    Parser->>Extractor: Clean text + metadata
    Extractor->>GraphDB: Upsert entities and relations
    Extractor->>GraphDB: Refresh community summaries
    Extractor->>Embedder: Chunks, entities, summaries
    Embedder->>VectorDB: Upsert embeddings
    Note over GraphDB,VectorDB: Versioned artifacts enable replay and debug

    Orch->>VectorDB: ANN retrieve
    Orch->>GraphDB: Graph expand
    GraphDB-->>Orch: Relations + provenance
    VectorDB-->>Orch: Matching chunks
```

---

## 8. Technology Stack by Layer

Where common tools sit in a typical production stack.

```mermaid
flowchart TB
    subgraph L1 ["Connectors and Ingestion"]
        A1[Airbyte / Fivetran]
        A2[Kafka / Debezium CDC]
        A3[Vendor SDKs]
    end

    subgraph L2 ["Parsing and Document Understanding"]
        B1[Unstructured / Docling]
        B2[LlamaParse / Apache Tika]
    end

    subgraph L3 ["Graph Extraction"]
        C1[Microsoft GraphRAG]
        C2[LlamaIndex PropertyGraphIndex]
        C3[Neo4j GraphRAG Package]
        C4[Custom NER / RE Pipelines]
    end

    subgraph L4 ["Graph Storage and Analytics"]
        D1[Neo4j / Neptune / Memgraph]
        D2[Graph Data Science / GDS]
        D3[Community Detection Algorithms]
    end

    subgraph L5 ["Embeddings"]
        E1[OpenAI text-embedding-3]
        E2[Cohere Embed / Voyage]
        E3[BGE-M3 — open / hybrid]
    end

    subgraph L6 ["Vector Retrieval"]
        F1[Pinecone / Weaviate]
        F2[Qdrant / Milvus / Zilliz]
        F3[pgvector]
    end

    subgraph L7 ["Orchestration and LLM"]
        G1[LangGraph / LlamaIndex Workflows]
        G2[Haystack / DSPy]
        G3[GPT / Claude / Gemini / Open-weight LLMs]
    end

    subgraph L8 ["Observability and Evals"]
        H1[OpenTelemetry / LangSmith]
        H2[Ragas / TruLens / Promptfoo]
        H3[MLflow Tracing]
    end

    L1 --> L2 --> L3
    L3 --> L4
    L2 --> L5
    L3 --> L5
    L5 --> L6
    L4 --> L7
    L6 --> L7
    L7 --> L8
```

---

## 9. Open-Source Framework Landscape

How the major reference implementations relate to each other.

```mermaid
mindmap
  root((GraphRAG Frameworks))
    Microsoft GraphRAG
      Community summarization
      Local and Global search
      Parquet artifacts
    Neo4j GraphRAG
      Cypher-native retrieval
      Vector indexes in-graph
      Graph Data Science
    LightRAG
      Lightweight indexing
      Web UI and Ollama
      Faster retrieval path
    HippoRAG 2
      Memory-oriented design
      Personalized PageRank
      Neurobiological inspiration
    Fast-GraphRAG
      Agent-driven retrieval
      Iterative graph expansion
    Managed Cloud
      AWS Bedrock + Neptune
      Neo4j Aura
      TigerGraph GraphRAG v1
```

---

## 10. Deployment Mode Decision Tree

Which deployment posture fits common team constraints.

```mermaid
flowchart TD
    Start[Choose Deployment Mode]
    Start --> Q1{Need managed services<br/>and fast time-to-prod?}

    Q1 -->|Yes| Managed[Managed Cloud]
    Q1 -->|No| Q2{Data residency or<br/>regulatory constraints?}

    Q2 -->|Yes| OnPrem[On-Prem / Regulated]
    Q2 -->|No| Q3{Want full infra control<br/>and cost optimization?}

    Q3 -->|Yes| SelfManaged[Self-Managed K8s]
    Q3 -->|No| Hybrid[Hybrid]

    Managed --> MStack["Bedrock KB GraphRAG + Neptune<br/>AuraDB / Pinecone / Weaviate Cloud"]
    SelfManaged --> SStack["Neo4j / Qdrant / Milvus<br/>vLLM / Kafka / Docling"]
    OnPrem --> OStack["Open-weight LLMs + vLLM<br/>Self-managed graph and vector stores"]
    Hybrid --> HStack["API LLMs for serving<br/>Local parsing and graph build<br/>Private vector or graph DB"]
```

---

## 11. Security and Governance Surfaces

GraphRAG adds graph-specific concerns on top of standard RAG security.

```mermaid
flowchart TB
    subgraph ragSecurity ["Standard RAG Security"]
        PI[Prompt Injection]
        PO[Data Poisoning in Corpus]
        IO[Insecure Output Handling]
        SC[Supply Chain — models and libs]
    end

    subgraph graphSecurity ["Graph-Specific Security"]
        GP[Graph Poisoning — malicious entities/edges]
        GQ[LLM-Generated Graph Queries — scope creep]
        ACLGap[ACL Mismatch — graph vs vector vs LLM]
        StaleGraph[Stale Graph Leading to Wrong Reasoning]
    end

    subgraph mitigations ["Production Mitigations"]
        Schema[Schema-Guided Extraction]
        LeastPriv[Least-Privilege DB Credentials]
        TenantFilter[Tenant-Aware Retrieval Filters]
        Lineage[OpenLineage — artifact lineage]
        EvalSuite[Golden Eval Sets and Regression Tests]
        TraceIDs[Trace IDs Across Retrieval Plans]
    end

    ragSecurity --> mitigations
    graphSecurity --> mitigations
```

---

## 12. Knowledge Graph Structure (Conceptual)

What gets stored in the graph layer after extraction.

```mermaid
erDiagram
    DOCUMENT ||--o{ TEXT_UNIT : contains
    TEXT_UNIT ||--o{ ENTITY : mentions
    ENTITY ||--o{ RELATIONSHIP : participates
    ENTITY }o--o{ COMMUNITY : belongs_to
    COMMUNITY ||--|| COMMUNITY_REPORT : summarized_by
    ENTITY ||--o{ CLAIM : supports
    DOCUMENT {
        string doc_id
        string source
        datetime ingested_at
        string acl_scope
    }
    TEXT_UNIT {
        string unit_id
        string text
        string doc_id
    }
    ENTITY {
        string entity_id
        string name
        string type
        string description
    }
    RELATIONSHIP {
        string source_entity
        string target_entity
        string relation_type
        float weight
    }
    COMMUNITY {
        int level
        string community_id
    }
    COMMUNITY_REPORT {
        string report_id
        string summary_text
        int community_level
    }
    CLAIM {
        string claim_text
        string status
        string provenance
    }
```

---

## Related

- [README](README.md) — overview, use cases, and reading list
- [Production GraphRAG Technologies in 2026](gpt-deepresearch/GPT-5.5H-Production%20GraphRAG%20Technologies%20in%202026.pdf) — full deep research report
