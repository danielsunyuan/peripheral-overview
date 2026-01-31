# Peripheral — Glossary

Definitions of key terms used throughout Peripheral's documentation.

---

**OSINT (Open Source Intelligence)**
Intelligence derived from publicly available sources — news articles, social media posts, public records, satellite imagery, and other openly accessible information. OSINT does not involve classified or proprietary data access.

**News item / Document**
A single piece of content collected from an OSINT source. Typically a news article, social media post, email message, or transcript. Each document has a title, body text, author, publication time, source URL, and language.

**Entity**
A named, typed object extracted from text by NLP models. Common entity types include:
- **Person** — An individual mentioned by name
- **Organization** — A company, government body, NGO, or other institution
- **Location** — A geographic reference (city, country, region, landmark)

Entities carry confidence scores and link back to the specific text positions where they were identified.

**Entity resolution**
The process of deduplicating entities across documents. When "Joe Biden," "President Biden," and "Biden" appear in separate articles, entity resolution determines they refer to the same person and links all mentions to a single master record.

**Entity master record**
A canonical record for a resolved entity. Contains the entity's authoritative name, type, and accumulated metadata. All document-level mentions link to this record via foreign keys.

**Story / Story cluster**
A group of related documents covering the same event or topic. Stories are created by clustering algorithms that consider semantic similarity, entity overlap, and temporal proximity. A story about "EU summit in Brussels" might contain articles from dozens of outlets covering the same meeting.

**Story clustering**
The process of grouping related documents into stories using:
- Semantic embeddings (vector representations of document meaning)
- Named entity overlap (documents mentioning the same people/places/organizations)
- Temporal proximity (documents published around the same time)
- Density-based clustering algorithms

**Enrichment**
Any processing that adds structured metadata to a document or story after initial collection. Enrichment includes entity extraction, sentiment analysis, summarization, geolocation inference, and context extraction.

**Sentiment analysis**
Assessment of the emotional tone or stance of a document. Typically scored on a scale from negative to positive, with optional aspect-based breakdown (sentiment toward specific entities or topics within the text).

**Entity context / 5W1H extraction**
Structured extraction of contextual information from a document:
- **Who** — Primary people involved
- **What** — Key events or actions
- **Where** — Locations with semantic roles
- **When** — Temporal context
- **How** — Methods or processes
- **Why** — Motivations (when discernible)

**Location role**
A semantic classification of how a location relates to the event described in a document:
- **Event location** — Where the event occurred
- **Mentioned** — Referenced in the text but not the event site
- **Origin** — Starting point of movement
- **Destination** — Endpoint of movement

**Knowledge graph**
The network of entities, their relationships, and temporal context that emerges from processing many documents. Enables queries like "which organizations are connected to person X through events in location Y."

**Enrichment status**
A document's position in the processing pipeline. Documents progress through sequential statuses: `collected` → `entities_extracted` → `clustered` → `enriched` → `synchronized`. Each stage must complete before the next begins.

**Collector / Ingestor**
A source-specific service that fetches content from an OSINT source (RSS feed, web page, social platform, email inbox, etc.) and normalizes it into the common document schema.

**Normalization**
Converting raw source content into a standardized format. Includes HTML cleaning, metadata extraction, language detection, and deduplication hashing.

**Deduplication**
Identifying and discarding duplicate documents. Peripheral computes a SHA-256 hash of each document's content and URL. Documents with matching hashes are not re-ingested.

**Source provenance / Source linking**
The practice of maintaining links between every derived piece of information (entity, sentiment score, summary, geolocation) and the specific source passage that produced it. Provenance is a core design principle — no output exists without a traceable origin.

**Synchronization**
One-way transfer of curated intelligence from the internal operational database to the public-facing database. Sensitive data is filtered and schemas are transformed for public consumption.

**MCP (Model Context Protocol)**
A protocol for exposing structured tools and data sources to AI assistants. An MCP server enables LLMs to programmatically search stories, track entities, and access source-linked evidence.

**RAG (Retrieval-Augmented Generation)**
A technique where an LLM retrieves relevant documents from a corpus before generating a response. Peripheral's roadmap includes RAG over the intelligence corpus, enabling question-answering with inline source citations.

**Agentic workflow**
A multi-step automated process where an AI agent combines multiple tools, models, and data sources to accomplish a complex task. Examples include geolocation verification (combining text analysis, map APIs, and cross-source checks) and quote tracing (matching claims to original transcript timestamps).

**Transcript**
A text representation of audio or video content, produced by speech-to-text processing. Transcripts include timestamps and optionally speaker labels (diarization). In Peripheral's pipeline, transcripts are treated as first-class documents and enter the same entity extraction and enrichment stages as text articles.

**Quote linking**
Matching a specific claim or quote in a news article to its original source — typically a timestamped segment in a video transcript, press conference recording, or official document.

**Social sentiment overview**
Aggregated sentiment analysis across social media platforms (Reddit, Twitter/X) for a given topic or entity. Tracks how social discourse aligns with or diverges from traditional media coverage.

**Bot / Enrichment service**
An independent microservice that performs a specific enrichment task (entity extraction, sentiment analysis, summarization, etc.). Bots receive work via a message broker and write results back to the database. Each bot can be developed, deployed, and scaled independently.

**Message broker**
A service (e.g., RabbitMQ) that distributes processing tasks to worker instances. Enables asynchronous processing and horizontal scaling of pipeline stages.

**Worker**
A background process that picks up tasks from the message broker and executes them. Workers handle collection, enrichment, report generation, and synchronization.

**Presenter**
A service that generates formatted intelligence products (PDF reports, STIX threat intelligence format, JSON exports) from enriched stories.

**Connector**
A service that synchronizes data to external systems. The primary connector pushes curated intelligence to the public-facing database.
