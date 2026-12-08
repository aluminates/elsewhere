---
inclusion: always
---

# Architecture Principles

## Architectural approach

Build a modular, maintainable application with clear separation between
the user-facing product, operational backend, data engineering workflows,
and AI-assisted capabilities.

Prefer a modular monolith initially over microservices.

Do not introduce distributed architecture unless a demonstrated requirement
justifies it.

## Main architectural components

### Frontend
A React application responsible for:
- user interaction;
- story discovery;
- maps and geographical exploration;
- story comparison;
- relationship graph visualisation;
- contribution interfaces.

### Backend
A Django and Django REST Framework application responsible for:
- business logic;
- API endpoints;
- authentication and authorisation;
- operational data;
- source and rights metadata;
- user contributions.

### Operational database
PostgreSQL is the primary source of truth for application data.

Use relational models for stories, sources, classifications, motifs,
regions, relationships, users, and contributions.

Consider pgvector only when a concrete semantic-search requirement exists.

### Application background processing
Celery with Redis handles application-level asynchronous work, such as:
- processing user submissions;
- generating embeddings;
- executing comparisons;
- running AI-assisted enrichment;
- handling long-running user-requested operations.

### Data orchestration
Dagster orchestrates repeatable data engineering workflows, including:
- source discovery;
- ingestion;
- extraction;
- transformation;
- validation;
- data quality checks;
- Databricks job execution.

Do not use Celery as a substitute for data pipeline orchestration.

### Analytics and data processing
Databricks, PySpark, and Delta Lake support analytical processing and
the Bronze/Silver/Gold data architecture.

Do not make the operational application dependent on Databricks being
continuously available.

Maintain a local development path for transformations where practical.

### Agentic workflows
Use LangGraph or an equivalent orchestration framework when a workflow
genuinely requires multi-step agent behaviour.

Do not use an agent for a deterministic task that can be handled by
ordinary application code.

## Data architecture

Use a medallion-style approach for the data engineering layer:

- Bronze: source-derived raw or minimally processed data.
- Silver: cleaned, normalised, validated data.
- Gold: curated datasets and derived analytical outputs.

Preserve source identifiers and provenance through every transformation.

PostgreSQL remains the operational source of truth. Databricks is not
a replacement for the transactional database.

## Architectural boundaries

- Django owns application business logic and transactional operations.
- Celery executes application background tasks.
- Dagster orchestrates data pipelines.
- Databricks processes analytical datasets.
- LangGraph coordinates agentic workflows.
- React presents the user experience.

Avoid duplicating business logic across these layers.

## Design principles

- Prefer explicit interfaces between components.
- Keep modules cohesive and loosely coupled.
- Use idempotent ingestion and transformation operations.
- Make background tasks retry-safe.
- Record errors and execution metadata.
- Make important workflows observable.
- Keep secrets and environment-specific configuration outside source code.
- Avoid premature abstraction and unnecessary infrastructure.

## Architecture decisions

Before introducing a new service, database, framework, or infrastructure
dependency, explain:

1. The problem it solves.
2. Why the existing stack is insufficient.
3. The operational and learning costs.
4. Simpler alternatives.
5. The recommended approach.

Treat architectural decisions as provisional until documented and approved.

Do not silently replace an approved technology.