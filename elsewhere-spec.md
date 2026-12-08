# Project Specification: Digital Folklore Discovery Platform

**Working title:** Project Elsewhere (temporary codename)  
**Version:** 0.1  
**Status:** Initial specification  
**Project type:** Personal, open-source, data-intensive web application  
**Primary source:** University of Pittsburgh — D. L. Ashliman's Folklore and Mythology Electronic Texts  
**Development approach:** AI-assisted, specification-driven development

---

# 1. Product Overview

## 1.1 Vision

Build a digital platform for discovering, exploring, comparing and preserving traditional narratives from different cultures.

The platform should help users understand how stories relate to one another, how narratives vary across geographical and cultural boundaries, and how recurring characters, themes and motifs appear throughout human storytelling.

The initial dataset will be ingested automatically from the University of Pittsburgh's Folklore and Mythology Electronic Texts collection.

The platform will eventually support additional archival sources and community-contributed narratives.

## 1.2 Product objectives

1. Create a structured, searchable catalogue of folklore and traditional narratives.
2. Automate the discovery, extraction, normalisation and validation of source metadata.
3. Enable geographical and thematic exploration of narratives.
4. Identify and visualise relationships between stories.
5. Provide evidence-backed comparisons between different versions of related narratives.
6. Experiment with NLP, semantic search and agentic AI for narrative analysis.
7. Establish an extensible ingestion framework that supports additional folklore collections.
8. Provide a mechanism for preserving user-contributed oral and familial stories.

## 1.3 Target audiences

- Readers interested in folklore, mythology and traditional stories.
- Students and researchers studying literature, cultural history and comparative folklore.
- People interested in discovering stories from different geographical regions.
- Contributors interested in preserving regional and familial narratives.
- Developers and researchers interested in exploring the dataset.

## 1.4 Product principles

- Source attribution must be maintained throughout the application.
- Extracted facts must be distinguishable from AI-generated interpretations.
- Narrative similarity must not automatically imply historical borrowing or common origin.
- Copyright and reuse permissions must be represented explicitly.
- AI-generated observations must have traceable supporting evidence.
- The platform must remain functional without an LLM provider.
- Data ingestion must be repeatable, observable and idempotent.
- The application must be source-agnostic, with Pitt serving as the initial ingestion source.

---

# 2. Functional Scope

The platform will consist of five major functional modules.

## 2.1 Module A: Folklore Library and Atlas

A searchable catalogue of traditional narratives.

### Features

**A1. Story catalogue**

Users must be able to:
- Browse all available story records.
- Search by title and keywords.
- Filter by geographical attribution.
- Filter by narrative category.
- Filter by AT/ATU classification.
- Filter by motifs and themes.
- Filter by source collection.
- Sort by title and other relevant metadata.

**A2. Story detail page**

Each story should display:
- Title.
- Alternative titles.
- Narrative group.
- Geographical attribution.
- Cultural tradition, when documented.
- Original language, when known.
- Author, collector and translator, where applicable.
- Publication information.
- AT/ATU classification, where available.
- Associated motifs and themes.
- Related stories.
- Original source URL.
- Rights and reuse status.
- Extraction and annotation provenance.

Full narrative text may only be displayed where the applicable reuse permissions have been verified. Otherwise, display metadata, a permitted summary and a link to the original source.

**A3. Collection pages**

A collection represents a group of related narratives.

Examples include:
- Animal Brides.
- Beauty and the Beast.
- The Pied Piper.
- Air Castles.

Each collection page should provide:
- Description.
- Available story variants.
- Geographic distribution.
- Shared classifications.
- Shared motifs.
- Related collections.

**A4. Geographical atlas**

Provide an interactive map for discovering stories by geographical attribution.

Users should be able to:
- Select a country or region.
- View associated narratives.
- Discover collections represented in that region.
- Explore connections to narratives from other regions.

Geographical attribution must distinguish documented locations from inferred locations. Unknown locations must not be fabricated.

---

## 2.2 Module B: Narrative Comparison Engine

