# Project Spec: Elsewhere

**Version:** 0.2  
**Status:** Product direction updated; architecture subject to validation

## 1. Product vision

Build an interactive digital folklore platform that makes traditional stories easier to discover, explore, compare, and understand across cultures.

The primary experience is an interactive, illustrated terrestrial globe. Users should be able to rotate the world, explore geographical regions, discover stories associated with places, and follow connections between narratives across cultures.

The product combines:

- A literary and cultural archive.
- An interactive geographical discovery experience.
- A comparative storytelling research tool.
- An interconnected graph of stories, motifs, and traditions.
- An optional community archive for preserving family and oral stories.

The experience should feel like opening an illustrated antique atlas: inviting, curious, detailed, and exploratory, while remaining usable as a modern digital product.

## 2. Product principles

1. **Discovery first:** the interface should encourage exploration rather than feel like a database.
2. **Geographical context matters:** stories should be discoverable through places, regions, and cultural associations.
3. **Provenance matters:** every source-backed claim should be traceable.
4. **Cultural context matters:** do not flatten distinct traditions into generic categories.
5. **Comparison matters:** users should be able to understand how narratives resemble and differ from one another.
6. **Human interpretation matters:** AI should assist research, not replace scholarship.
7. **Rights and consent matter:** public accessibility does not imply permission to reproduce.
8. **Extensibility matters:** the platform should eventually support multiple independent collections and community contributions.

## 3. Target audiences

- Readers interested in folklore, mythology, and traditional storytelling.
- Students and researchers studying comparative literature and folklore.
- Educators looking for stories and cultural connections.
- People interested in preserving family and community stories.

## 4. Primary user experience: the interactive globe

### 4.1 Landing experience

The landing page opens with a prominent, interactive 3D globe or 2D map.

Visual direction:
- Antique terrestrial globe combined with illustrated storybook cartography.
- Warm parchment, muted ink, forest green, dusty blue, burgundy, and restrained antique-gold accents.
- Subtle engraved or hand-drawn details.
- Decorative typography and editorial layouts.
- Gentle movement and restrained animation.

The globe should feel tactile and inviting, not like a scientific dashboard or a video-game world map.

The initial view should contain a manageable number of geographical markers or region indicators. Avoid overwhelming users with hundreds of individual story markers.

The landing experience should also provide:
- A clear search entry point.
- An obvious way to browse without interacting with the globe.
- A short explanation of what users can discover.
- A route into featured or curated stories.

### 4.2 Globe interaction

Users should be able to:
- Rotate the globe freely.
- Zoom in and out.
- Select a region or geographical marker.
- Explore clusters of stories associated with an area.
- Open a region or story discovery panel.
- Return to the global view easily.

Interaction should work with mouse, touch, and keyboard-accessible alternatives where practical.

The globe should support progressive disclosure:
1. Global view: broad geographical clusters.
2. Regional view: individual locations and story groupings.
3. Local discovery: specific stories and their metadata.

Do not display every story as a separate marker at the initial zoom level.

### 4.3 Region discovery

Selecting a region should open a contextual panel or page containing:
- Region name.
- Short geographical and cultural introduction.
- Number of associated stories, where meaningful.
- Featured stories.
- Relevant traditions, motifs, and classifications.
- Related regions or story connections.

Users should be able to explore stories without losing their geographical context.

### 4.4 Story discovery

A story entry should display relevant metadata such as:
- Title.
- Alternative titles.
- Source and author/editor.
- Associated region or regions.
- Cultural tradition, where supported.
- Genre and category.
- Tale classification, if available.
- Motifs and themes.
- Related stories.
- Rights and availability status.
- Link to the original source.

The platform must distinguish between a story's source location, claimed geographical origin, and other geographical associations. These must not be treated as equivalent.

### 4.5 Story reading experience

Story pages should feel like editorial reading experiences rather than database records.

Possible elements:
- Story title and subtitle.
- Source and provenance information.
- Geographical context.
- Story text only when display rights permit.
- Editorial annotations.
- Themes and motifs.
- Related stories.
- A small globe or map showing geographical associations.
- Links into comparative exploration.

When the full story cannot be reproduced, provide a concise rights-appropriate description and a link to the original source.

### 4.6 Alternative discovery modes

The globe is the primary discovery interface, not the only one.

Provide:
- Text search.
- Region and country browsing.
- Category and motif filters.
- A conventional list or grid of stories.
- Accessible alternatives to globe interactions.

Users should not be forced to operate a 3D interface to use the platform.

## 5. Core product modules

### Module A: Folklore library and atlas

Discover stories through:
- Geography.
- Cultural tradition.
- Genre and category.
- Themes and motifs.
- Tale classifications.
- Related stories.

The globe is the principal entry point, supported by search and structured browsing.

### Module B: Comparative story exploration

Allow users to select two or more stories and compare them.

Comparison dimensions:
- Narrative structure.
- Shared motifs.
- Characters and character archetypes.
- Plot similarities and differences.
- Cultural adaptations.
- Endings and resolutions.
- Geographical and historical context, where verified.

Support two distinct relationship types:

