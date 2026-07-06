# Awesome Memory Systems [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome memory systems for AI agents and LLM applications.

Memory is what turns a stateless model into an agent that learns, remembers,
and improves over time. This list collects libraries, frameworks, papers, and
resources for giving AI systems short-term, long-term, and structured memory.

## Contents

- [Memory Frameworks & Libraries](#memory-frameworks--libraries)
- [Vector Stores](#vector-stores)
- [Knowledge Graphs & Structured Memory](#knowledge-graphs--structured-memory)
- [Agent Frameworks with Built-in Memory](#agent-frameworks-with-built-in-memory)
- [Papers & Research](#papers--research)
- [Articles & Talks](#articles--talks)

## Memory Frameworks & Libraries

- [Cognee](https://github.com/topoteretes/cognee) — Open-source AI memory platform for agents; turns raw data into knowledge graphs combined with vector search through modular ECL (extract–cognify–load) pipelines.
- [Graphiti](https://github.com/getzep/graphiti) — Framework by Zep for building real-time, temporally-aware knowledge graphs as agent memory; tracks how facts change over time instead of only storing static snapshots.
- [GraphRAG](https://github.com/microsoft/graphrag) — Microsoft's modular graph-based RAG system; extracts an entity knowledge graph from unstructured text and uses community summaries for reasoning over large private corpora.
- [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) — Neurobiologically inspired long-term memory framework for LLMs modeled on hippocampal indexing theory; improves multi-hop retrieval (associativity) and sense-making over complex contexts.
- [Ladybug](https://github.com/LadybugDB/ladybug) — Embedded property graph database built for query speed and scalability; a storage substrate for graph-based memory rather than a memory framework itself.
- [Letta](https://github.com/letta-ai/letta) — Framework (formerly MemGPT) for building stateful agents with advanced memory that can learn and self-improve over time; includes an API, CLI, and agent runtime.
- [LightRAG](https://github.com/HKUDS/LightRAG) — Simple and fast retrieval-augmented generation combining graph-based indexing with dual-level (local + global) retrieval.
- [Mem0](https://github.com/mem0ai/mem0) — Universal memory layer for personalized AI; remembers user preferences and facts across sessions and adapts over time, with hosted and self-hosted options.
- [PageIndex](https://github.com/VectifyAI/PageIndex) — Vectorless, reasoning-based RAG; builds a hierarchical table-of-contents-like tree index of documents that LLMs navigate by reasoning instead of vector similarity.

## Vector Stores

<!-- Embedding storage and retrieval backends commonly used as memory substrates. -->

## Knowledge Graphs & Structured Memory

<!-- Graph-based and schema-based approaches to agent memory. -->

## Agent Frameworks with Built-in Memory

<!-- Agent frameworks whose memory subsystem is notable on its own. -->

## Papers & Research

<!-- Academic work on memory architectures for LLMs and agents. -->

## Articles & Talks

<!-- Blog posts, deep dives, and conference talks. -->

## Contributing

Contributions welcome! Please make sure the entry is actively maintained and
add it in the format `- [Name](link) — one-line description.`
