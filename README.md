# Awesome Memory Systems [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome memory systems for AI agents and LLM applications.

Memory is what turns a stateless model into an agent that learns, remembers,
and improves over time. This list collects libraries, frameworks, papers, and
resources for giving AI systems short-term, long-term, and structured memory.

> **Origin:** this list grew out of [Ultimate Memory](https://github.com/writeitai/ultimate-memory),
> writeit.ai's memory system for AI — most of the frameworks, papers, and
> benchmarks below served as research and inspiration for its design.

## Contents

- [Memory Frameworks & Libraries](#memory-frameworks--libraries)
- [Building Blocks](#building-blocks)
- [Papers & Research](#papers--research)
- [Evals & Benchmarks](#evals--benchmarks)
- [Related Lists](#related-lists)

## Memory Frameworks & Libraries

- [Acontext](https://github.com/memodb-io/Acontext) — Agent skills as a memory layer; agents accumulate and reuse skills as persistent memory.
- [AgentDB](https://github.com/ruvnet/agentdb) — Vector memory that gets smarter every time your agent uses it.
- [Agentic Context Engine](https://github.com/kayba-ai/agentic-context-engine) — Agents that learn from experience via evolving playbooks; open-source implementation based on the ACE (Agentic Context Engineering) paper.
- [agentmemory](https://github.com/rohitg00/agentmemory) — Persistent memory for AI coding agents (Claude Code, Copilot CLI, Cursor, Gemini CLI, Codex CLI and other MCP clients).
- [Beads](https://github.com/gastownhall/beads) — A memory upgrade for your coding agent; graph-based issue tracking that doubles as durable agent memory.
- [buildautomata_memory_mcp](https://github.com/brucepro/buildautomata_memory_mcp) — Memory MCP server and CLI.
- [claude-mem](https://github.com/thedotmack/claude-mem) — Persistent context across sessions for every agent; captures everything your agent does.
- [claude-supermemory](https://github.com/supermemoryai/claude-supermemory) — Lets Claude Code learn in real time, update its knowledge, and grow with you, backed by Supermemory.
- [Cognee](https://github.com/topoteretes/cognee) — Open-source AI memory platform for agents; turns raw data into knowledge graphs combined with vector search through modular ECL (extract–cognify–load) pipelines.
- [company-brain](https://github.com/caelstewart/company-brain) — "GitHub for knowledge work": an open-source temporal knowledge graph and organizational memory engine.
- [ConDB](https://github.com/VectifyAI/ConDB) — The KV-cache-native context database, from the PageIndex team.
- [cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank) — Modular, documentation-driven persistent memory framework built on Cursor custom modes.
- [DeepRefine](https://github.com/HKUST-KnowComp/DeepRefine) — General LLM-based reasoning model for refining agent-compiled knowledge (HKUST KnowComp).
- [Engram](https://github.com/deepseek-ai/Engram) — DeepSeek's conditional memory via scalable lookup — a new axis of sparsity adding lookup-based memory inside LLMs (model-internal memory rather than an agent memory layer).
- [engram](https://github.com/Gentleman-Programming/engram) — Persistent memory system for AI coding agents; agent-agnostic Go binary with SQLite + FTS5 and an MCP server (unrelated to DeepSeek's Engram above).
- [gbrain](https://github.com/garrytan/gbrain) — Garry Tan's opinionated OpenClaw/Hermes agent brain.
- [Graphiti](https://github.com/getzep/graphiti) — Framework by Zep for building real-time, temporally-aware knowledge graphs as agent memory; tracks how facts change over time instead of only storing static snapshots.
- [GraphRAG](https://github.com/microsoft/graphrag) — Microsoft's modular graph-based RAG system; extracts an entity knowledge graph from unstructured text and uses community summaries for reasoning over large private corpora.
- [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) — Neurobiologically inspired long-term memory framework for LLMs modeled on hippocampal indexing theory; improves multi-hop retrieval (associativity) and sense-making over complex contexts.
- [HiRAG](https://github.com/hhy-huang/HiRAG) — Hierarchical graph-based RAG (EMNLP 2025 Findings); builds multi-level knowledge graphs by recursively clustering entity embeddings (HiIndex) and retrieves across local, bridge, and global levels (HiRetrieval).
- [Hivemind](https://github.com/activeloopai/hivemind) — Turns agent traces into reusable skills shared across agents (Activeloop).
- [HMLR](https://github.com/Sean-V-Dev/HMLR-Agentic-AI-Memory-System) — Living memory for AI.
- [Honcho](https://github.com/plastic-labs/honcho) — Memory library for building stateful agents, centered on modeling users and maintaining theory-of-mind style representations across sessions.
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) — Developer-alpha Rust store for encrypted, append-only knowledge with CLI/MCP access through scoped, expiring grants; MIT licensed, built from source.
- [khive](https://github.com/ohdearquant/khive) — A knowledge graph your AI agents build, query, and grow; for agents that need structure beyond vectors.
- [Ladybug](https://github.com/LadybugDB/ladybug) — Embedded property graph database built for query speed and scalability; a storage substrate for graph-based memory rather than a memory framework itself.
- [Letta](https://github.com/letta-ai/letta) — Framework (formerly MemGPT) for building stateful agents with advanced memory that can learn and self-improve over time; includes an API, CLI, and agent runtime.
- [LightMem](https://github.com/zjunlp/LightMem) — Lightweight and efficient memory-augmented generation (ICLR 2026).
- [LightRAG](https://github.com/HKUDS/LightRAG) — Simple and fast retrieval-augmented generation combining graph-based indexing with dual-level (local + global) retrieval.
- [Mem0](https://github.com/mem0ai/mem0) — Universal memory layer for personalized AI; remembers user preferences and facts across sessions and adapts over time, with hosted and self-hosted options.
- [Memobase](https://github.com/memodb-io/memobase) — User-profile-based long-term memory for AI chatbot applications.
- [MemoBrain](https://github.com/qhjqhj00/MemoBrain) — Executive memory for coherent long-horizon reasoning.
- [memory-lancedb-pro](https://github.com/CortexReach/memory-lancedb-pro) — Enhanced LanceDB memory plugin for OpenClaw with hybrid retrieval (vector + BM25) and cross-encoder reranking.
- [MemoryOS](https://github.com/BAI-LAB/MemoryOS) — Memory operating system for personalized AI agents, with OS-style hierarchical memory management (EMNLP 2025 Oral).
- [MemPalace](https://github.com/MemPalace/mempalace) — Self-described "best-benchmarked open-source AI memory system"; free and open source.
- [Memvid](https://github.com/memvid/memvid) — Serverless, single-file memory layer for AI agents, positioned as a replacement for complex RAG pipelines.
- [Momo](https://github.com/momomemory/momo) — Self-hostable AI memory system written in Rust, inspired by Supermemory.
- [OpenHuman](https://github.com/tinyhumansai/openhuman) — Personal AI that builds a local-first memory of your life.
- [OpenKB](https://github.com/VectifyAI/OpenKB) — Open LLM knowledge base, from the PageIndex team.
- [OpenMemory](https://github.com/CaviraOSS/OpenMemory) — Local persistent memory store for LLM applications, including Claude Desktop, GitHub Copilot, and Codex.
- [OpenViking](https://github.com/volcengine/OpenViking) — The context database for AI agents (Volcengine/ByteDance).
- [PageIndex](https://github.com/VectifyAI/PageIndex) — Vectorless, reasoning-based RAG; builds a hierarchical table-of-contents-like tree index of documents that LLMs navigate by reasoning instead of vector similarity.
- [Recall](https://github.com/raiyanyahya/recall) — Durable project memory for Claude Code sessions, so you stop re-explaining your project every session.
- [ReMe](https://github.com/agentscope-ai/ReMe) — "Remember Me, Refine Me": memory management kit for agents from the AgentScope ecosystem.
- [Scout](https://github.com/agno-agi/scout) — Open-source company brain (Agno).
- [Semantica](https://github.com/Hawksight-AI/semantica) — Accountability and context layer for AI: context graphs, decision intelligence, and full provenance.
- [SimpleMem](https://github.com/aiming-lab/SimpleMem) — Efficient lifelong memory for LLM agents, covering both text and multimodal memories.
- [Supermemory](https://github.com/supermemoryai/supermemory) — Memory and context engine behind a hosted API; the MIT-licensed repo contains the ecosystem around it — web app, browser/Raycast extensions, MCP server, and SDKs — while the engine itself is closed-source (Docker self-hosting offered separately).
- [Sylph](https://github.com/getnao/sylph) — Open-source company brain: run your company with AI agents, skills, and a self-improving context layer.
- [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) — Fully local long-term memory for AI agents built on a 4-tier progressive pipeline.

## Building Blocks

Component libraries for building memory systems: chunking text, extracting
facts, claims, entities, and relations from it, and resolving or deduplicating
them.

### Text Chunking

- [semchunk](https://github.com/isaacus-dev/semchunk) — Fast, lightweight Python library for splitting text into semantically meaningful chunks.
- [text-splitter](https://github.com/benbrandt/text-splitter) — Rust and Python library for splitting text into semantic chunks up to a desired size, including token-based lengths.

### Fact & Claim Extraction

- [ClaimeAI](https://github.com/BharathxD/ClaimeAI) — LangGraph-based fact-checking system; decomposes text into individual claims, verifies each against real-world evidence, and reports what's accurate.
- [ClaimsMCP](https://github.com/AdamGustavsson/ClaimsMCP) — The Claimify multi-stage claim-extraction methodology delivered as a local MCP server.
- [claimify](https://github.com/deshwalmahesh/claimify) — Unofficial implementation of Microsoft's Claimify for high-quality claim extraction from LLM outputs.
- [FActScore](https://github.com/shmsw25/FActScore) — Fine-grained atomic evaluation of factual precision in long-form text generation (EMNLP 2023).
- [VeriScore](https://github.com/Yixiao-Song/VeriScore) — Pipelined factuality metric: claim extraction, evidence retrieval via web search, and claim verification.
- [Molecular Facts](https://github.com/anisha2102/molecular_facts) — Code for "Molecular Facts: Desiderata for Decontextualization in LLM Fact Verification"; explores the right granularity for atomic facts.
- [Long-Form Factuality (SAFE)](https://github.com/google-deepmind/long-form-factuality) — Google DeepMind's official code for "Long-form factuality in large language models", including the Search-Augmented Factuality Evaluator.

### Entity & Relation Extraction

- [GLiNER](https://github.com/urchade/GLiNER) — Generalist and lightweight model for zero-shot named entity recognition.
- [GLiREL](https://github.com/jackboyla/GLiREL) — Generalist and lightweight model for zero-shot relation extraction; companion to GLiNER.

### Knowledge Graph Construction

- [DataFlow-KG](https://github.com/OpenDCAI/DataFlow-KG) — Knowledge graph data preparation with DataFlow-style operators and pipelines.
- [Understand Anything](https://github.com/Lum1104/Understand-Anything) — Turns any codebase, knowledge base, or docs into an interactive knowledge graph you can explore, search, and query.

### Coreference Resolution

- [fastcoref](https://github.com/shon-otmazgin/fastcoref) — Fast, accurate, and easy-to-use coreference resolution (F-COREF).
- [Maverick](https://github.com/SapienzaNLP/maverick-coref) — Efficient and accurate coreference resolution defying recent trends (ACL 2024).

### Entity Resolution & Deduplication

- [dedupe](https://github.com/dedupeio/dedupe) — Python library using machine learning and active learning for fuzzy matching, deduplication, and entity resolution on structured data.
- [Splink](https://github.com/moj-analytical-services/splink) — Fast, accurate, and scalable probabilistic record linkage and deduplication.
- [Zingg](https://github.com/zinggAI/zingg) — ML-based entity resolution for big data, built on Spark.

## Papers & Research

Curated selection of papers on memory architectures for LLMs and agents.
Dates are the first arXiv release (v1), ordered by release date, newest first.

- `2026-05-19` — [Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent Memory](https://arxiv.org/abs/2605.19952) · [code](https://github.com/tmlr-group/TriMem)
- `2026-05-15` — [DimMem: Dimensional Structuring for Efficient Long-Term Agent Memory](https://arxiv.org/abs/2605.15759) · [code](https://github.com/ChowRunFa/DimMem)
- `2026-05-13` — [Useful Memories Become Faulty When Continuously Updated by LLMs](https://arxiv.org/abs/2605.12978)
- `2026-05-13` — [Cognifold: Always-On Proactive Memory via Cognitive Folding](https://arxiv.org/abs/2605.13438) · [code](https://github.com/OpenNorve/CogniFold)
- `2026-05-12` — [SAGE: A Self-Evolving Agentic Graph-Memory Engine for Structure-Aware Associative Memory](https://arxiv.org/abs/2605.12061)
- `2026-05-07` — [From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms](https://arxiv.org/abs/2605.06716)
- `2026-05-07` — [STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?](https://arxiv.org/abs/2605.06527)
- `2026-04-17` — [A Survey on the Security of Long-Term Memory in LLM Agents: Toward Mnemonic Sovereignty](https://arxiv.org/abs/2604.16548)
- `2026-04-14` — [GAM: Hierarchical Graph-based Agentic Memory for LLM Agents](https://arxiv.org/abs/2604.12285)
- `2026-04-03` — [Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents](https://arxiv.org/abs/2604.02623)
- `2026-04-02` — [Memory in the LLM Era: Modular Architectures and Strategies in a Unified Framework](https://arxiv.org/abs/2604.01707)
- `2026-04-02` — [DeltaMem: Towards Agentic Memory Management via Reinforcement Learning](https://arxiv.org/abs/2604.01560)
- `2026-03-31` — [MemFactory: Unified Inference & Training Framework for Agent Memory](https://arxiv.org/abs/2603.29493) · [code](https://github.com/MemTensor/MemFactory) · [dataset](https://huggingface.co/datasets/nworats/MemFactory)
- `2026-02-14` — [Hippocampus: An Efficient and Scalable Memory Module for Agentic AI](https://arxiv.org/abs/2602.13594)
- `2026-02-08` — [Learning to Continually Learn via Meta-learning Agentic Memory Designs](https://arxiv.org/abs/2602.07755)
- `2026-02-05` — [Graph-based Agent Memory: Taxonomy, Techniques, and Applications](https://arxiv.org/abs/2602.05665) · [code](https://github.com/DEEP-PolyU/Awesome-GraphMemory)
- `2026-02-02` — [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474) · [code](https://github.com/ViktorAxelsen/MemSkill) · [model](https://huggingface.co/XaiverZ/MemSkill)
- `2026-02-02` — [Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007) · [code](https://github.com/HU-xiaobai/xMemory)
- `2026-01-14` — [Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A Survey](https://arxiv.org/abs/2602.06052)
- `2026-01-13` — [AtomMem: Learnable Dynamic Agentic Memory with Atomic Memory Operation](https://arxiv.org/abs/2601.08323)
- `2026-01-06` — [MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents](https://arxiv.org/abs/2601.03236)
- `2026-01-06` — [SYNAPSE: Empowering LLM Agents with Episodic-Semantic Memory via Spreading Activation](https://arxiv.org/abs/2601.02744)
- `2026-01-05` — [Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents](https://arxiv.org/abs/2601.01885) · [code](https://github.com/y1y5/AgeMem)
- `2025-12-21` — [MemEvolve: Meta-Evolution of Agent Memory Systems](https://arxiv.org/abs/2512.18746)
- `2025-12-18` — [MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval](https://arxiv.org/abs/2512.16962)
- `2025-12-15` — [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564)
- `2025-12-14` — [Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects](https://arxiv.org/abs/2512.12818)
- `2025-11-23` — [General Agentic Memory Via Deep Research](https://arxiv.org/abs/2511.18423) · [code](https://github.com/VectorSpaceLab/general-agentic-memory)
- `2025-10-06` — [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618)
- `2025-09-29` — [A-MemGuard: A Proactive Defense Framework for LLM-Based Agent Memory](https://arxiv.org/abs/2510.02373) · [code](https://github.com/TangciuYueng/AMemGuard)
- `2025-09-29` — [MemGen: Weaving Generative Latent Memory for Self-Evolving Agents](https://arxiv.org/abs/2509.24704) · [code](https://github.com/bingreeky/MemGen)
- `2025-09-29` — [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/abs/2509.25140) · [code](https://github.com/google-research/reasoning-bank)
- `2025-09-12` — [HetaRAG: Hybrid Deep Retrieval-Augmented Generation across Heterogeneous Data Stores](https://arxiv.org/abs/2509.21336) · [code](https://github.com/KnowledgeXLab/HetaRAG)
- `2025-08-13` — [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory (M3-Agent)](https://arxiv.org/abs/2508.09736) · [code](https://github.com/ByteDance-Seed/m3-agent)
- `2025-07-30` — [Git Context Controller: Manage the Context of LLM-based Agents like Git](https://arxiv.org/abs/2508.00031)
- `2025-07-10` — [MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957) · [code](https://github.com/Mirix-AI/MIRIX)
- `2025-06-09` — [G-Memory: Tracing Hierarchical Memory for Multi-Agent Systems](https://arxiv.org/abs/2506.07398) · [code](https://github.com/bingreeky/GMemory)
- `2025-04-22` — [From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs](https://arxiv.org/abs/2504.15965)
- `2025-03-13` — [Retrieval-Augmented Generation with Hierarchical Knowledge (HiRAG)](https://arxiv.org/abs/2503.10150) · [code](https://github.com/hhy-huang/HiRAG)
- `2025-03-05` — [Memory Injection Attacks on LLM Agents via Query-Only Interaction](https://arxiv.org/abs/2503.03704) · [code](https://github.com/dsh3n77/MINJA)
- `2025-02-17` — [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) · [code](https://github.com/WujiangXu/A-mem)
- `2025-02-17` — [Unveiling Privacy Risks in LLM Agent Memory](https://arxiv.org/abs/2502.13172)
- `2025-02-15` — [Towards Effective Extraction and Evaluation of Factual Claims (Claimify)](https://arxiv.org/abs/2502.10855)
- `2025-01-20` — [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) · [code](https://github.com/getzep/graphiti)
- `2024-12-12` — [Memory Layers at Scale](https://arxiv.org/abs/2412.09764) · [code](https://github.com/facebookresearch/memory)
- `2024-09-11` — [Agent Workflow Memory (AWM)](https://arxiv.org/abs/2409.07429) · [code](https://github.com/zorazrw/agent-workflow-memory)

## Evals & Benchmarks

Benchmarks and evaluation frameworks for agent memory.
Dates are the first arXiv release (v1), ordered by release date, newest first.

- `2026-05-18` — [EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective](https://arxiv.org/abs/2605.18421) · [code](https://github.com/DSAIL-Memory/EvoMemBench)
- `2026-05-12` — [LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues](https://arxiv.org/abs/2605.12493) · [code](https://github.com/xiaowu0162/LongMemEval-V2) · [dataset](https://huggingface.co/datasets/xiaowu0162/longmemeval-v2) · [leaderboard](https://xiaowu0162.github.io/longmemeval-v2/#leaderboard)
- `2026-03-02` — [AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations](https://arxiv.org/abs/2603.01966) · [code](https://github.com/AGI-Eval-Official/amemgym) · [dataset](https://huggingface.co/datasets/AGI-Eval/AMemGym)
- `2026-02-22` — [Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations](https://arxiv.org/abs/2602.19320) · [code](https://github.com/FredJiang0324/Anatomy-of-Agentic-Memory)
- `2026-02-18` — [MemoryArena: Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks](https://arxiv.org/abs/2602.16313) · [code](https://github.com/ZexueHe/MemoryArena) · [dataset](https://huggingface.co/datasets/ZexueHe/memoryarena)
- `2026-02-11` — [Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://arxiv.org/abs/2602.10715) · [code](https://github.com/xjtuleeyf/Locomo-Plus)
- `2026-01-17` — [MemoryRewardBench: Benchmarking Reward Models for Long-Term Memory Management in Large Language Models](https://arxiv.org/abs/2601.11969) · [code](https://github.com/LCM-Lab/MemRewardBench) · [dataset](https://huggingface.co/datasets/LCM-Lab/MemRewardBench)
- `2025-11-25` — [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory](https://arxiv.org/abs/2511.20857)
- `2025-10-27` — [Evaluating Long-Term Memory for Long-Context Question Answering](https://arxiv.org/abs/2510.23730)
- `2025-10-20` — [MemoryBench: A Benchmark for Memory and Continual Learning in LLM Systems](https://arxiv.org/abs/2510.17281) · [code](https://github.com/THUIR/MemoryBench) · [dataset](https://huggingface.co/datasets/THUIR/MemoryBench)
- `2025-08-26` — [Building Self-Evolving Agents via Experience-Driven Lifelong Learning: A Framework and Benchmark (StuLife)](https://arxiv.org/abs/2508.19005) · [code](https://github.com/ECNU-ICALK/ELL-StuLife) · [dataset](https://huggingface.co/datasets/ecnu-icalk/ELL-StuLife)
- `2025-07-07` — [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions (MemoryAgentBench)](https://arxiv.org/abs/2507.05257) · [code](https://github.com/HUST-AI-HYZ/MemoryAgentBench) · [dataset](https://huggingface.co/datasets/ai-hyz/MemoryAgentBench)
- `2025-02-18` — [REALTALK: A 21-Day Real-World Dataset for Long-Term Conversation](https://arxiv.org/abs/2502.13270) · [code](https://github.com/danny911kr/REALTALK)
- `2024-10-14` — [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) · [code](https://github.com/xiaowu0162/LongMemEval) · [dataset](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned)
- `2024-02-27` — [Evaluating Very Long-Term Conversational Memory of LLM Agents (LoCoMo)](https://arxiv.org/abs/2402.17753) · [code](https://github.com/snap-research/locomo)

## Related Lists

- [awesome-ai-memory](https://github.com/topoteretes/awesome-ai-memory) — A list of AI memory projects, maintained by the Cognee team.
- [Agent-Memory-Paper-List](https://github.com/Shichun-Liu/Agent-Memory-Paper-List) — The paper list accompanying the survey "Memory in the Age of AI Agents".

## Contributing

Contributions welcome! Please make sure the entry is actively maintained and
add it in the format `- [Name](link) — one-line description.`
