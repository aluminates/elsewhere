---
inclusion: auto
name: frontend-design
description: Use when designing, implementing, modifying, or reviewing React components, pages, layouts, styling, navigation, maps, graphs, or other frontend experiences.
---

# Frontend Design and Implementation

## Design direction

The product should feel like a carefully designed literary and cultural
archive, not a generic SaaS dashboard.

Visual qualities:
- editorial;
- literary;
- exploratory;
- warm;
- restrained;
- slightly storybook-like.

Avoid:
- generic admin-dashboard layouts;
- excessive gradients;
- unnecessary glassmorphism;
- childish fantasy styling;
- excessive animation;
- decorative elements that obstruct reading.

## Visual language

Initial design direction:

- warm ivory or parchment-inspired backgrounds;
- forest green as a primary accent;
- restrained burgundy and muted gold;
- strong typographic hierarchy;
- generous whitespace;
- carefully considered page layouts.

Typography may combine an expressive serif for editorial headings with
a clean sans-serif for interface text.

Treat these as design directions, not rigid requirements.
Maintain contrast and readability.

## Product experience

Prioritise:
- browsing and discovery;
- readable story pages;
- clear geographical context;
- intuitive comparisons;
- understandable relationship graphs;
- accessible navigation.

The experience should encourage exploration without overwhelming users.

## React implementation

The developer is learning frontend engineering.

Explain:
- component composition;
- props and state;
- hooks;
- routing;
- asynchronous data fetching;
- form handling;
- TypeScript types;
- responsive layout decisions.

Prefer small, reusable components with clear responsibilities.

Do not create excessively generic component abstractions.

Keep API calls and data-fetching concerns organised rather than embedding
all application logic inside presentation components.

## Accessibility and responsiveness

- Use semantic HTML.
- Provide accessible labels.
- Support keyboard navigation.
- Maintain sufficient colour contrast.
- Avoid relying on colour alone to communicate meaning.
- Design for desktop and mobile layouts.
- Include loading, empty, and error states.

## Visualisation

Use maps and relationship graphs only where they improve understanding.

Potential tools include Leaflet for geographical maps and React Flow or
Cytoscape.js for relationship visualisation.

Explain the trade-offs before introducing a visualisation library.

## Assets and illustrations

Do not generate AI illustrations by default.

Use only assets whose usage rights are understood.
Preserve attribution where required.

The interface should remain visually coherent even when no illustrations
are available.