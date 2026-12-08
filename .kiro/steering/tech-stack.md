---
inclusion: always
---

# Technology Stack and Constraints

## Backend

- Language: Python
- Framework: Django
- API: Django REST Framework
- Background tasks: Celery
- Broker and development cache: Redis
- Operational database: PostgreSQL

Use current stable, mutually compatible versions at implementation time.
Do not assume a version without checking the project's dependency files
and official documentation.

## Frontend

- Framework: React
- Build tooling: Vite
- Language: TypeScript
- Styling: Tailwind CSS
- UI components: shadcn/ui where appropriate
- API state management: TanStack Query
- Routing: React Router

The developer is relatively new to frontend engineering.

Prefer straightforward React patterns and explain component state,
props, hooks, routing, asynchronous requests, and TypeScript concepts.

Do not introduce a state management library such as Redux unless justified.

## Data engineering

- Orchestration: Dagster
- Data processing: PySpark
- Analytics platform: Databricks
- Storage format: Delta Lake
- Data architecture: Bronze/Silver/Gold

Use Databricks Free Edition for learning and prototyping where appropriate.
Do not assume it has the capabilities, quotas, networking, or availability
of a paid production workspace.

Keep local development and testing possible without a live Databricks
workspace wherever practical.

## Agentic AI

- Workflow orchestration: LangGraph, subject to validation during the
  implementation phase.
- Model providers: configurable; do not hard-code a provider.
- Tool integrations: MCP where it provides a genuine interoperability benefit.

Use structured outputs, explicit tool permissions, validation, and human
approval for consequential actions.

## Development environment

- Primary editor: VS Code with the Kiro extension.
- Operating system: macOS.
- Version control: Git and GitHub.
- Local environment: Docker Compose where useful.
- Dependency management: choose and document a consistent Python and
  JavaScript dependency workflow.

## Constraints

- Prefer free or low-cost development tools.
- Do not introduce paid APIs or services without explaining the cost.
- Do not assume access to paid Databricks, cloud, or LLM subscriptions.
- Do not commit credentials, tokens, or personal data.
- Keep infrastructure manageable for an individual developer.

## Technology selection rule

The selected stack is a direction, not a requirement to force every
technology into every feature.

If a simpler implementation is more appropriate, explain why before
changing the plan.