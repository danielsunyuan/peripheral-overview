# Peripheral — Architecture

This document expands on the high-level architecture described in the README.

## System Overview

Peripheral is a multi-stage intelligence pipeline. Raw OSINT sources enter at the ingestion layer and flow through a sequence of independent processing stages until they reach the output layer as structured, source-linked intelligence.

The system follows a two-product architecture:

1. **Internal data engine** — Handles collection, enrichment, storage, and processing. This is where all intelligence is produced.
2. **Public intelligence layer** — Receives curated, source-linked data from the engine via one-way synchronization. This is what end-users interact with.

Data flows in one direction: from the engine to the public layer. The public layer never writes back to the engine.

## Architecture Layers

### 1. Ingestion Layer

Source-specific collectors normalize diverse inputs into a common document schema.

**Supported source types:**
- RSS and Atom feeds
- Web pages (content extraction and scraping)
- Email (IMAP monitoring)
- Messaging platforms (Slack, Telegram)
- Social platforms (Twitter/X, Reddit — on roadmap)
- Video and audio sources (transcription — on roadmap)
- Threat intelligence feeds (MISP)

Each collector is an independent service. Adding a new source type means adding a new collector — existing pipeline stages require no changes.

**Normalization includes:**
- Content extraction and HTML cleaning
- Metadata extraction (author, publication time, language, source URL)
- SHA-256 deduplication hash
- Media download and storage
- Schema normalization to common document format

### 2. NLP and Entity Extraction

Transformer-based models extract structured information from raw text.

**Capabilities:**
- Named entity recognition (people, organizations, locations, custom types)
- Multilingual support across major languages
- Confidence scoring per extracted entity
- Character-level position tracking for provenance
- Zero-shot entity recognition for domain-specific types

Entity extraction operates at the individual document level. Each document's entities are stored independently so that downstream operations (like story clustering) cannot cause entity data loss.

### 3. Story Clustering

Related documents are grouped into stories using a combination of:
- Semantic embedding similarity
- Named entity overlap
- Temporal proximity with decay weighting
- Density-based clustering algorithms

Stories are living objects. When new documents arrive that are semantically related to an existing story, they are assigned to it. Stories grow over time as events develop.

Clustering is incremental — new documents are evaluated against existing clusters without reprocessing the entire corpus.

### 4. Enrichment Pipeline

Multiple enrichment stages run in parallel after clustering:

**Sentiment analysis:**
- Per-document and per-entity sentiment scoring
- Multiple analysis modes (simple classification, aspect-based, multifaceted)
- LLM-backed with support for both commercial and local model backends

**Entity context extraction:**
- Structured 5W1H extraction (Who, What, Where, When, How)
- Semantic role classification for locations (event location vs. mentioned vs. origin vs. destination)
- Foreign-key entity linking to deduplicated master records

**Geolocation inference:**
- Location role classification from text context
- Coordinate resolution for identified locations
- Agentic verification workflows (on roadmap)

**Summarization:**
- Abstractive summary generation per story
- Configurable length and language
- Source attribution preserved in output

**Video and audio transcription (roadmap):**
- Speech-to-text with speaker diarization
- Timestamp-aligned transcripts
- Integration with entity extraction and quote linking pipelines

**Social sentiment overview (roadmap):**
- Platform-level sentiment aggregation (Reddit, Twitter/X)
- Topic and entity-level breakdown
- Engagement-weighted analysis
- Divergence detection between social and traditional media narratives

### 5. Knowledge Graph

Enriched entities and their relationships form a queryable knowledge layer:

- **Entity master records** — Deduplicated people, organizations, and locations with canonical attributes
- **Entity-document links** — Foreign-key relationships connecting entities to every document that mentions them, with rank, confidence, and semantic role metadata
- **Cross-story entity tracking** — The same entity appearing across multiple stories is linked to a single master record, enabling temporal and geographic pattern analysis
- **Temporal context** — Entity relationships are time-stamped, enabling queries like "which organizations were mentioned alongside person X in January"

### 6. Synchronization Layer

A one-way connector synchronizes curated intelligence from the internal engine to the public-facing database:

- Sensitive operational data (credentials, internal notes, processing state) is filtered
- Schemas are transformed for the public consumption model
- Enrichment attributes (entities, sentiment, summaries, geolocation) are preserved
- Entity relationships and provenance links are maintained

### 7. Output Layer

Three interfaces serve intelligence to consumers:

**Web dashboard:**
- Story browsing with entity and sentiment filtering
- Entity tracking across stories and time
- Source-linked evidence for every claim
- Geographic visualization of events

**REST API:**
- Programmatic access to stories, entities, and enrichment data
- Filtered queries by time, entity, location, sentiment, and source
- Pagination, sorting, and full-text search

**MCP server (roadmap):**
- Model Context Protocol interface for AI-native integrations
- Enables AI assistants to search stories, track entities, and access source-linked evidence
- Structured tool definitions for story retrieval, entity lookup, sentiment queries, and source verification

## Processing Model

Pipeline stages communicate through a message broker and shared database. Each stage:

1. Reads documents at its prerequisite status
2. Processes them through its specific logic
3. Writes results back to the database
4. Advances the document status to the next stage

This sequential status model prevents race conditions, enables resumption after failures, and provides clear visibility into processing progress.

**Status progression:**
```
collected → entities_extracted → clustered → enriched → synchronized
```

## Deployment Model

Each pipeline component runs as an independent containerized service:
- Collectors, enrichment bots, and connectors scale independently
- Compute-intensive stages (NLP, embeddings, LLM inference) can run on GPU-equipped nodes
- Lightweight stages (collection, synchronization) run on standard compute
- A message broker distributes work across worker instances

## Agentic Workflows (Roadmap)

Certain tasks benefit from multi-step reasoning rather than single-model inference:

- **Geolocation verification** — An agent combines text analysis, map lookup, satellite imagery references, and cross-source verification to confirm or refute a claimed event location.
- **Media content processing** — An agent processes images and video frames to extract text (OCR), identify objects and locations, and correlate findings with textual sources.
- **Quote and claim tracing** — An agent matches a claim in a news article to its origin in a video transcript, press release, or social post, constructing a provenance chain with timestamps.
- **Cross-platform narrative tracing** — An agent tracks how a story originates on one platform, mutates across others, and surfaces in mainstream media.

These workflows are orchestrated as directed pipelines where each step's output feeds the next, with fallback and verification stages built in.

## Design Constraints

- No single point of failure — each service can restart independently
- No bidirectional data flow between engine and public layer
- No inline model dependencies — models are accessed via HTTP service interfaces
- No manual intervention required for steady-state operation
- No fabricated data — every output traces to a real source
