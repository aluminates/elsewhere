---
inclusion: always
---

# Architecture Principles

## Architectural approach

Build a modular, maintainable application with clear separation between the frontend, operational backend, data engineering workflows, and AI-assisted capabilities.

Prefer a modular monolith initially. Do not introduce microservices without a demonstrated requirement.

## Main components

### Frontend
React, Vite, and TypeScript.

Responsible for:
- Interactive 3D globe.
- Geographical discovery.
- Story search and browsing.
- Story reading.
- Comparison interfaces.
- Relationship graph.
- Contribution interfaces.

The globe is a primary application experience, not a decorative background.

### Globe visualisation

Evaluate globe.gl, built on Three.js, for:
- Globe rendering.
- Rotation and zoom.
- Geographical markers.
- Marker selection.
- Region-level visualisation.

Use aggregated geographical data rather than sending the complete story dataset to the browser.

Support progressive disclosure:
1. Global view: broad geographical clusters.
2. Regional view: individual locations and story groupings.
3. Local discovery: individual stories.

Keep the globe rendering layer separate from API data-fetching and product business logic.

Do not tightly couple application data models to the globe library's internal data structures.

Provide conventional search and list-based alternatives.

### Backend
Django and Django REST Framework own:
- Application business logic.
- API endpoints.
- Authentication and authorisation.
- Operational data.
- Source and rights metadata.
- User contributions.

### Operational database
PostgreSQL is the source of truth for transactional application data.

Use relational models for stories, sources, geographical associations, classifications, motifs, and relationships.

Do not introduce a graph database prematurely.

### Application background processing
Celery and Redis handle application-level asynchronous work:
- Contribution processing.
- Embedding generation.
- Comparisons.
- AI-assisted enrichment.
- Long-running user-requested operations.

### Data orchestration
Dagster orchestrates repeatable data engineering workflows:
- Source discovery.
- Extraction.
- Normalisation.
- Validation.
- Databricks job execution.
- Data quality checks.

Do not use Celery as a substitute for data pipeline orchestration.

### Analytics
Databricks, PySpark, and Delta Lake support Bronze/Silver/Gold analytical processing.

PostgreSQL remains the operational source of truth. Do not make the application dependent on continuous Databricks availability.

### Agentic workflows
Use LangGraph or an equivalent framework when a workflow genuinely requires multi-step agent behaviour.

Agents must have restricted tools, explicit state, validation, provenance, and human approval for consequential changes.

## Geographical data architecture

Geography is a first-class part of the product's data model.

Do not use a single ambiguous country or origin field on Story.

Represent geographical associations with explicit types, including:
- Claimed origin.
- Source location.
- Collection location.
- Cultural association.
- Narrative setting.
- Contribution location.

Preserve the evidence, source, and verification status of each association.

Use stable geographical identifiers and coordinates where available.

Support aggregation at multiple geographical resolutions so the frontend can request appropriate marker density for the current globe view.

Do not equate geographical coordinates with cultural or historical certainty.

## API and visualisation boundary

Django exposes geography-aware APIs.

The frontend requests:
- Aggregated geographical markers.
- Region metadata.
- Stories associated with selected places.
- Related geographical associations.

Avoid transferring all stories to the frontend to render the globe.

The globe should consume normalised API data through a dedicated frontend data layer.

## Architectural boundaries

- Django owns application business logic.
- Celery executes application background tasks.
- Dagster orchestrates data pipelines.
- Databricks processes analytical datasets.
- LangGraph coordinates agentic workflows.
- React owns the user experience.
- The globe library owns globe rendering, not product business logic.

## Design principles

- Prefer explicit interfaces.
- Keep modules cohesive and loosely coupled.
- Make ingestion idempotent.
- Make background tasks retry-safe.
- Preserve provenance across transformations.
- Make important workflows observable.
- Avoid unnecessary infrastructure.

Before introducing a new service, explain its purpose, trade-offs, costs, and simpler alternatives.

Do not silently change an approved architecture decision.