The comparison engine is the primary differentiating feature.

### B1. Manual story selection

Users can select two or more stories for comparison.

### B2. Structured comparison

Compare available narrative attributes:

- Main characters.
- Character archetypes.
- Setting.
- Central conflict.
- Narrative structure.
- Important events.
- Transformation or supernatural elements.
- Motifs.
- Themes.
- Ending and resolution.
- Moral or lesson, where applicable.

Missing information must be displayed as unknown rather than inferred as fact.

### B3. AI-assisted comparison

An LLM should generate a structured analysis of selected stories.

Expected output:

- Brief narrative summaries.
- Shared elements.
- Important differences.
- Similarities in narrative structure.
- Differences in character roles.
- Comparison of endings.
- Possible shared motifs.
- Uncertain or ambiguous observations.

Every substantive observation must reference supporting passages or source metadata.

The system must distinguish:
1. Source-established relationships.
2. Curator-verified relationships.
3. AI-suggested relationships.

AI-generated comparisons must never be automatically promoted to verified facts.

### B4. Comparison interface

Display:
- Side-by-side story summaries.
- Structured comparison tables.
- Shared and differing narrative attributes.
- Evidence passages.
- Source references.
- AI-generated analysis with clear labelling.

---

## 2.3 Module C: Narrative Relationship Graph

Create an interactive knowledge graph representing relationships between stories.

### Node types

- Story.
- Narrative group.
- Motif.
- Theme.
- Tale classification.
- Geographical region.
- Person or contributor.
- Source publication.

### Relationship types

- BELONGS_TO.
- SHARES_ATU_CLASSIFICATION.
- CONTAINS_MOTIF.
- SHARES_THEME.
- ATTRIBUTED_TO_REGION.
- COLLECTED_BY.
- TRANSLATED_BY.
- DERIVED_FROM (only when documented).
- SIMILAR_TO.
- CURATOR_LINKED_TO.

### Features

- Display a selected story and its immediate relationships.
- Expand the graph interactively.
- Filter relationships by type.
- Highlight shared motifs and classifications.
- Navigate between related stories.
- Display the evidence and provenance for each connection.

The initial implementation should use PostgreSQL relational models and NetworkX for graph construction.

A dedicated graph database is not required for the MVP.

---

## 2.4 Module D: Community Archive

A future-facing capability for collecting traditional and familial stories.

### Submission capabilities

Users should eventually be able to:
- Submit a written narrative.
- Upload an audio recording.
- Provide an original-language version.
- Provide a translation.
- Add geographical attribution.
- Describe how the story was encountered or transmitted.
- Identify the storyteller, subject to consent.
- Choose an attribution and visibility preference.

### Submission workflow

1. User submits a story.
2. System stores the original submission securely.
3. Background processing generates a transcription where necessary.
4. AI suggests metadata, motifs and themes.
5. Duplicate detection identifies potentially related records.
6. A human reviewer evaluates the submission.
7. Approved submissions become discoverable in the archive.

### Requirements

- Explicit consent must be collected.
- Contributors must be able to choose attribution preferences.
- Private submissions must not be exposed publicly.
- Original submissions must be preserved separately from AI-generated transcriptions and interpretations.
- Community knowledge must not be treated as unrestricted public-domain material.

This module is not required for the initial public release.

---

## 2.5 Module E: Agentic Research and Discovery

Introduce limited, specialised AI workflows.

### Agent 1: Narrative Research Agent

Purpose: Enrich a selected narrative with structured observations.

Tools:
- Retrieve story metadata.
- Retrieve permitted narrative text.
- Search related stories.
- Search existing motif records.
- Retrieve source information.

Output:
- Suggested themes.
- Suggested motifs.
- Character descriptions.
- Narrative structure.
- Potential related stories.
- Supporting evidence.

### Agent 2: Comparative Analysis Agent

Purpose: Compare two or more selected stories.

Workflow:
1. Retrieve selected story records.
2. Retrieve relevant narrative passages.
3. Retrieve existing classifications and motifs.
4. Analyse similarities and differences.
5. Validate that claims have supporting evidence.
6. Produce a structured comparison.

