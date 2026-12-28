<div align="center">
    <h1>Awesome LLM RAG</h1>
    <a href="https://awesome.re"><img src="https://awesome.re/badge.svg"/></a>
</div>

\
[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/hee9joon/Awesome-Diffusion-Models) 
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Made With Love](https://img.shields.io/badge/Made%20With-Love-red.svg)](https://github.com/chetanraj/awesome-github-badges)



This repo aims to record advanced papers on Retrieval Augmented Generation (RAG) in LLMs.

We strongly encourage the researchers that want to promote their fantastic work to the LLM RAG to make pull request to update their paper's information!


--- 

## Contents

- [Bernstein](https://github.com/chernistry/bernstein) - Multi-agent orchestrator with RAG-enhanced task planning. Decomposes goals using context from codebase analysis.
- [Resources](#resources)
  - [Workshops and Tutorials](#workshops-and-tutorials)
  - [Books](#books)
- [Papers](#papers)
  - [Survey and Benchmark](#survey-and-benchmark)
  - [Retrieval-enhanced LLMs](#retrieval-enhanced-llms)
  - [RAG Instruction Tuning](#rag-instruction-tuning)
  - [RAG In-Context Learning](#rag-in-context-learning)
  - [RAG Embeddings](#rag-embeddings)
  - [RAG Simulators](#rag-simulators)
  - [RAG Search](#rag-search)
  - [RAG Long-text and Memory](#rag-long-text-and-memory)
  - [RAG Evaluation](#rag-evaluation)
  - [RAG Optimization](#rag-optimization)
  - [RAG Application](#rag-application)
  - [RAG for Missing Modalities](#rag-for-missing-modalities)



--- 

# Resources 

- [guardian-agent-prompts](https://github.com/milkomida77/guardian-agent-prompts) - 49 production-tested AI agent system prompts for Claude Code multi-agent orchestration with retrieval-augmented generation patterns. MIT licensed.
- [CCHub](https://github.com/Moresl/cchub) - A desktop control panel for the Claude Code / Codex / Gemini CLI ecosystem. Manage MCP servers, config profiles, agent skills, CLAUDE.md, hooks, and workflow templates from a single Tauri app (Windows / macOS / Linux).
- [ChunkTuner](https://github.com/shantanu-deshmukh/chunktuner) - Open-source Python/CLI/MCP tooling to benchmark chunking strategies for RAG and recommend configurations using retrieval metrics (optional RAGAS).
- [CocoIndex](https://github.com/cocoindex-io/cocoindex) - Open-source ETL framework to build and continuously update RAG indexes (embeddings and knowledge graphs) from your data sources, with incremental processing that recomputes only what changed. Apache-2.0.
- [LLMSlim](https://github.com/Thanatos9404/llmslim) - Open-source Python library that compresses retrieved documents to a token budget before generation, keeping the passages that answer the query; the default mode runs no model, and it ships compressors for LangChain, LlamaIndex and Haystack. MIT licensed.
- [RAG Engineer Interview Questions](https://github.com/landedjobs/rag-engineer-interview-questions) - 100 RAG engineer interview questions with answers and worked system designs, covering chunking, embeddings, re-ranking, evaluation, and production security.
- [poincare-memory](https://github.com/dhruvmojila/poincare-memory) - Hierarchy-aware, time-aware memory for LLM agents and RAG on the Poincaré ball: structural retrieval (subtree, ancestors, entailment cones), temporal decay policies and an interactive inspector. NumPy-only, runs offline; reference implementation of an IEEE ICBDML 2026 paper.
- [Haystack](https://github.com/diogocccarvalho/haystack) - Local semantic router for markdown note vaults: hybrid retrieval (embeddings + corpus-IDF, RRF fusion, llama.cpp cross-encoder reranking) where user corrections become permanent rules and self-testing regression pairs (audit exits 1 on regression). All local, zero cloud, MIT licensed.
- [ClickHouse Loom](https://github.com/ClickHouse/loom) - Self-hosted document search with citations for agents (Markdown, text, PDF, `.docx`, `.pptx`), served over MCP, HTTP and Python/TypeScript SDKs, beside shared memory and a code index. Stores data in ClickHouse. Apache-2.0.
- [YouTube Transcript MCP](https://github.com/tubeagentkit/youtube-mcp) - Remote MCP server and REST API (Python/JS SDKs) that return YouTube video transcripts with timestamps in any caption language, plus YouTube search and channel/playlist listing, for loading video content into RAG pipelines and agents. MIT-licensed client; needs a GetYouTubeTranscript API key (100 free credits, then paid).
- [xtra-ocr](https://xtraocr.com/rag-ai?utm_source=awesome-llm-rag&utm_medium=directory&utm_campaign=launch-2026-12) - Hosted API that converts PDFs, scans and photos into Markdown for RAG pipelines and agents, with the page and position of every line so answers can cite their source. $1 per 1,000 pages, 200 free pages every month. Affiliation: submitted by the xtra-ocr team.
- [docs-rag-mcp](https://github.com/Ahmed-Manai/docs-rag-mcp) - MCP server in C# that indexes a folder of Markdown, text, HTML, Word (`.docx`) and PDF files into a single local SQLite file and serves hybrid (embedding + keyword) search with file and heading citations to Claude, GitHub Copilot or Cursor. Embeddings from Ollama (fully local), OpenAI or Azure OpenAI; incremental re-indexing and folder watching. MIT licensed.
- [GCC Sovereign AI Compliance & Private RAG Audit](https://github.com/madonamero8-ship-it/learnai-gcc-ai-compliance-audit) - Open-source FastAPI + Pytest readiness auditor and Cloudflare Workers web evaluator for sovereign/on-premise RAG compliance (Qdrant/pgvector + Ollama/vLLM + FastAPI + MCP) across UAE PDPL/DIFC Reg 10/ADGM, Qatar QDPPL/QFC, Saudi SDAIA/NCA ECC, and Egypt PDPL. MIT licensed.

- [structmint-b2b-automation-kit](https://github.com/stqnbapxao-source/structmint-b2b-automation-kit) - MIT-licensed Streamable HTTP and zero-dependency `npx` MCP server (`#mcp-v1.2.0`) + Agent Skill that ingests scanned/rotated PDFs, receipts, and audio/podcast RSS feeds directly into RAG-ready Markdown chunks with deterministic reading-order recovery (`Scanned PDF & Receipt OCR Benchmark` included), backed by Pay-Per-Event Apify Actors with `maxTotalChargeUsd` spend caps.

- [wellbrief](https://github.com/B0yko/wellbrief) - Offline-first Python RAG application for mapped drilling reports, with computed figures, citation and number checks, and deterministic fallback when LLM narration fails verification. Apache-2.0; includes a synthetic demo, not field-validation evidence.
- [ApeRAG](https://github.com/apecloud/ApeRAG) - Open-source (Apache-2.0) GraphRAG and hybrid retrieval knowledge base combining vector, full-text, entity-normalized knowledge graph, summary, and vision indexing, with MinerU document parsing and a built-in MCP server. Open-source core of [ApeMind](https://apemind.ai/).
- [AnchorDoc](https://github.com/ryanvii/AnchorDoc) - Zero-LLM structural indexing, progressive long-PDF navigation, and deterministic claim verification for AI agents (verifies verbatim quotes, cell-bound numeric operands, and symbolic formulas against the source PDF; 85.3% E2E / 96.0% metrics on FinanceBench 150, 0-API-key MCP server). Apache-2.0. [Zenodo DOI](https://doi.org/10.5281/zenodo.24453581).
- [gliner-neuro-symbolic-extractor](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor) - Single-pass INT8 ONNX joint NER and relation extractor (Python and standalone Java 17+) that extracts typed entities, directed triples, and W3C Schema.org JSON-LD `@graph` payloads via verbatim `[startChar:endChar]` character-offset span slicing for deterministic GraphRAG and structured document ingestion on CPU. Apache-2.0 licensed.
- [ColdMemory](https://github.com/ColdStack-dev/coldstack) - Local-first, zero-dependency Python MCP memory server and CLI that compiles plain Markdown folders and Obsidian vaults into an indexed local store with live file:line citations, keyed decision overrides (`--why-not`), secret redaction, no LLM calls at ingest, and instant `rm` forget. Apache-2.0.
- [Forgetless](https://github.com/pzzaworks/forgetless) - Rust library that fits retrieved documents and other large inputs into an LLM token budget before generation: it chunks and deduplicates content, scores chunks against the query with local embeddings, and keeps the highest-priority ones. MIT licensed.
- [cocomem](https://github.com/cocoindex-io/cocomem) - Local full-text retrieval over coding-agent session history: indexes the logs Claude Code, Codex, Gemini CLI, opencode and Cursor already write into one SQLite file (FTS5 plus read-only SQL), with no LLM and no embeddings, and serves search and read to the agent through a CLI, a stdio MCP server and a skill. Apache-2.0.
- [cocoindex-code](https://github.com/cocoindex-io/cocoindex-code) - Semantic code retrieval for coding agents: the `ccc` CLI chunks a repository by syntax with tree-sitter, embeds the chunks with a local model or a cloud provider into sqlite-vec, re-indexes incrementally, and serves search through a CLI, an agent skill and a stdio MCP server. Apache-2.0.
- [Sophon MCP](https://github.com/Sophon-LLC/sophon-mcp) - Read-only, zero-dependency MIT MCP server (stdio and Streamable HTTP; Official MCP Registry `io.github.Sophon-LLC/sophon-mcp`) for offline pre-ingestion auditing of PDF black-box redactions and `/Info` + XMP metadata leaks via a single-pass O(N) `/FlateDecode` stream scanner (`node:zlib`), preventing unredacted text from silently entering RAG chunks, plus OOXML fidelity fixture and 16-benchmark voice-agent dataset lookups. MIT.
- [Free LLM API Hub](https://github.com/pacocartones/free-llm-api-hub) - MIT-licensed dataset of free API tiers for LLMs and for the other models a RAG pipeline calls (embeddings, rerank, OCR); each provider entry is dated and links the provider's own docs, and it ships a JSON API and an MCP server. Useful for prototyping retrieval and generation at no cost.
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) - Open CC BY 4.0 multilingual medical knowledge directory (8 live site editions + 7 gateway locales, 961 A–Z topics) paired with a zero-auth Streamable HTTP Remote MCP server (`https://healthvietnam.com/mcp` exposing 12 read-only tools for multilingual search, medical knowledge graph traversal, 60 validated clinical calculators, 52 health quiz methodologies, and 134,700+ Vietnam medical facilities), `/api/search.json` & `/api/graph.json` endpoints, and 5 `SKILL.md` agent skills.
- [the-eye-citation-mcp](https://github.com/lewis-hue/the-eye-citation-mcp) - Zero-dependency Python stdio MCP server (MIT, no API keys) for grounding and verifying academic citations in RAG and deep-research pipelines: resolves DOIs live against Crossref and OpenAlex, flags fabricated or retracted papers and author/year metadata drift across Markdown, BibTeX, and LaTeX drafts, and formats verified APA 7th, IEEE, and BibTeX references.
- [dm-rag-gate](https://github.com/decisionmodels/dm-rag-gate) - MIT-licensed, zero-dependency Python and TypeScript SDK + LangChain/LlamaIndex citation gate for verifying drafted RAG answers sentence-by-sentence against retrieved passages (`supported`, `contradicted`, `unsupported` probabilities and `send` / `regenerate` / `escalate` routing) using deterministic URL/quote checks paired with EU-TEE `reax-1.5`; includes a reproducible 50-case bilingual (EN/DE) evaluation suite and login-free browser checker at [evidence.decisionmodels.io](https://evidence.decisionmodels.io).

- [Knovum](https://github.com/madebyzan/knovum) - Local-first desktop knowledge workspace for macOS and Windows that indexes notes, PDFs, images, audio and video on the machine with whisper.cpp transcription, PP-OCR and a local Qwen3 embedding model in LanceDB, then serves hybrid retrieval to outside agents over a loopback MCP server where every passage carries a citation id and a hit is flagged stale once its source changes. MIT licensed.
- [Spacebit Private RAG GPU & TCO Estimator](https://space-bit.com/tools/rag-cost-estimator/) - Free, zero-login browser calculator and MIT-licensed zero-dependency Python CLI ([aiot-production-kit](https://github.com/bobobo2026/aiot-production-kit)) for sizing production private RAG VRAM (model weights, 4K-32K concurrent KV-cache, local BGE-M3/reranker, +12 GB VLM table OCR), HNSW vector RAM, and 36-month on-prem vs. VPC vs. hybrid TCO, paired with a pre-retrieval RBAC tool-use guard.
- [sec-edgar-arxiv-rag-mcp](https://github.com/yy3350008-lgtm/sec-edgar-arxiv-rag-mcp) - Zero-API-key Python CLI and stdio MCP server for US-GAAP SEC EDGAR 10-K/10-Q/8-K XBRL fundamentals, peer financial comparisons, and section-aware filing Markdown alongside arXiv, PubMed, and OpenAlex RAG chunks (with offline `--demo`). MIT licensed.
- [Supposing](https://github.com/simulplatform-ai/supposing) - Open-source (Apache-2.0) Python library and CLI that ranks retrieved chunks, reranker outputs or answers by pairwise LLM-judge comparisons against a rubric written in plain words, with no relevance labels needed, and puts a confidence interval on every rank. Also runs as a GitHub Action, in pytest and as an MCP server.
- [CrawlBench](https://github.com/eejhongxin/crawlbench) - Open-source 20-URL benchmark and cost calculator ([crawlbench.dev](https://crawlbench.dev)) comparing web-to-Markdown APIs and crawlers (Firecrawl, Scrapfly, ScrapingBee, Apify, Jina Reader, Tavily Extract, Bright Data, and self-hosted Crawl4AI) on pass rate, latency, token savings, table/code structure fidelity, and JS/stealth billing multipliers. MIT licensed.
- [llama-index-readers-transcriptfetch](https://github.com/TranscriptFetch/llama-index-readers-transcriptfetch) - MIT-licensed LlamaIndex reader that loads YouTube, TikTok and Instagram transcripts, from one video to whole channels, as Documents, optionally split into chunks that link to the moment each one starts.
- [Advanced Hybrid RAG Engine](https://github.com/ShashankS1011/advanced-hybrid-rag) - MIT-licensed hybrid retrieval engine combining compound-token BM25, isolated ChromaDB dense search, Reciprocal Rank Fusion, and FlashRank cross-encoder reranking with citation verification, FastAPI SSE API, Streamlit UI, stdio MCP server, Groq/Ollama/OpenAI-compatible providers, and a CPU-only Recall@K/MRR/NDCG evaluation suite.
- [Mirabase](https://github.com/mirabase/mirabase) - Self-hosted retrieval and memory layer for agents: it indexes every version of a file for full-text and semantic search, tables included, extracts memories that cite the source version and sentence, and compiles one cited context pack per task within a token budget, over MCP, REST and SDKs. Apache-2.0.
- [FinHot](https://finhot.wangdada8208.xyz/en/agent) - Free, no-auth bilingual (EN/ZH) financial news retrieval layer for RAG pipelines and AI agents, exposing a read-only Streamable HTTP Remote MCP server (`https://finhot.wangdada8208.xyz/api/mcp`, 7 tools including search, latest, hot topics, story detail, and daily/weekly/monthly digests), OpenAPI 3.1 REST API (`/openapi-v1.json`), RSS feeds, and `llms.txt`. Free closed-source hosted backend; MIT-licensed docs and smoke tests at [wangdada8208/finhot-mcp](https://github.com/wangdada8208/finhot-mcp).
## Workshops and Tutorials
- [Agent Shadow Brain](https://github.com/theihtisham/agent-shadow-brain) - Self-evolving AI coding intelligence with infinite memory (TurboQuant), genetic algorithm self-evolution, predictive bug detection, PageRank knowledge graphs, swarm intelligence, and adversarial defense.
- [Omni Skills Forge](https://github.com/theihtisham/omni-skills-forge) - 50,000+ curated AI agent skills for Claude Code, Cursor, Copilot, Windsurf, Cline. Visual dashboard, one-click install, skill doctor, auto-update.
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - 35+ runnable Jupyter-notebook tutorials covering advanced RAG techniques: chunking, query transformation/HyDE, reranking, self-RAG, graph RAG, and evaluation.
- [SystemBlocks Interactive RAG & Vector Simulators](https://systemblocks.dev/learn/rag-pipeline) - Free, zero-login interactive browser simulations covering end-to-end RAG pipelines, BM25 + dense hybrid search and cross-encoder reranking, GraphRAG triplet traversal, HNSW and IVF vector indexing, query transformation, and semantic caching.
- [PageVM](https://github.com/yichen11818/pagevm) - Zero-chunk, zero-vector virtual memory engine and 17-tool MCP server in pure Rust (MIT, ~7.5 MiB single binary). Compresses corpora into a lossless FM-Index self-index (~39–42% of raw size, SHA-256 verified export) with demand-paged `mmap` structural page tables (1.8–2.8 ms open), microsecond `O(|pattern|)` exact/CJK search, verbatim quote verification, built-in `.docx` extraction, and MemR³ context GC.
**Personalized Generative AI**  
*Zheng Chen, Ziyan Jiang, Fan Yang, Zhankui He, Yupeng Hou, Eunah Cho, Julian McAuley, Aram Galstyan, Xiaohua Hu, Jie Yang*  
CIKM 23 – Oct 2023 [[link](https://sites.google.com/view/pgai2023/home)]

**First Workshop on Recommendation with Generative Models**  
*Wenjie Wang, Yong Liu, Yang Zhang, Weiwen Liu, Fuli Feng, Xiangnan He, Aixin Sun*  
CIKM 23 – Oct 2023 [[link](https://rgm-cikm23.github.io/)]

**First Workshop on Generative Information Retrieval**  
*Gabriel Bénédict, Ruqing Zhang, Donald Metzler*  
SIGIR 23 – Jul 2023 [[link](https://coda.io/@sigir/gen-ir)]

**Retrieval-based Language Models and Applications**  
*Akari Asai,	Sewon Min,	Zexuan Zhong,	Danqi Chen*  
ACL 23 – Jul 2023 [[link](https://acl2023-retrieval-lm.github.io/)]

**Become a Generative AI Developer**
*Richie Cotton, Olivier Mertens, Korey Stegared-Pace, James Briggs, Vincent Vankrunkelsven, Alara Dirik, Jacob Marquez, Priyanka Asnani*
DataCamp [[link](https://www.datacamp.com/ai-code-alongs)]

## Books

**Build a Large Language Model (From Scratch)**  
*Sebastian Raschka*  
Manning Publications - Sep 2024 [[link](https://www.manning.com/books/build-a-large-language-model-from-scratch)]

**Build a Reasoning Model (From Scratch)**  
*Sebastian Raschka*  
Manning Publications - Aug 2025 [[link](https://www.manning.com/books/build-a-reasoning-model-from-scratch)]

**Retrieval Augmented Generation, The Seminal Papers**  
*Ben Auffarth*  
Manning Publications - Mar 2026 [[link](https://www.manning.com/books/retrieval-augmented-generation-the-seminal-papers)]

**A Simple Guide to Retrieval Augmented Generation**  
*Abhinav Kimothi*  
Manning Publications - Jun 2025 [[link](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation)]

**Build an Advanced RAG Application (From Scratch)**  
*Hamza Farooq*  
Manning Publications - Oct 2024 [[link](https://www.manning.com/books/build-an-advanced-rag-application-from-scratch)]

**Enterprise RAG**  
*Tyler Suard and Darshil Modi*  
Manning Publications - Mar 2025 [[link](https://www.manning.com/books/enterprise-rag)]

**Essential GraphRAG**  
*"Tomaž Bratanič and Oskar Hane"*  
Manning Publications - Jul 2025 [[link](https://www.manning.com/books/essential-graphrag)]

**Advanced RAG Patterns** (Free eBook)  
*Future AGI* [[link](https://futureagi.com/ebooks/advanced-rag-patterns/)]

**The Agentic RAG Playbook** (Free eBook)  
*Future AGI* [[link](https://futureagi.com/ebooks/mastering-agentic-rag/)]

**Mastering AI Agent Evaluation** (Free eBook)  
*Future AGI* [[link](https://futureagi.com/mastering-ai-agent-evaluation)]

**Building LLM Applications with DSPy**  
*Serj Smorodinsky and William Brett Kennedy*  
Manning Publications - May 2026 [[link](https://www.manning.com/books/building-llm-applications-with-dspy)]

**RAG Made Simple: The Complete Visual Guide to Retrieval-Augmented Generation**  
*Nir Diamant*  
DiamantAI - 2025 [[link](https://diamant-ai.com/rag-made-simple)]

**Understanding Modern LLM Systems: A Field Guide to RAG, Agents, and Beyond** (Free eBook)  
*koe*  
[[link](https://llmknowledge.pages.dev)]

**The AI Engineer's Field Guide** (Free eBook)  
*Purple Maple (王紫楓)*  
Free 10-chapter online handbook covering hybrid BM25 + vector RAG, RRF reranking, FSM AI agents, MCP, evaluation, and tested Python 3.12 Colab notebooks [[link](https://ai-purplemaple.com/learn/en/books/ai-engineering/)]

# Papers 

## Survey and Benchmark 

**Benchmarking Large Language Models in Retrieval-Augmented Generation** \
*Jiawei Chen, Hongyu Lin, Xianpei Han, Le Sun* \
arXiv 2023. [[Paper](https://arxiv.org/abs/2309.01431)][[Github](https://github.com/chen700564/RGB)] \
4 Sep 2023 

**ESGenius: Benchmarking LLMs on Environmental, Social, and Governance (ESG) and Sustainability Knowledge** \
*Chaoyue He, Xin Zhou, et al.* \
EMNLP 2025. [[Paper](https://aclanthology.org/2025.emnlp-main.739/)][[Github](https://github.com/ANGEL-NTU/ESGenius)][[Dataset](https://huggingface.co/datasets/cy0307/ESGenius)] \
2 Jun 2025 

**ScIRGen: Synthesize Realistic and Large-Scale RAG Dataset for Scientific Research** \
*Junyong Lin, Lu Dai, Ruiqian Han, Yijie Sui, Ruilin Wang, Xingliang Sun, Qinglin Wu, Min Feng, Hao Liu, Hui Xiong* \
KDD 2025. [[Paper](https://arxiv.org/abs/2506.11117)][[Github](https://github.com/ScIRGen/ScIRGen)] \
9 Jun 2025

**LLM-Oriented Information Retrieval: A Denoising-First Perspective** \
*Lu Dai, Liang Sun, Fanpu Cao, Ziyang Rao, Cehao Yang, Hao Liu, Hui Xiong* \
SIGIR 2026. [[Paper](https://arxiv.org/abs/2605.00505)] \
1 May 2026

**MultiHaystack: Benchmarking Multimodal Retrieval and Reasoning over 40K Images, Videos, and Documents** \
*Dannong Xu, Zhongyu Yang, Jun Chen, Yingfang Yuan, Ming Hu, Lei Sun, Luc Van Gool, Danda Pani Paudel, Chun-Mei Feng* \
ECCV 2026. [[Paper](https://arxiv.org/abs/2603.05697)][[Github](https://github.com/Danielxu0208/MultiHaystack)][[Dataset](https://huggingface.co/datasets/DanielXu0208/MultiHaystack_Full)] \
5 Mar 2026

 
## Retrieval-enhanced LLMs

<!-- 
**Active Retrieval Augmented Generation** \
*Zhengbao Jiang, Frank F. Xu, Luyu Gao, Zhiqing Sun, Qian Liu, Jane Dwivedi-Yu, Yiming Yang, Jamie Callan, Graham Neubig* \
EMNLP 2023 - May 2023 [[Paper](https://arxiv.org/abs/2305.06983)][[Github](https://github.com/jzbjyb/flare)] \
 -->

**SPARK: Adaptive Parametric Knowledge Participation for Faithful Retrieval-Augmented Generation** \
*Ruochang Li, Pengcheng Huang, Zhenghao Liu, Yukun Yan, Huiyuan Xie, Yu Gu, Ge Yu, Maosong Sun* \
arXiv - Jun 2026 [[Paper](https://arxiv.org/abs/2606.27786)][[Github](https://github.com/OpenBMB/SPARK)]

**ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation** \
*Pengcheng Huang, Zhenghao Liu, Yukun Yan, Haiyan Zhao, Xiaoyuan Yi, Hao Chen, Zhiyuan Liu, Maosong Sun, Tong Xiao, Ge Yu, Chenyan Xiong* \
NeurIPS 2025 - Feb 2025 [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/90d1e515d74686ad148b469a3cecbbaa-Abstract-Conference.html)][[arXiv](https://arxiv.org/abs/2502.15543)][[Github](https://github.com/OpenBMB/ParamMute)]

**Improving Retrieval Augmented Language Model with Self-Reasoning** \
Yuan Xia, Jingbo Zhou, Zhenhui Shi, Jun Chen, Haifeng Huang \  
AAAI 25 – Mar 2025 [[paper](https://arxiv.org/abs/2407.19813)]

**Adaptive Retrieval without Self-Knowledge? Bringing Uncertainty Back Home**  \
Viktor Moskvoretskii, Maria Lysyuk, Mikhail Salnikov, Nikolay Ivanov, Sergey Pletenev, Daria Galimzianova, Nikita Krayko, Vasily Konovalov, Irina Nikishina, Alexander Panchenko \
arxiv – Jan 2025 [[paper](https://arxiv.org/abs/2501.12835)]
 
**DFA-RAG: Conversational Semantic Router for Large Language Model with Definite Finite Automaton**  \
Yiyou Sun, Junjie Hu, Wei Cheng, Haifeng Chen \
ICML 24 – Feb 2024 [[paper](https://arxiv.org/abs/2402.04411)]

**Chain-of-Note: Enhancing Robustness in Retrieval-Augmented Language Models** \
*Wenhao Yu, Hongming Zhang, Xiaoman Pan, Kaixin Ma, Hongwei Wang, Dong Yu* \
arxiv - Nov 2023 [[Paper](https://arxiv.org/abs/2311.09210)] 

**REST: Retrieval-Based Speculative Decoding** \
*Zhenyu He, Zexuan Zhong, Tianle Cai, Jason D Lee, Di He* \
arXiv - Nov 2023 [[Paper](https://arxiv.org/abs/2311.08252)][[Github](https://github.com/fasterdecoding/rest)]


**Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection**  
*Anonymous*  
ICLR 24 – Oct 2023 [[paper](https://openreview.net/forum?id=hSyW5go0v8)]

**Self-Knowledge Guided Retrieval Augmentation for Large Language Models** \
*Yile Wang, Peng Li, Maosong Sun, Yang Liu* \
arXiv - Oct 2023 [[Ppaer](https://arxiv.org/abs/2310.05002)]


**Retrieval meets Long Context Large Language Models** \
*Peng Xu, Wei Ping, Xianchao Wu, Lawrence McAfee, Chen Zhu, Zihan Liu, Sandeep Subramanian, Evelina Bakhturina, Mohammad Shoeybi, Bryan Catanzaro* \
arxiv - Oct 2023 [[Paper](https://arxiv.org/abs/2310.03025)]


**DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines**  
*Omar Khattab, Arnav Singhvi, Paridhi Maheshwari, Zhiyuan Zhang, Keshav Santhanam, Sri Vardhamanan, Saiful Haq, Ashutosh Sharma, Thomas T. Joshi, Hanna Moazam, Heather Miller, Matei Zaharia, Christopher Potts*  
arXiv – Oct 2023 [[paper](https://arxiv.org/abs/2310.03714)] [[code](https://github.com/stanfordnlp/dspy)]

**Adaptive Chameleon  or Stubborn Sloth: Revealing the Behavior of Large Language Models in Knowledge Conflicts**  
*Jian Xie, Kai Zhang, Jiangjie Chen, Renze Lou, Yu Su*  
ICLR 24 – May 2023 [[paper](https://arxiv.org/abs/2305.13300)] [[code](https://github.com/OSU-NLP-Group/LLM-Knowledge-Conflict)]

**Active Retrieval Augmented Generation**  
*Zhengbao Jiang, Frank F. Xu, Luyu Gao, Zhiqing Sun, Qian Liu, Jane Dwivedi-Yu, Yiming Yang, Jamie Callan, Graham Neubig*  
arXiv – May 2023 [[paper](https://arxiv.org/abs/2305.06983)] [[code](https://github.com/jzbjyb/FLARE)]


**REPLUG: Retrieval-Augmented Black-Box Language Models**  
*Weijia Shi, Sewon Min, Michihiro Yasunaga, Minjoon Seo, Rich James, Mike Lewis, Luke Zettlemoyer, Wen-tau Yih*  
arXiv – Jan 2023 [[paper](https://arxiv.org/abs/2301.12652)]


**Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** 
*Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela* 
NeurIPS 2020 - May 2020 [[Paper](https://arxiv.org/abs/2005.11401)]



## RAG Instruction Tuning 

**RA-DIT: Retrieval-Augmented Dual Instruction Tuning**  
*Anonymous*  
ICLR 24 – Oct 23 [[paper](https://openreview.net/forum?id=22OTbutug9)]

**InstructRetro: Instruction Tuning post Retrieval-Augmented Pretraining**  
*Boxin Wang, Wei Ping, Lawrence McAfee, Peng Xu, Bo Li, Mohammad Shoeybi, Bryan Catanzaro* \
arXiv -  Oct 23 [[paper](https://openreview.net/forum?id=4stB7DFLp6)]


## RAG In-Context Learning 

**In-Context Retrieval-Augmented Language Models**  
*Ori Ram, Yoav Levine, Itay Dalmedigos, Dor Muhlgay, Amnon Shashua, Kevin Leyton-Brown, Yoav Shoham*  
AI21 Labs – Jan 2023 [[paper](https://uploads-ssl.webflow.com/60fd4503684b466578c0d307/63c6c20dec4479564db21819_NEW_In_Context_Retrieval_Augmented_Language_Models.pdf)] [[code](https://github.com/AI21Labs/in-context-ralm)]


## RAG Embeddings 

**Correcting Mean Bias in Text Embeddings: A Refined Renormalization with Training-Free Improvements on MMTEB** \
*Xingyu Ren, Youran Sun, Haoyu Liang* \
arXiv - Nov 2025 [[Paper](https://arxiv.org/abs/2511.11041)] - Training-free correction for sentence embeddings. It projects each embedding off the shared mean direction and improves 29 of 38 MMTEB models.

**Jailbreaking LLMs' Safeguard with Universal Magic Words for Text Embedding Models** \
*Haoyu Liang, Youran Sun, Yunfeng Cai, Jun Zhu, Bo Zhang* \
arXiv - Jan 2025 [[Paper](https://arxiv.org/abs/2501.18280)] - Uses the bias direction of text embeddings to find universal suffixes. The suffixes change embedding similarity and bypass embedding-based safeguards.

**FreeRet: MLLMs as Training-Free Retrievers** \
*Yuhan Zhu, Xiangyu Zeng, Chenting Wang, Xinhao Li, Chunxu Liu, Yicheng Xu, Ziang Yan, Yi Wang, Limin Wang* \
ICML 2026 [[Paper](https://arxiv.org/abs/2509.24621)][[Github](https://github.com/MCG-NJU/FreeRet)] - Training-free multimodal embeddings and retrieval with multiple-choice reranking; a retrieval component for multimodal pipelines.

**ReinPool: Reinforcement Learning Pooling Multi-Vector Embeddings for Retrieval System** \
*Sungguk Cha, DongWook Kim, Mintae Kim, Youngsub Han, Byoung-Ki Jeon, Sangyeob Lee* \
arXiv - Jan 2026 [[Paper](https://arxiv.org/abs/2601.07125)]

**Improve Dense Passage Retrieval with Entailment Tuning** \
*Lu Dai, Hao Liu, Hui Xiong* \
EMNLP 2024 - Oct 2024 [[Paper](https://arxiv.org/abs/2410.15801)] [[Code](https://github.com/stellaludai/EntailmentTuning)]

**RegaVAE: A Retrieval-Augmented Gaussian Mixture Variational Auto-Encoder for Language Modeling** \
*Jingcheng Deng, Liang Pang, Huawei Shen, Xueqi Cheng* \
EMNLP 2023 - Oct 2023 [[Paper](https://arxiv.org/abs/2310.10567)][[Github](https://github.com/TrustedLLM/RegaVAE)] 

**Text Embeddings Reveal (Almost) As Much As Text** \
*John X. Morris, Volodymyr Kuleshov, Vitaly Shmatikov, Alexander M. Rush*  \
EMNLP 2023 - Oct 2023 [[Paper](https://arxiv.org/abs/2310.06816?ref=upstract.com)][[Github](https://github.com/jxmorris12/vec2text)] 

**Jina Embeddings 2: 8192-Token General-Purpose Text Embeddings for Long Documents** \
*Michael Günther, Jackmin Ong, Isabelle Mohr, Alaeddine Abdessalem, Tanguy Abel, Mohammad Kalim Akram, Susana Guzman, Georgios Mastrapas, Saba Sturua, Bo Wang, Maximilian Werk, Nan Wang, Han Xiao* \
arXiv - Oct 2023. [[Paper](https://arxiv.org/abs/2310.19923)][[Model](https://huggingface.co/jinaai/jina-embeddings-v2-small-en)] 

**verbatim-citation-gate: Deterministic Verbatim Check for LLM Citations** \n*Palo Alto AI Research Lab* [[Github](https://github.com/Palo-Alto-AI-Research-Lab/verbatim-citation-gate)] - Checks whether a quoted span actually appears in the document the model cited, before any judge model runs. Zero model calls, no API keys, framework-agnostic; Unicode-aware normalization so non-Latin quotes are checked, not silently dropped. Returns found / misattributed / not_found and fails closed on malformed input. It verifies verbatim overlap only: it does not judge whether the cited passage supports the claim. MIT-licensed.

**EmbedGuard: Cross-Layer Detection and Provenance Attestation for Adversarial Embedding Attacks in RAG Systems** \
*Neeraj Patty* \
IJCESEN 2026. [[Paper](https://doi.org/10.22399/ijcesen.4869)][[Github](https://github.com/neerazz/embedguard)] - MIT-licensed defense operating across embedding generation, retrieval, and generation layers with cryptographic provenance attestation.

## RAG Simulators

**KAUCUS: Knowledge Augmented User Simulators for Training Language Model Assistants** \
*Kaustubh D. Dhole* \
Simulation of Conversational Intelligence in Chat, EACL 2024 [[Paper](https://arxiv.org/abs/2401.16454)]

## RAG Search

- [Not Human Search](https://nothumansearch.ai) - Search engine and MCP server for discovering AI-native tools. 8,600+ sites indexed with agentic capability scoring. Useful for RAG pipelines that need to discover and integrate AI tools.
- [Superhighway](https://superhighway.walls.sh) - Web search API for RAG pipelines and AI agents — live web search, news, images, scrape, and one-call deep research (search + read top pages). Pay per call via x402/USDC (no signup) or free API key. MCP-compatible: `npx -y superhighway-mcp`.
- [Desearch Web Search API](https://www.desearch.ai/docs/api-reference/get-web) - Web search API for RAG pipelines that returns page titles, source URLs, and snippets when available.
- [Zoom Search](https://github.com/goofrey/zoom-search) - Open-source MCP search and evidence toolkit for RAG pipelines and AI agents, with query rewriting, multi-provider retrieval, cited answers, and quality, latency, and cost evaluation.
- [RAG World](https://ragworld.org) - Open registry of 69 named RAG technologies, each mapped onto a 28-dimension configuration schema with compatibility constraints, and each carrying a maturity level derived from collected evidence by a deterministic rule. Published as JSON under CC BY 4.0, updated weekly, DOI 10.5281/zenodo.21943978.
- [Stipple](https://www.stipple.sh) - Hosted MCP document-trust gate for RAG pipelines: forensic authenticity signals on ingested documents (risk bands + per-signal tamper evidence), grounded field extraction (missing values abstain as `not_found` rather than hallucinating), and AI-written-text detection. Filter tampered or synthetic sources before they enter the index. Free anonymous tier; [GitHub](https://github.com/Sketchjar/stipple-mcp).
- [SpecStream](https://specstream.ai) - Live web data engine offering Web Search API ($1/1,000 fast), Extract API ($0.80/1,000), structured Deep Search, and hosted MCP server.
- [Keenable](https://docs.keenable.ai) - Web search and page fetch API for RAG pipelines and AI agents: ranked results with URLs and snippets, and pages returned as clean markdown. Python and TypeScript SDKs, a CLI, and a hosted MCP server.
- [WikiVectors](https://wikivectors.com) - Hourly-fresh English Wikipedia search, cited answers, infobox facts, tables, and change feed for RAG pipelines and AI agents, with revision permalinks (CC BY-SA 4.0). Hybrid dense + lexical + reranked retrieval, Python/JS/Go SDKs, LangChain/LlamaIndex/Haystack/CrewAI/Dify integrations, and a hosted Streamable HTTP MCP server (`https://wikivectors.com/mcp`, OAuth 2.1 at `/mcp/connect`). 1,000 free calls/month, then $1/1,000 prepaid; [Docs](https://wikivectors.com/docs/mcp).

- [Google Scholar API](https://apify.com/johnvc/google-scholar-api) - Unofficial Google Scholar search on Apify for RAG pipelines and agents: papers with titles, snippets and citation formats, plus author profiles with h-index, as JSON over REST or a hosted MCP server. Pay per request, with a free plan.
- [EdgarProof](https://github.com/l0K1ngg/edgarproof) - Open-source auditable agentic RAG and MCP server for SEC 10-K filings with local hybrid search (BM25 + bge-small RRF), character-span citations, claim-level verification, exact XBRL financial facts routing, and a 126-question golden evaluation set.
- [SearchApi](https://www.searchapi.io/docs/google) - Search API for RAG pipelines and AI agents: Google web results (plus News, Scholar, Maps, Shopping, Jobs and more), Bing, YouTube and Amazon, returned as JSON with titles, URLs and snippets. Also a hosted MCP server at https://www.searchapi.io/mcp.
- [AISearch.sh](https://aisearch.sh/) - Curated developer directory of 34 AI search engines, web-search APIs for agents, RAG search tools, and web crawlers with head-to-head comparisons.
## RAG Long-text and Memory

**EviLoom: Query-Time Evidence Weaving from Multimodal Memory** \
*Dannong Xu, Xinjiang Wang, Jinglu Wang, Zongyu Guo, Yan Lu* \
arXiv - Dec 2026 [[paper](https://arxiv.org/abs/2612.26268)] [[GitHub](https://github.com/Danielxu0208/EviLoom)]

**LLM Orchestration with Geometry-Aware Memory** \
*Dhruv Mojila* \
ICBDML 2026 - Feb 2026 [[paper](https://doi.org/10.1109/ICBDML68582.2026.11544690)] [[GitHub](https://github.com/dhruvmojila/poincare-memory)]

**ComoRAG: A Cognitive-Inspired Memory-Organized RAG for Stateful Long Narrative Reasoning** \                    
*Juyuan Wang, Rongchen Zhao, Wei Wei, Yufeng Wang, Mo Yu, Jie Zhou, Jin Xu, Liyan Xu* \                            
AAAI 2026 - Aug 2025 [[paper](https://arxiv.org/abs/2508.10419)] [[GitHub](https://github.com/EternityJune25/ComoRAG)]

- [Cortex](https://github.com/SKULLFIRE07/cortex-memory) - Persistent AI memory for coding assistants. Auto-captures decisions, patterns, and context. VSCode extension + CLI + MCP server. Free.
- [Agent Brain](https://github.com/kaderosio/agent-brain) - 7-layer cognitive memory system for AI agents with perception gate, dream cycle, and predictive capabilities. Built with FastAPI, PostgreSQL/pgvector. Self-hostable.
- [Statewave](https://github.com/smaramwbc/statewave) - Open-source memory runtime for AI agents. Compiles events into deterministic, provenance-tagged context bundles instead of query-time retrieval. Apache-2.0, self-hostable on Postgres + pgvector.

- [ChronoWeave](https://github.com/antofallea/ChronoWeave) - Zero-dependency Python pluggable vector index, LangChain-compatible retriever, and stdio MCP server for temporal & evidence-aware RAG and agent memory (semantic similarity + exponential recency + correlated-source-group capping + fsync'd JSONL WAL + optional FAISS). MIT. [Interactive Playground](https://antofallea.github.io/ChronoWeave/).
**HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models** \
*Bernal Jiménez Gutiérrez, Yiheng Shu, Yu Gu, Michihiro Yasunaga, Yu Su* \
arXiv - May 2024 [[paper](https://arxiv.org/abs/2405.14831)] [[GitHub](https://github.com/OSU-NLP-Group/HippoRAG)]

**Understanding Retrieval Augmentation for Long-Form Question Answering** \
*Hung-Ting Chen, Fangyuan Xu, Shane A. Arora, Eunsol Choi* \
arXiv - Oct 2023 [[Paper](https://arxiv.org/abs/2310.12150)]

## RAG Evaluation

**AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?** \
*Sungguk Cha* \
arXiv - Dec 2026 [[Paper](https://arxiv.org/abs/2612.30293)] [[Code](https://huggingface.co/datasets/sungguk/aicc-bench/tree/main/scripts)] [[Data](https://huggingface.co/datasets/sungguk/aicc-bench)]

**Retrieval Augmented Generation Compositionality** \
*Ido Levy, Segev Shlomov, Leshem Choshen* \
arXiv - Oct 2026 [[Paper](https://arxiv.org/abs/2610.29722)] [[Code](https://github.com/dolev31/lasagna)]

**Do Current Retrievers Cover All the Evidence? A Controlled Study of Conjunctive Cross-Page Retrieval** \
*Sungguk Cha, DongWook Kim, Mintae Kim, Youngsub Han, Byoung-Ki Jeon, Sangyeob Lee* \
arXiv - Jul 2026 [[Paper](https://arxiv.org/abs/2607.24165)] [[Code](https://github.com/sunggukcha/n_clue)]

**SePer: Measure Retrieval Utility Through The Lens Of Semantic Perplexity Reduction** \
*Lu Dai, Yijie Xu, Jinhui Ye, Hao Liu, Hui Xiong* \
ICLR 2025 - Mar 2025 [[Paper](https://arxiv.org/abs/2503.01478)] [[Code](https://github.com/sepermetric/seper)]

**ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems** \
*Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia* \
arXiv - Nov 2023. [[Paper](https://arxiv.org/abs/2311.09476)] [[Github](https://github.com/stanford-futuredata/ares)]

**Evaluation and Alignment, The Seminal Papers** \
*Hanchung Leea* \
Manning - Mar 2026. [[Book](https://www.manning.com/books/evaluation-and-alignment-the-seminal-papers)] 

**ai-evaluation: Open-Source LLM/RAG Evaluation Framework** \
*Future AGI* [[Github](https://github.com/future-agi/ai-evaluation)] - 50+ metrics, LLM-as-Judge, guardrail scanners (jailbreak, PII, injection), and AutoEval pipelines with CI/CD support.

**EmbedGuard: Cross-Layer Detection and Provenance Attestation for Adversarial Embedding Attacks in RAG Systems** \
*Neeraj Patty* \
IJCESEN 2026. [[Paper](https://doi.org/10.22399/ijcesen.4869)][[Github](https://github.com/neerazz/embedguard)] - Evaluates and defends RAG pipelines against adversarial embedding attacks via cross-layer detection and cryptographic provenance attestation. MIT-licensed.

**Over-Searching in Search-Augmented Large Language Models** \
*Roy Xie, Deepak Gopinath, David Qiu, Dong Lin, Haitian Sun, Saloni Potdar, Bhuwan Dhingra* \
EACL 2026. [[Paper](https://arxiv.org/abs/2601.05503)][[ACL Anthology](https://aclanthology.org/2026.eacl-long.361/)][[Github](https://github.com/apple/ml-over-searching)] - Systematically evaluates unnecessary search invocation in search-augmented LLMs across query types, model families, retrieval noise, and multi-turn conversations, introducing the Tokens Per Correctness (TPC) metric and OverSearchQA benchmark.


## RAG Optimization

**Ontology-RAG: Zero-LLM-Index Subject–Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning** \
*Qunhui Zhang* \
arXiv - Dec 2026 [[Paper](https://arxiv.org/abs/2612.05414)][[Github](https://github.com/WillCaptain/Ontology-RAG)]

**Hi-Q: Hierarchical Evidence-guided Query Refinement for Multi-Hop Question Answering** \
*Jueun Kim, Sungho Park, Wook-Shin Han* \
NeurIPS 2026 - Aug 2026 [[Paper](https://arxiv.org/abs/2608.30468)][[Github](https://github.com/juevn/Hi-Q)][[Project](https://hi-q-project.github.io/)]

**CompRank: Efficient LLM Reranking via Token-Level Compression and Decoding-Free Scoring** \
*Xuan Lu, Haohang Huang, Yingqi Fan, Junlong Tong, Yuxuan Zhang, Ping Nie, Rui Meng, Xiaoyu Shen* \
arXiv - Jun 2026 [[Paper](https://arxiv.org/abs/2606.11700)]

**Annotation-Free Reinforcement Learning Query Rewriting via Verifiable Search Reward** \
*Sungguk Cha, DongWook Kim, Taeseung Hahn, Mintae Kim, Youngsub Han, Byoung-Ki Jeon* \
arXiv - Jul 2025 [[Paper](https://arxiv.org/abs/2507.23242)]

**ExpandR: Teaching Dense Retrievers Beyond Queries with LLM Guidance** \
*Sijia Yao, Pengcheng Huang, Zhenghao Liu, Yu Gu, Yukun Yan, Shi Yu, Ge Yu* \
EMNLP 2025 - Feb 2025 [[Paper](https://aclanthology.org/2025.emnlp-main.963/)][[Github](https://github.com/NEUIR/ExpandR)]

**Enhancing Retrieval and Managing Retrieval: A Four-Module Synergy for Improved Quality and Efficiency in RAG Systems** \
*Yunxiao Shi, Xing Zi, Zijing Shi, Haimin Zhang, Qiang Wu, Min Xu* \
ECAI 2024 [[Paper](https://arxiv.org/abs/2407.10670)][[DOI](https://doi.org/10.3233/FAIA240748)][[Github](https://github.com/Ancientshi/ERM4)]

**Learning to Filter Context for Retrieval-Augmented Generation** \
*Zhiruo Wang, Jun Araki, Zhengbao Jiang, Md Rizwan Parvez, Graham Neubig* \
arxiv- Nov 2023 [[Paper](https://arxiv.org/abs/2311.08377)][[Github](https://github.com/zorazrw/filco)] 


**Large Language Models Can Be Easily Distracted by Irrelevant Context** \
*Freda Shi, Xinyun Chen, Kanishka Misra, Nathan Scales, David Dohan, Ed Chi, Nathanael Schärli, Denny Zhou* \
ICML 2023 - Jan 2023 [[Paper](https://arxiv.org/abs/2302.00093)][[Github](https://github.com/google-research-datasets/GSM-IC)] 


**Evidentiality-guided Generation for Knowledge-Intensive NLP Tasks** \
*Akari Asai, Matt Gardner, Hannaneh Hajishirzi* \
NAACL 2022 - Dec 2021 [[Paper](https://arxiv.org/abs/2112.08688)][[Github](https://github.com/akariasai/evidentiality_qa)] 

**When Not to Trust Language Models: Investigating Effectiveness of Parametric and Non-Parametric Memories** \
*Alex Mallen, Akari Asai, Victor Zhong, Rajarshi Das, Daniel Khashabi, Hannaneh Hajishirzi* \
ACL 2023 - Dec 2022 [[Paper](https://arxiv.org/abs/2212.10511)][[Github](https://github.com/alextmallen/adaptive-retrieval)] 



## RAG Application

**TagPR: Tag-Guided Process Supervision for Personalization Reasoning in Large Language Models** \
*Song Jin, Juntian Zhang, Ruyu Lyu, Yong Liu, Xun Zhang, Yufei Zhang, Fei Jiang, Guojun Yin, Wei Lin, Rui Yan* \
EMNLP 2026 Main (arXiv first released Sep 2025). [[Paper](https://arxiv.org/abs/2509.23140)]


**Deficiency of Large Language Models in Finance: An Empirical Examination of Hallucination** \
*Haoqiang Kang, Xiao-Yang Liu* \
arXiv - Nov 2023 [[Paper](https://arxiv.org/abs/2311.15548)] 


**Clinfo.ai: An Open-Source Retrieval-Augmented Large Language Model System for Answering Medical Questions using Scientific Literature** \
*Alejandro Lozano, Scott L Fleming, Chia-Chun Chiang, Nigam Shah* \
arXiv - Oct 2023. [[Paper](https://arxiv.org/abs/2310.16146v1)] 

**PEARL: Personalizing Large Language Model Writing Assistants with Generation-Calibrated Retrievers** \
*Sheshera Mysore, Zhuoran Lu, Mengting Wan, Longqi Yang, Steve Menezes, Tina Baghaee, Emmanuel Barajas Gonzalez, Jennifer Neville, Tara Safavi* \
arXiv - Nov 2023. [[Paper](https://arxiv.org/abs/2311.09180)] 

**ScholarCopilot: Training Large Language Models for Academic Writing with Accurate Citations** \
*Yubo Wang, Xueguang Ma, Ping Nie, Huaye Zeng, Zhiheng Lyu, Yuxuan Zhang, Benjamin Schneider, Yi Lu, Xiang Yue, Wenhu Chen* \
COLM 2025 - Apr 2025 [[Paper](https://arxiv.org/abs/2504.00824)] [[Code](https://github.com/TIGER-AI-Lab/ScholarCopilot)]



## RAG for Missing Modalities
**MissRAG: Addressing the Missing Modality Challenge in Multimodal Large Language Models** \
*Vittorio Pipoli, Alessia Saporita, Federico Bolelli, Marcella Cornia, Lorenzo Baraldi, Costantino Grana, Rita Cucchiara, Elisa Ficarra* \
ICCV 2025 - Oct 2025 [[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Pipoli_MissRAG_Addressing_the_Missing_Modality_Challenge_in_Multimodal_Large_Language_ICCV_2025_paper.pdf)] 
