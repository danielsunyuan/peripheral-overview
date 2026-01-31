# Peripheral — Data Flow

This document describes the step-by-step data flow through Peripheral's intelligence pipeline.

## Pipeline Overview

```
Sources → Collection → Normalization → Entity Extraction → Clustering
    → Enrichment → Knowledge Graph → Synchronization → Output
```

Each stage is an independent service. Documents progress through stages sequentially, with their status tracked in the operational database.

## Stage-by-Stage Flow

### Stage 0: Source Configuration

Before collection begins, OSINT sources are configured:

- Source type (RSS, web, email, social, video, etc.)
- Collection parameters (URL, credentials, polling interval)
- Source metadata (name, description, reliability assessment)

Sources are managed through the administrative interface or API.

### Stage 1: Collection

**Input:** Configured OSINT source
**Output:** Raw documents in common schema

1. A scheduled task triggers the appropriate collector for each source.
2. The collector fetches content using source-specific protocols (HTTP for RSS/web, IMAP for email, platform APIs for social, etc.).
3. Raw content is parsed and metadata is extracted (title, author, publication time, language, source URL).
4. A SHA-256 hash is computed for deduplication. Documents already in the system are skipped.
5. Media assets (images, video, audio) are downloaded and stored in object storage.
6. The normalized document is written to the operational database with status `collected`.

### Stage 2: Entity Extraction

**Input:** Documents with status `collected`
**Output:** Documents with extracted entities, status `entities_extracted`

1. Each document is sent to the NLP service for named entity recognition.
2. The NLP service identifies entities (people, organizations, locations, custom types) with confidence scores and character positions.
3. Entities are stored at the individual document level — not at the story level — to prevent data loss during downstream clustering operations.
4. Extracted entities are written to junction tables linking documents to entity master records.
5. Document status advances to `entities_extracted`.

**Entity storage model:**
```
document → [document_entity_person]     → entity_person (master)
document → [document_entity_org]        → entity_organisation (master)
document → [document_entity_location]   → entity_location (master)
```

Each junction record carries: rank (primary/secondary), confidence score, and semantic role.

### Stage 3: Story Clustering

**Input:** Documents with status `entities_extracted`
**Output:** Documents assigned to stories, status `clustered`

1. Documents are converted to semantic embeddings.
2. Embedding similarity, entity overlap, and temporal proximity are combined into a composite similarity score.
3. Density-based clustering groups related documents into stories.
4. New documents are evaluated against existing clusters (incremental mode) — the full corpus is not reprocessed.
5. Document-to-story assignment is recorded via foreign key.
6. Document status advances to `clustered`.

**Clustering does not destroy entity data.** Because entities are stored at the document level, reassigning a document to a different story automatically carries its entities along.

### Stage 4: Enrichment

**Input:** Documents/stories with status `clustered`
**Output:** Enriched stories, status `enriched`

Multiple enrichment stages run in parallel:

#### 4a. Sentiment Analysis
- Each document is analyzed for emotional tone using an LLM backend.
- Sentiment scores (negative to positive) and categorical labels are produced.
- Aspect-based sentiment breaks down tone per entity or topic within a document.

#### 4b. Entity Context Extraction
- An LLM extracts structured context: Who, What, Where, When, How.
- Locations are classified by semantic role:
  - `event_location` — where the event occurred
  - `mentioned` — referenced but not the event site
  - `origin` — starting point of movement
  - `destination` — endpoint of movement
- Entity context is linked to master records via foreign keys.

#### 4c. Geolocation Inference
- Locations identified by NLP are resolved to coordinates.
- Context from surrounding text disambiguates location references.
- Agentic verification workflows (roadmap) add multi-source confirmation.

#### 4d. Summarization
- Abstractive summaries are generated per story.
- Summaries preserve key entities and source attribution.

#### 4e. Video/Audio Transcription (Roadmap)
- Audio and video sources are transcribed with timestamps.
- Speaker diarization separates voices.
- Transcripts enter the entity extraction pipeline as first-class documents.

#### 4f. Quote and Claim Linking (Roadmap)
- Claims in text articles are matched to timestamped transcript segments.
- Provenance chains trace a quote from its original utterance through recontextualizations.

#### 4g. Social Sentiment Aggregation (Roadmap)
- Social posts (Reddit, Twitter/X) are aggregated by topic and entity.
- Platform-level sentiment is compared against traditional media tone.
- Engagement signals weight the aggregation.

After all applicable enrichment stages complete, the story status advances to `enriched`.

### Stage 5: Knowledge Graph Assembly

**Input:** Enriched stories with linked entities
**Output:** Queryable knowledge layer

This is not a separate processing stage but rather the emergent result of the entity linking architecture:

- **Entity master records** accumulate mentions across all documents and stories.
- **Temporal context** tracks when entities appear and in what relationships.
- **Geographic context** maps entity activity to locations over time.
- **Narrative context** captures sentiment and framing around entities per source and time period.

The knowledge graph is queryable through the API: "Show me all stories mentioning entity X in location Y during time period Z."

### Stage 6: Synchronization

**Input:** Stories with status `enriched`
**Output:** Curated intelligence in the public database, status `synchronized`

1. A synchronization connector queries for enriched stories.
2. Sensitive data is filtered (internal processing state, credentials, operational metadata).
3. Data is transformed to the public-facing schema.
4. Enrichment attributes (entities, sentiment, summaries, geolocation) are preserved.
5. Entity relationships and source provenance links are maintained.
6. Data is written to the public-facing database via upsert.
7. Story status advances to `synchronized`.

**Synchronization is one-way.** The public database never writes back to the operational database.

### Stage 7: Output

**Input:** Public-facing database
**Output:** Intelligence served to consumers

Three output interfaces:

1. **Web dashboard** — Browsable, filterable interface for stories, entities, and sources.
2. **REST API** — Programmatic access with filtering, pagination, and search.
3. **MCP server (roadmap)** — AI-native interface exposing intelligence as structured tools for LLM consumption.

## Status Progression

```
collected
    │
    ▼
entities_extracted
    │
    ▼
clustered
    │
    ▼
enriched
    │
    ▼
synchronized
```

Each status transition is atomic. If a stage fails, the document remains at its current status and can be retried without data loss.

## Error Handling

- Failed documents retain their current status and are retried on the next processing cycle.
- Enrichment stages are idempotent — reprocessing a document produces the same result.
- Entity storage at the document level ensures clustering and reclustering operations never lose entity data.
- The synchronization connector handles partial failures by tracking per-document sync state.

## Throughput Characteristics

The pipeline is designed for continuous operation:

- Collection runs on configurable schedules per source (minutes to hours).
- Entity extraction and enrichment process documents in batches.
- Clustering operates incrementally — new documents are evaluated against existing clusters.
- Synchronization runs periodically, picking up newly enriched content.
- Each stage scales independently by adding worker instances.