### Agent 3: Archive Curator Agent

Purpose: Assist with processing community submissions.

Tools:
- Read pending submissions.
- Search for potential duplicates.
- Suggest metadata.
- Identify missing information.
- Recommend existing related narratives.

The agent must not independently approve or publish submissions.

### Agentic architecture

Use LangGraph for stateful, multi-step workflows.

All agent workflows must:
- Use structured input and output schemas.
- Have restricted tool permissions.
- Maintain execution logs.
- Handle model failures and timeouts.
- Preserve evidence and source references.
- Support human review.
- Avoid autonomous publication or destructive database operations.

Agent workflows should be optional. Core library and search functionality must work without them.

---

# 3. Data Ingestion and Engineering

## 3.1 Source One: University of Pittsburgh

Initial source:

https://sites.pitt.edu/~dash/folktexts.html

Additional index:

https://sites.pitt.edu/~dash/folktexts2.html

The ingestion pipeline must discover all accessible internal and external links from the two index pages.

The source contains heterogeneous content, including:
- Narrative collections.
- Individual stories.
- Essays.
- Bibliographic references.
- External archival links.

The pipeline must classify these resource types before attempting extraction.

## 3.2 Ingestion architecture

Implement a modular Python ingestion package.

### Stage 1: Discovery

- Retrieve the source index pages.
- Parse HTML.
- Extract hyperlinks.
- Identify internal and external URLs.
- Canonicalise URLs.
- Track discovery timestamps.
- Identify duplicate links.

### Stage 2: Page classification

Classify discovered resources into:
- INDEX.
- COLLECTION.
- STORY.
- ESSAY.
- BIBLIOGRAPHY.
- EXTERNAL_REFERENCE.
- UNKNOWN.

Classification should use deterministic rules initially, with AI assistance only for ambiguous cases.

### Stage 3: Extraction

Extract:
- Title.
- Page URL.
- Parent collection.
- Narrative text, where permitted for processing.
- Author.
- Collector.
- Translator.
- Geographical attribution.
- Publication information.
- AT/ATU classifications.
- Editorial notes.
- Copyright notices.
- Outbound source references.

Extraction must be modular and support page-specific parsing rules.

### Stage 4: Normalisation

- Normalise whitespace and text encoding.
- Normalise URL formats.
- Deduplicate records.
- Standardise geographical labels.
- Standardise classification formats.
- Separate source-provided metadata from inferred metadata.
- Preserve original extracted values.
- Track normalisation rules and versions.

### Stage 5: Validation

Validate:
- Required identifiers.
- URL validity.
- Duplicate records.
- Missing titles.
- Invalid classification formats.
- Unsupported geographical assumptions.
- Missing provenance.
- Rights status.
- Extraction completeness.

Records that fail validation must be flagged rather than silently discarded.

### Stage 6: Persistence

Persist raw, intermediate and curated datasets.

Raw extraction records must remain separate from reviewed application records.

The ingestion pipeline must support incremental updates and reprocessing.

## 3.3 Data quality

Introduce data quality checks for:
- Duplicate source URLs.
- Duplicate story identifiers.
- Missing metadata.
- Invalid foreign-key references.
- Invalid ATU formats.
- Missing source attribution.
- Inconsistent region mappings.
- Unverified rights status.
- Extraction failures.

Dagster asset checks should report validation outcomes.

## 3.4 Medallion architecture

Use Databricks and Delta Lake for analytical processing.

### Bronze

Contains:
- Raw extraction metadata.
- Source URLs.
- Page classifications.
- Extraction timestamps.
- Raw content snapshots where permitted.
- Extraction status and error information.

### Silver

Contains:
- Normalised story metadata.
- Deduplicated records.
- Standardised geographical attributes.
- Standardised tale classifications.
- Validated source references.
- Cleaned narrative data where permitted.

### Gold

