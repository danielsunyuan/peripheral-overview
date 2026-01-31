# Peripheral — OSINT News Intelligence Platform

Peripheral is an open-source intelligence (OSINT) system that ingests global news media, social platforms, and video sources, then converts raw information into structured, verifiable, source-linked knowledge. Every claim surfaces with its origin. Every entity links back to the articles, transcripts, and posts that mention it. The goal is not to summarize the news — it is to make the information supply chain auditable.

## Problem

- **Fragmented information.** News about a single event is scattered across dozens of outlets, languages, and platforms with no unified view.
- **Sensationalism and editorialization.** Headlines diverge from source material. Context is stripped. Nuance is lost.
- **Algorithmic amplification.** Social platforms optimize for engagement, not accuracy. High-signal content is buried under high-emotion content.
- **No source traceability.** Claims circulate without links to primary sources. It is difficult to answer "where did this originate?" for most stories.
- **Manual analyst workflows.** OSINT professionals spend the majority of their time on collection and normalization rather than analysis.

## Solution

Peripheral applies an evidence-first approach to intelligence:

- **Source linking.** Every extracted entity, sentiment score, and summary traces back to a specific article, paragraph, or timestamped transcript segment.
- **Structured knowledge extraction.** Raw text is converted into typed entities (people, organizations, locations), clustered into stories, and scored for sentiment — producing a queryable knowledge layer rather than a feed.
- **Multi-source ingestion.** RSS, web scraping, email, Telegram, Twitter/X, Reddit, Slack, and video transcription feeds are normalized into a common schema before processing.
- **Automation-first pipeline.** Collection, enrichment, clustering, and synchronization run as autonomous pipeline stages with no manual intervention required for steady-state operation.

## High-Level Architecture

```
                        ┌─────────────────────────────┐
                        │      OSINT Sources           │
                        │  RSS / Web / Social / Video  │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │     Ingestion Layer          │
                        │  Collectors & Normalizers    │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │   NLP & Vision Processing    │
                        │  NER · Transcription · OCR   │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │     Entity Extraction        │
                        │  People · Orgs · Locations   │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │     Story Clustering         │
                        │  Semantic grouping of items  │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │   Enrichment & Linking       │
                        │  Sentiment · Context · Geo   │
                        └──────────────┬──────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │     Knowledge Graph          │
                        │  Entities · Relations · Time │
                        └──────────────┬──────────────┘
                                       │
                  ┌────────────────────┼────────────────────┐
                  │                    │                    │
        ┌─────────▼──────┐  ┌─────────▼──────┐  ┌─────────▼──────┐
        │   Public UI    │  │   REST API     │  │   MCP Server   │
        │  Intelligence  │  │  Programmatic  │  │  AI-native     │
        │   Dashboard    │  │    Access      │  │   Interface    │
        └────────────────┘  └────────────────┘  └────────────────┘
```

## Core Modules (Conceptual)

- **Ingestors** — Source-specific collectors that normalize diverse inputs (RSS feeds, web pages, social posts, email, messaging platforms, video) into a common document schema.
- **Entity resolution** — Named entity recognition and deduplication across sources. People, organizations, and locations are resolved to canonical records with confidence scores.
- **Story clustering** — Semantic similarity and temporal analysis group related articles into coherent stories, tracking how narratives evolve across sources.
- **Sentiment and narrative analysis** — LLM-based assessment of tone, stance, and framing per article and per entity within a story.
- **Evidence linking** — Every enrichment attribute (entity, sentiment, summary, geolocation) links back to the specific source passage or transcript timestamp that produced it.
- **Knowledge graph** — Entities, relationships, and temporal context form a queryable graph. Cross-story entity tracking surfaces patterns across time and geography.
- **Geolocation and media processing** — Agentic workflows that infer event locations from text, verify geographic claims, and process images/video into structured signals.
- **Summarization** — Abstractive summaries generated per story with source attribution preserved.
- **Video and audio transcription** — Speech-to-text pipelines produce timestamped transcripts that integrate with the entity and evidence linking layers.
- **Social sentiment overview** — Aggregated sentiment and narrative tracking across social platforms (Reddit, Twitter/X) with topic-level breakdowns.

## Data Flow

