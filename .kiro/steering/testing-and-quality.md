---
inclusion: auto
name: testing-and-quality
description: Use when creating, modifying, debugging, or reviewing application code, data pipelines, APIs, database models, background tasks, or infrastructure configuration.
---

# Testing and Engineering Quality

## General expectations

Tests are part of implementation, not an optional final step.

For every feature, identify the appropriate testing levels before
implementation.

Prefer meaningful tests over maximising coverage numbers.

## Backend testing

Use pytest and the appropriate Django testing utilities.

Test:
- model behaviour and constraints;
- serializers and validation;
- API permissions and response behaviour;
- business logic;
- error handling;
- background task behaviour;
- database interactions.

Keep unit tests isolated where possible.
Use integration tests when behaviour depends on multiple components.

## Data pipeline testing

Test:
- extraction and parsing;
- schema validation;
- transformation correctness;
- duplicate handling;
- idempotency;
- malformed and incomplete records;
- provenance preservation;
- rights-status propagation.

Use small representative fixtures for local tests.

Do not require a live Databricks workspace for every unit test.

Where possible, separate transformation logic from platform-specific
execution so it can be tested locally.

## Frontend testing

Use an appropriate React testing setup.

Test:
- important component behaviour;
- user interactions;
- loading and error states;
- API integration boundaries;
- form validation;
- accessibility basics.

Do not test implementation details when user-visible behaviour is what
matters.

## Agent workflow testing

Test:
- tool input validation;
- tool permission boundaries;
- structured output validation;
- failure and retry behaviour;
- unsupported claims;
- provenance of generated suggestions;
- human approval requirements.

Use deterministic fixtures and mocked model responses where appropriate.

## Quality checks

Before declaring a task complete:

1. Run relevant tests.
2. Run linting and formatting checks where configured.
3. Check type errors where applicable.
4. Review migrations and schema changes.
5. Inspect the final diff.
6. Report failures honestly.

Never claim tests passed unless they were actually executed.

## Database migrations

Explain schema changes before creating migrations.

Do not modify or delete existing migrations casually.

Explain:
- what changed;
- why the change is needed;
- whether data migration is involved;
- how to apply and verify it;
- any rollback considerations.

## Definition of done

A feature is complete only when:
- implementation matches the approved requirements;
- relevant tests exist and pass;
- errors are handled appropriately;
- documentation is updated where needed;
- provenance and rights requirements are respected;
- the developer understands the implementation.