Contains:
- Story similarity candidates.
- Narrative feature datasets.
- Motif co-occurrence datasets.
- Geographic distribution metrics.
- Collection-level analytical summaries.
- Comparison-ready analytical datasets.

Use PySpark for transformations where appropriate.

Do not force trivial transformations into Spark. Demonstrate meaningful distributed data processing and Delta Lake capabilities without introducing unnecessary complexity.

---

# 4. Technology Architecture

## 4.1 Frontend

**Framework:** React  
**Build tool:** Vite  
**Language:** TypeScript

Supporting libraries:
- React Router.
- Tailwind CSS.
- shadcn/ui.
- TanStack Query.
- React Flow or Cytoscape.js.
- Leaflet.

Responsibilities:
- User interface.
- Story discovery.
- Search and filtering.
- Story reading.
- Comparison visualisation.
- Graph exploration.
- Geographical exploration.
- Contribution interface.

The frontend must communicate with the backend through documented REST APIs.

## 4.2 Backend

**Framework:** Django  
**API:** Django REST Framework

Django applications:
- stories.
- collections.
- sources.
- classifications.
- motifs.
- relationships.
- comparisons.
- contributions.
- users.

Responsibilities:
- Domain logic.
- Data persistence.
- Authentication.
- API permissions.
- Search and filtering.
- Comparison orchestration.
- Contribution management.

## 4.3 Operational database

**Database:** PostgreSQL

Use relational models for:
- Stories.
- Collections.
- Sources.
- Contributors.
- Regions.
- Tale classifications.
- Motifs.
- Themes.
- Relationships.
- User submissions.
- Rights records.

Use pgvector for semantic search if required.

PostgreSQL is the operational source of truth.

## 4.4 Background processing

**Task queue:** Celery  
**Broker:** Redis

Use Celery for:
- On-demand story comparisons.
- Embedding generation.
- AI enrichment.
- Submission processing.
- Transcription jobs.
- Long-running API operations.

Implement:
- Retry policies.
- Task status tracking.
- Idempotent tasks.
- Error handling.
- Task timeouts.
- Dead-letter or failed-task monitoring.

## 4.5 Data orchestration

**Orchestrator:** Dagster

Responsibilities:
- Source discovery.
- Extraction pipelines.
- Normalisation.
- Data validation.
- Databricks job orchestration.
- Scheduled ingestion.
- Data quality checks.
- Pipeline observability.

Dagster must orchestrate data workflows rather than application-level background tasks.

## 4.6 Analytical platform

**Platform:** Databricks  
**Processing:** PySpark  
**Storage format:** Delta Lake

Use a layered Bronze/Silver/Gold design.

Integrate Dagster with Databricks through the appropriate supported integration, initially evaluating Dagster Pipes.

Databricks should not be required for ordinary application requests.

## 4.7 AI and agentic layer

**Framework:** LangGraph

**Model provider:** Provider-independent abstraction.

Requirements:
- Structured outputs.
- Tool calling.
- Multi-step workflows.
- Evidence retrieval.
- Human approval.
- Execution logging.
- Model configuration through environment variables.

Do not hardcode a single model provider into business logic.

## 4.8 Infrastructure

- Docker.
- Docker Compose.
- GitHub.
- Environment-based configuration.
- Local development environment.
- Automated tests and CI.

Initial deployment should use free or low-cost services wherever possible.

---

# 5. Data Model

The initial relational schema should include the following entities.

## Core entities

### SourceCollection
Represents an external source archive.

Fields:
- id
- name
- base_url
- description
- rights_status
- ingestion_enabled
- last_ingested_at

### SourcePage
Represents an individual discovered web resource.

Fields:
- id
- source_collection_id
- url
- canonical_url
- page_type
- content_hash
- last_extracted_at
- extraction_status
- error_message

### NarrativeGroup
Represents a category of related stories.

Fields:
- id
- name
- description
- source_page_id

### Story
Represents an individual narrative or variant.

Fields:
- id
- title
- alternative_titles
- narrative_group_id
- source_page_id
- original_language
- extracted_text
- reviewed_text
- summary
- rights_status
- review_status