1. **Collect** — Source-specific collectors ingest content from configured OSINT sources on a scheduled or event-driven basis. Raw content is deduplicated by hash.
2. **Normalize** — Raw inputs are cleaned, structured, and stored in a common schema with metadata (source, author, publication time, language, media URLs).
3. **Extract entities** — NLP models identify people, organizations, locations, and domain-specific entities. Each extraction carries a confidence score and character-level provenance.
4. **Cluster into stories** — Embedding-based similarity and entity overlap analysis group related items. Stories are living objects that grow as new articles arrive.
5. **Enrich** — Parallel enrichment stages add sentiment analysis, entity context (who/what/where/when), geolocation inference, and abstractive summaries.
6. **Transcribe and link** — Video and audio sources are transcribed with timestamps. Quotes and claims from text articles are linked to corresponding transcript segments when overlap is detected.
7. **Resolve and link entities** — Entities are deduplicated against master records. Foreign-key relationships connect entities to every article and transcript that mentions them.
8. **Build knowledge layer** — Enriched stories, resolved entities, and their relationships form a queryable knowledge graph with temporal context.
9. **Synchronize** — Curated intelligence is synchronized to a public-facing database. Sensitive operational data is filtered. Only verified, source-linked intelligence reaches the output layer.
10. **Serve** — Intelligence is accessible via a web dashboard, REST API, and MCP (Model Context Protocol) server for AI-native integrations.

## Design Principles

- **Evidence over virality.** Every output traces to a source. Unverifiable claims are flagged, not amplified.
- **Source traceability.** Entities, summaries, and sentiment scores link to specific paragraphs, timestamps, and URLs. Provenance is a first-class citizen.
- **Modular pipelines.** Each processing stage (collection, NLP, clustering, enrichment, sync) is an independent service that can be developed, deployed, and scaled separately.
- **Model-agnostic.** NLP, summarization, and sentiment components are designed to work with multiple model backends (open-source transformers, commercial LLM APIs, local inference servers) without pipeline changes.
- **Automation-first.** Steady-state operation requires no manual intervention. Analysts spend time on analysis, not data wrangling.
- **Agentic where appropriate.** Complex tasks like geolocation verification, cross-source quote matching, and media content processing are handled by agentic workflows that combine multiple tools and models to produce structured outputs.

## Intended Users

- **Journalists** — Trace claims back to primary sources. Monitor story evolution across outlets.
- **OSINT analysts** — Track entities, locations, and narratives across global media with structured outputs.
- **Research teams** — Query a knowledge graph of current events with full source attribution.
- **Developers** — Build on the REST API or connect AI tools via the MCP server.
- **Intelligence consumers** — Access curated, source-linked intelligence through the public dashboard without needing to operate the pipeline.

## Roadmap

### Near-term
- **Reddit and Twitter/X connectors** — Ingest social posts with author metadata, engagement signals, and threading context.
- **Social sentiment dashboards** — Aggregated sentiment and narrative tracking per topic, entity, and platform. Surface how social discourse diverges from or amplifies traditional media coverage.
- **Video transcription pipeline** — Speech-to-text with speaker diarization and timestamp alignment. Transcripts become first-class documents in the enrichment pipeline.

### Medium-term
- **Quote and claim linking** — Match claims in news articles to timestamped segments in video transcripts and primary source documents. Surface where a quote originated and how it was recontextualized.
- **RAG over intelligence corpus** — Retrieval-augmented generation interface that answers questions against the full corpus of articles, transcripts, and entity records with inline source citations.
- **Public MCP server** — Expose the intelligence database through Model Context Protocol, enabling AI assistants to search stories, track entities, query sentiment, and access source-linked evidence programmatically.

### Longer-term
- **Agentic geolocation workflows** — Multi-step agent pipelines that combine text analysis, image metadata, map APIs, and satellite imagery references to verify and geolocate events described in media content.
- **Agentic media processing** — Autonomous workflows that process images, videos, and documents into structured signals — extracting text from images, identifying objects and locations in video, and correlating findings across sources.
- **Cross-platform narrative tracking** — Trace how a narrative originates on one platform, mutates as it crosses to others, and surfaces in mainstream media — with full provenance chain.
- **Multilingual expansion** — Extend NLP, transcription, and entity resolution pipelines to cover additional languages with equivalent extraction quality.

## Status

Early-stage research system under active development. The core intelligence pipeline (collection, NLP, clustering, enrichment, synchronization) is operational. Video transcription, social connectors, RAG, and agentic workflows are on the roadmap.

## What This Repo Is / Is Not

**This repo is:**
- Public documentation of Peripheral's architecture, design intent, and research direction.
- A reference for understanding the system's approach to OSINT intelligence processing.
- An overview intended for engineers, technical founders, investors, and collaborators evaluating the project.

**This repo is not:**
- The core engine. Implementation code is in a private repository.
- A deployable system. No runnable code, model weights, API keys, or production configurations are included.
- A product demo. No fabricated metrics, screenshots, or traction claims.

## Repository Structure

```
peripheral-overview/
├── README.md              # This file
├── LICENSE                # MIT License
└── docs/
    ├── architecture.md    # Expanded architecture documentation
    ├── data-flow.md       # Detailed data flow explanation
    └── glossary.md        # Terminology definitions
```

## License

MIT. See [LICENSE](./LICENSE).