**Established relationships**
- Based on source metadata, recognised tale classifications, documented groupings, or reviewed scholarship.

**Discovered similarities**
- Suggested through computational similarity, embeddings, or AI-assisted analysis.
- Must be clearly labelled as inferred or suggested, not established fact.

The comparison interface should show supporting evidence and source references wherever possible.

### Module C: Story relationship graph

Represent stories and their connections as an explorable network.

Potential relationship types:
- Same tale classification.
- Shared motif.
- Similar plot.
- Common source.
- Shared geographical association.
- Recurring character archetype.

Users should be able to move from one story to another through meaningful relationships.

Every relationship should have:
- A relationship type.
- Provenance or supporting evidence.
- Verification status.
- Confidence or review information where applicable.

The graph should distinguish verified scholarly relationships from algorithmically suggested ones.

### Module D: Community archive

Allow users to contribute stories from their families and communities.

Potential capabilities:
- Written submissions.
- Audio recordings.
- Original-language submissions.
- Translations.
- Geographical and cultural context.
- Attribution and consent preferences.

This module is optional and should not be required for the core platform to be useful.

### Module E: AI-assisted research and discovery

Potential agents:
- Narrative Research Agent: researches a story and gathers relevant source-backed context.
- Comparative Analysis Agent: helps compare stories and identify possible similarities.
- Archive Curator Agent: suggests metadata, classifications, and relationships for human review.

Agents must have restricted tools and explicit permissions. They must not autonomously publish or modify verified source metadata.

## 6. Initial source and ingestion strategy

### Initial source

The first source of inspiration and data discovery is the University of Pittsburgh's D. L. Ashliman Folklore and Mythology Electronic Texts collection:

https://sites.pitt.edu/~dash/folktexts.html

Also investigate related collection pages, including folktexts2.html.

Do not assume that the collection is openly licensed.

### Source reconnaissance

Before implementing automated ingestion:
1. Inspect the index and collection pages.
2. Identify page types and navigation structures.
3. Identify links to individual stories and external references.
4. Understand how titles, categories, authors, and geographical references are represented.
5. Review copyright notices and applicable permissions.
6. Determine which factual metadata can be extracted and stored responsibly.
7. Contact the collection owner where permission is needed.

### Page classification

Classify discovered pages as:
- INDEX
- COLLECTION
- STORY
- ESSAY
- BIBLIOGRAPHY
- EXTERNAL_REFERENCE
- UNKNOWN

### Ingestion pipeline

1. Discover source pages and links.
2. Classify page types.
3. Extract factual metadata.
4. Preserve source identifiers and provenance.
5. Normalise extracted records.
6. Validate metadata.
7. Record rights status.
8. Persist approved metadata.
9. Track ingestion errors and changes.

Ingestion must be idempotent and source-aware.

Do not publicly republish full copyrighted texts, translations, substantial excerpts, or bulk datasets without an appropriate rights basis.

### Future source support

Design ingestion around source adapters rather than hard-coding all logic to the Ashliman collection.

Future sources could include:
- Public-domain collections.
- Licensed digital archives.
- University folklore collections.
- Community-contributed material.

Each source must have its own provenance and rights records.

## 7. Geography and data modelling

Geographical information is central to the product and must be modelled explicitly.

Avoid a single ambiguous `country` or `origin` field on a story.

Represent geographical associations with a type, such as:
- Claimed origin.
- Source location.
- Collection location.
- Cultural association.
- Setting of the narrative.
- Place of contribution.

A geographical association should preserve:
- Place or region identifier.
- Association type.
- Source or evidence.
- Verification status.
- Optional notes.

Use appropriate geographical identifiers and coordinates where available.

Do not assume that modern political borders accurately represent historical or cultural regions.

The globe should be able to aggregate stories by region and reveal more specific associations as users zoom in.

## 8. Proposed data architecture

Use a Bronze/Silver/Gold medallion architecture for the data engineering layer.

**Bronze**
- Raw source metadata.
- Source discovery results.
- Extraction records.
- Original source references.
- Ingestion timestamps and hashes.

**Silver**
- Cleaned and normalised story metadata.
- Standardised geographical references.
- Normalised classifications and motifs.
- Validated provenance and rights information.
- Deduplicated records.

**Gold**
- Curated story datasets.
- Geographical story aggregations.
- Comparison-ready narrative metadata.
- Relationship datasets.
- Search and discovery datasets.

Use Databricks, PySpark, and Delta Lake for analytical processing and repeatable transformations.

PostgreSQL remains the operational source of truth for the application.

The platform should not depend on Databricks being continuously available.

## 9. Proposed technology stack

### Frontend
- React.
- Vite.
- TypeScript.
- Tailwind CSS.
- shadcn/ui where appropriate.
- React Router.
- TanStack Query.

### Globe and geographical visualisation
- Evaluate globe.gl, built on Three.js, for the primary interactive globe.
- Use Natural Earth or other appropriately licensed geographical datasets.
- Evaluate Leaflet for conventional 2D map views where needed.
- Use React Flow or Cytoscape.js for story relationship graph visualisation.