### Person
Represents authors, collectors, translators and contributors.

Fields:
- id
- name
- person_type
- biography
- source_reference

### StoryPerson
Links stories and people.

Fields:
- story_id
- person_id
- relationship_type

### Region
Represents geographical attribution.

Fields:
- id
- name
- parent_region_id
- country_code
- latitude
- longitude

### StoryRegion
Links stories to geographical regions.

Fields:
- story_id
- region_id
- attribution_type
- provenance

### TaleClassification
Represents AT/ATU or other classification systems.

Fields:
- id
- classification_system
- classification_code
- title
- description

### StoryClassification
Links stories to classifications.

Fields:
- story_id
- classification_id
- provenance

### Motif
Represents recurring narrative motifs.

Fields:
- id
- motif_system
- motif_code
- name
- description

### StoryMotif
Links stories to motifs.

Fields:
- story_id
- motif_id
- confidence
- provenance
- review_status

### StoryRelationship
Represents relationships between stories.

Fields:
- id
- source_story_id
- target_story_id
- relationship_type
- confidence
- evidence
- provenance
- review_status

### StoryAnnotation
Stores AI-generated or human-reviewed narrative annotations.

Fields:
- id
- story_id
- annotation_type
- annotation_content
- supporting_passages
- model_provider
- model_name
- prompt_version
- confidence
- review_status

### RightsRecord
Tracks rights and reuse information.

Fields:
- id
- source_page_id
- rights_holder
- rights_status
- permitted_uses
- restrictions
- evidence_url
- reviewed_at

The model must support multiple rights records where different works or components have different rights.

### Contribution
Represents user-submitted material.

Fields:
- id
- contributor_id
- title
- original_text
- transcription
- original_language
- geographical_attribution
- consent_status
- visibility
- review_status
- submitted_at

---

# 6. API Specification

Initial REST API endpoints:

## Stories
- GET /api/v1/stories/
- GET /api/v1/stories/{id}/
- GET /api/v1/stories/{id}/related/
- GET /api/v1/stories/{id}/relationships/

## Collections
- GET /api/v1/collections/
- GET /api/v1/collections/{id}/
- GET /api/v1/collections/{id}/stories/

## Search
- GET /api/v1/search/
- GET /api/v1/search/similar/

## Comparison
- POST /api/v1/comparisons/
- GET /api/v1/comparisons/{id}/

Comparison generation should return a task identifier when processing asynchronously.

## Graph
- GET /api/v1/graph/{story_id}/

Support depth and relationship-type filters.

## Geography
- GET /api/v1/regions/
- GET /api/v1/regions/{id}/stories/

## Contributions
- POST /api/v1/contributions/
- GET /api/v1/contributions/{id}/status/

Administrative review endpoints must require appropriate permissions.

Use API versioning and document endpoints using OpenAPI.

---

# 7. Agentic Workflows

## Workflow A: Story enrichment

Input: Story identifier.

1. Retrieve source metadata.
2. Retrieve permitted narrative text.
3. Analyse narrative structure.
4. Suggest characters, themes and motifs.
5. Retrieve potential related stories.
6. Validate claims against source passages.
7. Produce structured annotations.
8. Store annotations as pending review.

## Workflow B: Comparative analysis

Input: Two or more story identifiers.

1. Retrieve stories.
2. Retrieve relevant metadata and narrative text.
3. Identify established relationships.
4. Identify candidate similarities.
5. Analyse narrative differences.
6. Generate evidence-backed comparison.
7. Validate supporting references.
8. Store comparison output.

## Workflow C: Submission review

Input: A pending contribution.

1. Validate submission metadata.
2. Identify language.
3. Transcribe audio if necessary.
4. Suggest metadata and themes.
5. Search for potential duplicates.
6. Recommend related stories.
7. Flag missing consent or attribution information.
8. Generate a reviewer summary.
9. Wait for human approval.

No agent may publish or delete records independently.

---

# 8. User Interface and Design Requirements

## 8.1 Visual identity

