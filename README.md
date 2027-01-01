<p align="center">
  <img src="assets/banner.svg" alt="Awesome Generative AI and RAG Search Banner" width="100%" />
</p>

# Awesome Generative AI & RAG Search

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Curated List of Vector Databases, Hybrid Retrieval, Rerankers & GraphRAG Tools

**Best SaaS Platforms & Open-Source GitHub Projects for Retrieval-Augmented Generation (RAG)**  
*Focused on Vector Databases, Hybrid Semantic Search, Document Parsing, Cross-Encoder Reranking & Knowledge Graph RAG*  
**Last updated: January 2027**

This repository curates the leading **SaaS platforms** and **open-source GitHub projects** for **Generative AI & RAG Search**. These production-ready tools chunk, embed, index, and retrieve proprietary documents, enterprise knowledge bases, and real-time operational data using dense vector embeddings, sparse BM25 keyword search, neural rerankers, and GraphRAG to ground Large Language Models (LLMs) in accurate, verifiable context.

**Examples** include Elastic Generative AI Integration (RAG Support), Pinecone, Weaviate Cloud, Qdrant Cloud, Vectara, Ragie, Cohere, LangChain, LlamaIndex, and Glean (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-performance vector search engines, hybrid retrieval pipelines, document parsing/chunking frameworks, and GraphRAG orchestration — ideal for AI engineers, search architects, and developers building grounded, hallucination-resistant GenAI applications.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Generative AI, vector database, and enterprise RAG search market is estimated at **$4B–$6B+** and growing rapidly as enterprises ground LLMs in proprietary data. The sector is **moderately fragmented** across specialized vector databases, orchestration frameworks, and end-to-end workplace search platforms, with strong open-source adoption preventing pure winner-take-all consolidation.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Elastic Generative AI Integration (ESRE / RAG Support)](https://elastic.co)** | Enterprise RAG and vector search platform built into Elasticsearch offering ELSER sparse neural models, hybrid BM25 + dense vector retrieval, and Elastic AI Assistant. | $99/mo (Standard hosted cluster) | 14-day free cloud trial, full search & AI features | ~$10B+ market cap (~$1.4B+ ARR) |
| **[Cohere (Embed, Rerank & Command)](https://cohere.com)** | Enterprise AI platform renowned for high-accuracy multilingual embedding models, cross-encoder Rerank APIs, and retrieval-augmented generation models. | $0.10/1M tokens (Embed) / $2.00/1k searches (Rerank) | Free Trial API key: rate-limited, non-commercial evaluation | ~$5.5B valuation |
| **[Glean](https://glean.com)** | AI-powered enterprise work assistant and workplace RAG search engine connecting to 100+ SaaS tools with real-time permission-aware knowledge retrieval. | ~$50–$75/user/mo (Enterprise contract) | Paid POC / enterprise pilot only (no self-serve free tier) | ~$4.6B valuation (~$100M+ ARR) |
| **[Pinecone](https://pinecone.io)** | Serverless managed vector database built for ultra-low-latency semantic search, hybrid sparse-dense indexing, metadata filtering, and billion-scale RAG workloads. | $20/mo (Builder) / $50/mo min (Standard) | Free forever Starter plan: 1 index, 2 GB storage (~350k vectors) | ~$750M valuation |
| **[LangSmith / LangChain Cloud](https://langchain.com)** | Managed observability, evaluation, and deployment platform for LangChain and LangGraph RAG pipelines, agentic retrieval workflows, and prompt versioning. | $39/user/mo (Plus) | Free Developer tier: 1 seat, 5,000 base traces/mo, 14-day retention | ~$200M+ valuation |
| **[Weaviate Cloud](https://weaviate.io)** | Fully managed AI-native vector database service supporting hybrid search, generative feedback loops, multi-tenancy, and modular embedding integrations. | $45/mo (Flex pay-as-you-go) | Always Free sandbox: 1 cluster, 100k objects, 1 GB RAM, 10 GB disk | ~$200M valuation |
| **[Qdrant Cloud](https://qdrant.tech)** | Managed high-performance vector similarity search engine written in Rust featuring payload filtering, binary/scalar quantization, and sparse+dense hybrid retrieval. | ~$25/mo (Standard metered cluster) | Free forever cluster: 0.5 vCPU, 1 GB RAM, 4 GB disk | ~$100M+ valuation |
| **[LlamaCloud (LlamaIndex)](https://llamaindex.ai)** | Managed enterprise data framework featuring LlamaParse complex document parsing and production RAG retrieval pipelines for LLM applications. | $500/mo (Pro, 400k–500k credits) | Free tier: 10,000 credits/mo ($10 value), 50+ document formats | ~$50M+ valuation |
| **[Vectara](https://vectara.com)** | End-to-end serverless RAG-as-a-Service platform providing grounded generation, hallucination evaluation (HHEM), hybrid retrieval, and enterprise access controls. | $100,000/yr (Enterprise SaaS) | 30-day free trial with core platform features | ~$50M+ valuation |
| **[Ragie](https://ragie.ai)** | Managed RAG-as-a-Service infrastructure handling document ingestion, semantic chunking, multimodal parsing, and hybrid retrieval via simple APIs. | $100/mo (Starter) | Free Developer tier: 1,000 pages, 1,000 retrievals, 10 GB stream | ~$15M+ valuation |

## 🛠️ Open-Source GitHub Projects

- **[Dify](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Open-source LLM app development platform featuring a visual RAG pipeline, document indexing, hybrid retrieval, and agentic workflow orchestration.

- **[LangChain](https://github.com/langchain-ai/langchain)** [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers)  
  Comprehensive open-source framework for building context-aware LLM and RAG applications with hundreds of document loaders, vector store integrations, and retrieval chains.

- **[RAGFlow](https://github.com/infiniflow/ragflow)** [![GitHub_Stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=social&color=white)](https://github.com/infiniflow/ragflow/stargazers)  
  Open-source RAG engine powered by deep document understanding offering layout-aware chunking, grounded citations, and visual workflow orchestration.

- **[Crawl4AI](https://github.com/unclecode/crawl4ai)** [![GitHub_Stars](https://img.shields.io/github/stars/unclecode/crawl4ai?style=social&color=white)](https://github.com/unclecode/crawl4ai/stargazers)  
  LLM-friendly open-source web crawling and clean Markdown extraction engine built to feed high-signal web data into RAG knowledge bases.

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  Distributed, RESTful search and analytics engine supporting dense vector k-NN search, ELSER sparse neural retrieval, and hybrid BM25 + vector RAG pipelines.

- **[Docling (IBM)](https://github.com/docling-project/docling)** [![GitHub_Stars](https://img.shields.io/github/stars/docling-project/docling?style=social&color=white)](https://github.com/docling-project/docling/stargazers)  
  High-accuracy open-source document conversion library parsing complex PDFs, tables, and reading order into clean Markdown and JSON for generative AI pipelines.

- **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=social&color=white)](https://github.com/Mintplex-Labs/anything-llm/stargazers)  
  All-in-one open-source AI desktop and server application that turns documents into private RAG workspaces with built-in vector DBs and multi-LLM support.

- **[LlamaIndex](https://github.com/run-llama/llama_index)** [![GitHub_Stars](https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white)](https://github.com/run-llama/llama_index/stargazers)  
  Leading open-source data framework for connecting custom data sources to LLMs with advanced indexing, hybrid retrieval, query routing, and agentic RAG workflows.

- **[Milvus](https://github.com/milvus-io/milvus)** [![GitHub_Stars](https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white)](https://github.com/milvus-io/milvus/stargazers)  
  Cloud-native, distributed open-source vector database engineered for massive-scale similarity search, multi-vector hybrid queries, and GPU-accelerated indexing.

- **[Faiss (Meta)](https://github.com/facebookresearch/faiss)** [![GitHub_Stars](https://img.shields.io/github/stars/facebookresearch/faiss?style=social&color=white)](https://github.com/facebookresearch/faiss/stargazers)  
  High-performance library for efficient similarity search and clustering of dense vectors, widely used as the core indexing engine in custom RAG pipelines.

- **[LightRAG](https://github.com/HKUDS/LightRAG)** [![GitHub_Stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=social&color=white)](https://github.com/HKUDS/LightRAG/stargazers)  
  Fast, lightweight open-source GraphRAG framework combining dual-level knowledge graph retrieval with vector search for efficient multi-hop reasoning.

- **[Microsoft GraphRAG](https://github.com/microsoft/graphrag)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/graphrag?style=social&color=white)](https://github.com/microsoft/graphrag/stargazers)  
  Open-source modular graph-based RAG system that extracts knowledge graphs and community summaries from unstructured text to answer complex global sensemaking queries.

- **[Qdrant](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source vector search engine and database written in Rust featuring HNSW indexing, rich JSON payload filtering, and sparse-dense hybrid search.

- **[Onyx (formerly Danswer)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Open-source enterprise workplace RAG and AI search platform uniting 40+ SaaS connectors (Slack, Drive, Confluence, Jira, GitHub) with permission-aware hybrid retrieval.

- **[Chroma](https://github.com/chroma-core/chroma)** [![GitHub_Stars](https://img.shields.io/github/stars/chroma-core/chroma?style=social&color=white)](https://github.com/chroma-core/chroma/stargazers)  
  Developer-friendly open-source AI-native embedding database designed for rapid RAG prototyping, local persistence, and Python/JavaScript applications.

- **[Haystack (deepset)](https://github.com/deepset-ai/haystack)** [![GitHub_Stars](https://img.shields.io/github/stars/deepset-ai/haystack?style=social&color=white)](https://github.com/deepset-ai/haystack/stargazers)  
  Modular, production-ready open-source orchestration framework for building customizable RAG pipelines, hybrid search systems, and document question-answering apps.

- **[Kotaemon](https://github.com/Cinnamon/kotaemon)** [![GitHub_Stars](https://img.shields.io/github/stars/Cinnamon/kotaemon?style=social&color=white)](https://github.com/Cinnamon/kotaemon/stargazers)  
  Clean, customizable open-source RAG UI and document QA tool supporting hybrid retrieval, multi-modal PDF parsing, and inline citation highlighting.

- **[pgvector](https://github.com/pgvector/pgvector)** [![GitHub_Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  Popular open-source vector similarity search extension for PostgreSQL enabling exact and approximate nearest neighbor (HNSW/IVFFlat) retrieval alongside relational SQL data.

- **[Weaviate](https://github.com/weaviate/weaviate)** [![GitHub_Stars](https://img.shields.io/github/stars/weaviate/weaviate?style=social&color=white)](https://github.com/weaviate/weaviate/stargazers)  
  Open-source AI-native vector database supporting hybrid BM25 + vector search, GraphQL/REST APIs, and pluggable vectorizer modules.

- **[Ragas](https://github.com/explodinggradients/ragas)** [![GitHub_Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers)  
  Open-source RAG evaluation framework measuring faithfulness, answer relevance, and context recall for LLM retrieval pipelines.

- **[Unstructured](https://github.com/Unstructured-IO/unstructured)** [![GitHub_Stars](https://img.shields.io/github/stars/Unstructured-IO/unstructured?style=social&color=white)](https://github.com/Unstructured-IO/unstructured/stargazers)  
  Open-source document ingestion and preprocessing library converting PDFs, Word docs, HTML, and slides into clean, structured elements ready for RAG chunking.

- **[OpenSearch (Neural & k-NN Search)](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Apache 2.0-licensed open-source distributed search engine providing hybrid lexical + dense vector retrieval, neural sparse search, and conversational RAG pipelines.

- **[txtai](https://github.com/neuml/txtai)** [![GitHub_Stars](https://img.shields.io/github/stars/neuml/txtai?style=social&color=white)](https://github.com/neuml/txtai/stargazers)  
  All-in-one open-source embeddings database for semantic search, LLM orchestration, and language model workflows.

- **[LanceDB](https://github.com/lancedb/lancedb)** [![GitHub_Stars](https://img.shields.io/github/stars/lancedb/lancedb?style=social&color=white)](https://github.com/lancedb/lancedb/stargazers)  
  Serverless, embedded open-source multimodal vector search database built on the columnar Lance file format.

- **[Verba (Weaviate)](https://github.com/weaviate/Verba)** [![GitHub_Stars](https://img.shields.io/github/stars/weaviate/Verba?style=social&color=white)](https://github.com/weaviate/Verba/stargazers)  
  Open-source, end-to-end Retrieval-Augmented Generation web application showcasing modular chunking, semantic caching, and transparent source attribution.

- **[Vespa](https://github.com/vespa-engine/vespa)** [![GitHub_Stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  High-performance open-source search and vector database engine executing real-time hybrid ranking, ColBERT late-interaction scoring, and ML inference at scale.

- **[Rerankers (AnswerDotAI)](https://github.com/AnswerDotAI/rerankers)** [![GitHub_Stars](https://img.shields.io/github/stars/AnswerDotAI/rerankers?style=social&color=white)](https://github.com/AnswerDotAI/rerankers/stargazers)  
  Lightweight open-source unified API for cross-encoder, ColBERT, and FlashRank re-ranking models to boost RAG retrieval precision.

**Frameworks for building custom systems**: Combine **Docling / Unstructured** (document parsing) with **Qdrant / pgvector / OpenSearch** (hybrid vector + BM25 storage), **Rerankers** (precision cross-encoder scoring), **LlamaIndex / Haystack** (orchestration), and **Ragas** (automated evaluation) for a production-grade open-source RAG platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- RAG systems retrieving internal company documents, tickets, or customer records must enforce document-level Access Control Lists (ACLs) and tenant metadata filtering before passing context to an LLM to prevent unauthorized data leakage.
- Indexed external documents can contain hidden prompt-injection payloads; implement input/output guardrails, strict system-prompt boundaries, and verifiable source citations.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Generative-AI-RAG-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Generative-AI-RAG-Search&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Generative AI & RAG Search**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with fellow AI engineers and builders.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for AI engineers, search architects, ML researchers, and open-source builders.**  
Let's make Generative AI and RAG search more open, accurate, and grounded.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Generative-AI-RAG-Search&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Generative-AI-RAG-Search_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Generative-AI-RAG-Search_growth.svg">
  </picture>
</a>
