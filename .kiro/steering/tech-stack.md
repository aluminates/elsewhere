---
inclusion: always
---

# Technology Stack and Constraints

## Backend
- Python.
- Django.
- Django REST Framework.
- PostgreSQL.
- pgvector if justified by semantic-search requirements.

## Frontend
- React.
- Vite.
- TypeScript.
- Tailwind CSS.
- shadcn/ui where appropriate.
- React Router.
- TanStack Query.

The developer is relatively new to frontend engineering. Explain component composition, state, props, hooks, routing, API fetching, and TypeScript concepts.

## Globe and geographical visualisation

Primary candidate:
- globe.gl, built on Three.js.

Evaluate it through a small proof of concept before committing to a full implementation.

Potential supporting tools:
- Natural Earth or another appropriately licensed geographical dataset.
- Leaflet for conventional 2D map views.
- React Flow or Cytoscape.js for story relationship graphs.

Do not introduce all visualisation libraries at once.

Explain the difference between:
- Geographical data.
- Globe rendering.
- Application state.
- API data fetching.
- Visual interaction and event handling.

Keep the globe implementation modular so the rendering library can be replaced without rewriting the product's geographical data model.

## Application background processing
- Celery.
- Redis.

## Data engineering
- Dagster.
- Databricks.
- PySpark.
- Delta Lake.
- Bronze/Silver/Gold architecture.

Use Databricks Free Edition for learning and prototyping where appropriate. Account for its quotas and limitations.

Keep local development and transformation tests possible without a live Databricks workspace wherever practical.

## Agentic AI
- LangGraph, subject to validation.
- Configurable model provider.
- MCP where it provides genuine interoperability value.

Use structured outputs, explicit tool permissions, validation, and human approval.

## Development environment
- VS Code with Kiro extension.
- macOS.
- Git and GitHub.
- Docker Compose where useful.
- Environment-based configuration.

## Constraints

- Prefer free or low-cost tools.
- Explain paid services and recurring costs before introducing them.
- Do not assume access to paid cloud or LLM subscriptions.
- Do not commit credentials or personal data.
- Keep the application portable.

## Technology selection rule

The selected stack is a direction, not a reason to force every technology into every feature.

Prefer the simplest maintainable tool that meets the requirement.

Do not add a library merely because it is fashionable or technically interesting.