Design direction: Literary editorial with subtle storybook influences.

The interface should feel like a beautifully curated literary publication rather than a conventional enterprise dashboard.

### Design characteristics

- Warm ivory or parchment backgrounds.
- Deep forest green primary colour.
- Muted burgundy secondary colour.
- Restrained antique gold accents.
- Elegant serif headings.
- Readable body typography.
- Delicate archival illustrations.
- Editorial layouts and generous whitespace.
- Subtle decorative elements.

Potential typography:
- Cormorant Garamond.
- DM Sans.
- Inter.

Use verified public-domain or appropriately licensed illustrations.

AI-generated illustrations are not required.

## 8.2 Main navigation

- Discover.
- Atlas.
- Compare.
- Connections.
- Archive.

## 8.3 Homepage

The homepage should include:
- An editorial introduction.
- Featured narrative collections.
- Recently added stories.
- Geographical discovery.
- Suggested story connections.
- Random story discovery.

## 8.4 Story page

The story page should prioritise reading and source attribution.

Include:
- Title and source information.
- Narrative metadata.
- Available text or source link.
- Related stories.
- Motifs and classifications.
- Explore connections action.

## 8.5 Comparison page

Use an editorial two-column layout.

Include:
- Story selectors.
- Comparison summary.
- Shared attributes.
- Differences.
- Supporting passages.
- AI-generated interpretation.
- Confidence and provenance indicators.

## 8.6 Graph explorer

Provide:
- Interactive nodes.
- Relationship filters.
- Expandable connections.
- Story preview.
- Navigation to story pages.

## 8.7 Responsive design

The platform must support desktop and mobile browsers.

Prioritise desktop for graph and comparison experiences, but ensure the library and reader work well on mobile.

---

# 9. Non-functional Requirements

## Reliability
- Ingestion jobs must be restartable.
- Failed extraction must not corrupt existing records.
- Background tasks must support retries.
- Database migrations must be version controlled.

## Performance
- Paginate catalogue endpoints.
- Use database indexes.
- Avoid loading complete story texts in list endpoints.
- Cache frequently requested metadata.
- Run expensive comparisons asynchronously.

## Security
- Store credentials in environment variables.
- Never commit API keys.
- Validate user uploads.
- Enforce contribution permissions.
- Restrict administrative endpoints.
- Protect private submissions.

## Observability
- Structured application logs.
- Dagster run history.
- Celery task monitoring.
- Extraction success/failure metrics.
- Data quality metrics.
- AI execution logs.

## Maintainability
- Modular applications.
- Typed interfaces.
- Documented API contracts.
- Automated tests.
- Reusable source adapters.
- Explicit architectural decisions.

---

# 10. Testing Strategy

## Unit testing

Use pytest and pytest-django.

Test:
- Metadata extraction.
- URL canonicalisation.
- Deduplication.
- Data normalisation.
- Validation rules.
- Django models.
- API serializers.
- Relationship generation.
- Comparison output validation.

## Integration testing

Test:
- Complete ingestion flow.
- Database persistence.
- Dagster asset dependencies.
- Databricks job integration.
- Celery task execution.
- API-to-database interactions.
- Agent tool execution.

## Data quality testing

Test:
- Missing required fields.
- Duplicate stories.
- Invalid classifications.
- Broken source references.
- Incorrect region mappings.
- Rights-status inconsistencies.

## AI evaluation

Create a small manually reviewed evaluation dataset.

Measure:
- Accuracy of suggested motifs.
- Precision of related-story recommendations.
- Evidence coverage.
- Unsupported-claim frequency.
- Consistency of comparative analysis.

AI-generated outputs must not be considered correct merely because they are syntactically valid.

---

# 11. Development Milestones

## Milestone 0: Architecture and source reconnaissance

- Establish repository.
- Document architectural decisions.
- Inspect Pitt source structure.
- Enumerate pages and links.
- Identify extraction patterns.
- Establish rights-handling policy.
- Create representative HTML fixtures.