Do not introduce every visualisation library at once. Validate the globe experience with a small proof of concept first.

### Backend
- Python.
- Django.
- Django REST Framework.
- PostgreSQL.
- pgvector, if semantic search requires it.

### Application background processing
- Celery.
- Redis.

### Data engineering
- Dagster.
- Databricks.
- PySpark.
- Delta Lake.

### Agentic AI
- LangGraph, subject to validation during implementation.
- Configurable LLM provider.
- MCP integrations where they provide a genuine interoperability benefit.

### Development and deployment
- Git and GitHub.
- Docker and Docker Compose.
- Environment-based configuration.
- Low-cost or free hosting where practical.

## 10. Proposed relational data model

Initial entities:

- SourceCollection
- SourcePage
- Story
- NarrativeGroup
- Person
- StoryPerson
- Region
- Place
- StoryGeographicalAssociation
- TaleClassification
- StoryClassification
- Motif
- StoryMotif
- StoryRelationship
- StoryAnnotation
- RightsRecord
- Contribution

Important modelling decisions:

- A story may have multiple geographical associations.
- A geographical association must have a defined relationship type.
- A story may belong to multiple classifications and contain multiple motifs.
- A story relationship must identify its evidence and verification status.
- Rights records must be associated with the relevant source material.
- User contributions must retain consent and attribution information.

Do not create a separate graph database for the initial release. Start with relational relationships in PostgreSQL and evaluate graph-specific infrastructure only if a demonstrated need arises.

## 11. Backend API capabilities

Proposed API groups:

- `/api/stories/`
- `/api/collections/`
- `/api/search/`
- `/api/regions/`
- `/api/places/`
- `/api/geography/`
- `/api/comparisons/`
- `/api/relationships/`
- `/api/graph/`
- `/api/contributions/`

The geography APIs should support:
- Geographical aggregation at different zoom levels.
- Retrieval of story counts and relevant metadata by region.
- Retrieval of stories associated with a selected place.
- Distinguishing different types of geographical association.

Avoid sending the entire story dataset to the frontend to render the globe. Use viewport-aware or region-aware queries and aggregated results.

## 12. Agentic workflow principles

Agents should assist users and curators with research, not act as autonomous authorities.

Every agent workflow should have:
- Defined inputs and outputs.
- Restricted tools.
- Explicit state.
- Validation.
- Error handling.
- Provenance.
- Logging.
- Human approval for consequential changes.

Agent-generated geographical origins, classifications, motifs, and historical interpretations must remain suggestions until reviewed.

Never let an agent autonomously publish a contribution or modify verified metadata.

## 13. Design system and visual identity

### Core visual concept

An illustrated antique terrestrial globe.

Combine:
- Antique cartography.
- Engraved and hand-drawn visual details.
- Storybook illustration.
- Editorial typography.
- Warm archival colours.

### Colour direction

Initial palette:
- Warm ivory and parchment.
- Forest green.
- Muted ink or charcoal.
- Dusty blue.
- Burgundy.
- Restrained antique gold.

Avoid excessive saturation and overly ornate interfaces.

### Typography

Consider:
- Cormorant Garamond or a similar expressive serif for headings.
- DM Sans or Inter for interface text and supporting information.

### Illustrations

Use verified public-domain, licensed, or original illustrations.

Do not rely on AI-generated character art or unlicensed illustrations.

Decorative illustrations should support the archive's identity without interfering with readability.

### Interaction and motion

- Gentle globe rotation.
- Smooth zoom transitions.
- Subtle marker animations.
- Contextual story panels.
- Clear selected-region states.
- Respect reduced-motion preferences.
- Avoid constant movement that distracts from reading.

The globe should remain performant and usable on ordinary laptops and mobile devices.

## 14. Non-functional requirements

- Responsive frontend.
- Accessible navigation and alternative browsing.
- Good loading and empty states.
- Efficient geographical aggregation.
- Idempotent ingestion.
- Reliable background processing.
- Observability and error logging.
- Secure authentication and authorisation where required.
- Rights-aware content display.
- Testable local development environment.
- Portable deployment configuration.

## 15. Development milestones

### Milestone 0: Source reconnaissance and product validation
- Inspect the Ashliman collection.
- Document page types and navigation.
- Understand source metadata and rights.
- Create a source inventory.
- Identify the first useful dataset.

### Milestone 1: Globe proof of concept
- Create a minimal React application.
- Render a 3D globe or 2D map.
- Add a small number of sample geographical markers.
- Implement rotation, zoom, and marker selection.
- Open a contextual story panel when a marker is selected.
- Test performance and interaction.

Do not build the complete backend before validating this experience.

### Milestone 2: Data ingestion foundation
- Implement source discovery.
- Build extraction and normalisation.
- Store provenance and rights information.
- Add validation and idempotency.
- Establish Bronze and Silver datasets.

### Milestone 3: Backend foundation
- Create Django project structure.
- Define initial relational models.
- Implement APIs for stories, regions, places, and geographical associations.
- Connect the frontend to real API data.

### Milestone 4: Data engineering platform