Acceptance criteria:
- Source inventory exists.
- Resource types are identified.
- Initial data model is documented.
- No assumption of blanket content-reuse permission.

## Milestone 1: Automated ingestion

- Implement Pitt source adapter.
- Discover index links.
- Classify page types.
- Extract metadata.
- Implement deduplication.
- Persist extraction results.
- Add validation and tests.

Acceptance criteria:
- Both index pages can be processed.
- Repeated runs do not create duplicate records.
- Extraction failures are recorded.
- Every record retains its source URL.

## Milestone 2: Databricks and Dagster

- Create Bronze, Silver and Gold datasets.
- Implement Delta tables.
- Build PySpark transformations.
- Implement Dagster assets and checks.
- Integrate Databricks jobs.
- Add pipeline observability.

Acceptance criteria:
- Source metadata is available in Bronze.
- Normalised data is available in Silver.
- At least one meaningful analytical dataset is available in Gold.
- Dagster can orchestrate the workflow.

## Milestone 3: Django backend

- Implement domain models.
- Implement database migrations.
- Build DRF endpoints.
- Implement filtering and search.
- Add authentication and permissions.
- Add OpenAPI documentation.

Acceptance criteria:
- API supports all core library operations.
- Relationships are queryable.
- Source provenance is accessible.

## Milestone 4: Frontend library

- Establish React/Vite application.
- Implement design system.
- Build homepage.
- Build library and search.
- Build story pages.
- Integrate APIs.

Acceptance criteria:
- Users can browse and search records.
- Users can navigate between collections and stories.
- Source attribution is visible.

## Milestone 5: Comparison engine

- Implement deterministic comparisons.
- Integrate LLM provider.
- Implement evidence retrieval.
- Build comparison UI.
- Add asynchronous Celery processing.
- Add evaluation tests.

Acceptance criteria:
- Users can compare at least two stories.
- Comparisons distinguish established facts from AI suggestions.
- Substantive AI observations contain evidence references.

## Milestone 6: Graph and atlas

- Implement graph API.
- Build graph visualisation.
- Implement geographical exploration.
- Add relationship filtering.
- Add navigation between connected stories.

Acceptance criteria:
- Users can explore a story's relationships.
- Relationship types and provenance are visible.
- Geographical attribution is not fabricated.

## Milestone 7: Agentic workflows

- Implement Narrative Research Agent.
- Implement Comparative Analysis Agent.
- Implement Archive Curator Agent.
- Add execution logging.
- Add human approval.
- Evaluate agent outputs.

Acceptance criteria:
- Agents can complete their defined workflows.
- Tool access is restricted.
- Failed workflows are recoverable.
- No agent can independently publish content.

## Milestone 8: Public release

- Finalise visual design.
- Implement documentation.
- Configure deployment.
- Configure CI.
- Conduct security review.
- Publish repository.
- Publish technical case study.

---

# 12. Out of Scope for Initial Release

- Full reproduction of copyrighted source collections.
- Automatic publication of AI-generated annotations.
- Fully autonomous research agents.
- Native mobile applications.
- Social networking and messaging.
- Public contribution marketplace.
- Automated claims about historical story origins.
- Dedicated graph database.
- Large-scale multilingual translation.
- Automated voice generation for all stories.

These may be considered after the initial product is stable.

---

# 13. Definition of Success

The initial public release should demonstrate:

1. A functioning automated source-ingestion pipeline.
2. A structured and searchable folklore catalogue.
3. A working Django API.
4. A functioning React frontend.
5. A Dagster-orchestrated data pipeline.
6. Databricks-based analytical transformations.
7. Celery background processing.
8. An evidence-backed narrative comparison experience.
9. An interactive story relationship graph.
10. At least one meaningful agentic workflow.
11. Documented source provenance and rights handling.
12. Automated tests and deployment documentation.

The application should demonstrate practical software engineering, data engineering, platform orchestration, frontend development and responsible AI integration.

**The primary objective is to create a genuinely useful folklore discovery platform while developing deeper practical proficiency in the technologies used to build it.**