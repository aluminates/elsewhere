---
inclusion: auto
name: frontend-design
description: Use when designing, implementing, modifying, or reviewing React components, layouts, styling, navigation, the interactive globe, geographical discovery, maps, graphs, or other frontend experiences.
---

# Frontend Design and Implementation

## 1. Overall design direction

The product should feel like an interactive illustrated antique atlas.

Combine two visual influences:

### Antique globe and cartography
- Old terrestrial globes.
- Engraved geographical details.
- Antique map lettering.
- Muted ink and parchment.
- Subtle brass and gold accents.
- Carefully drawn borders and geographical ornamentation.

### Illustrated storybook
- Hand-drawn decorative details.
- Whimsical but restrained landscape illustrations.
- Small visual surprises.
- Illustrated motifs and ornamental elements.
- A sense of curiosity and exploration.

The result should feel literary, warm, imaginative, and credible.

Do not make it look like:
- A generic SaaS dashboard.
- A scientific data-visualisation tool.
- A fantasy video game.
- A children's educational application.
- An excessively ornate historical replica.

## 2. Primary interface: interactive globe

The globe should be a central product feature and a primary route into the archive.

It should be visually prominent on the landing and exploration experiences.

Expected interactions:
- Rotate.
- Zoom in and out.
- Select geographical markers.
- Explore geographical clusters.
- Open contextual region and story panels.
- Navigate from regions to stories.
- Follow relationships between stories.

Use globe.gl or an alternative selected after a proof of concept.

## 3. Progressive disclosure

Do not display every story as a marker simultaneously.

Use three levels of discovery:

1. Global: aggregated story clusters by broad region.
2. Regional: more specific locations and story groupings.
3. Local: individual stories and their metadata.

Marker density and displayed information should respond to zoom level.

When users select a marker, provide a clear indication of what they selected.

Avoid making users hunt for tiny markers.

## 4. Globe visual treatment

The globe should combine geographic recognisability with the antique storybook aesthetic.

Potential treatments:
- Muted parchment-inspired land colours.
- Deep, subdued ocean colours.
- Fine engraved-style borders.
- Restrained antique-gold or ink markers.
- Subtle atmospheric shading.
- Illustrated decorative accents around the globe.
- Gentle, slow rotation when idle.

Do not sacrifice geographical legibility for decoration.

Avoid excessive glow, neon, bright gradients, and dense animated particles.

Do not use decorative details that make markers or labels difficult to read.

## 5. Discovery panels

When a user selects a region or marker, show a contextual panel containing relevant information.

For a region:
- Region name.
- Brief introduction.
- Associated story count where meaningful.
- Featured stories.
- Relevant motifs and classifications.
- Related regions.

For a story:
- Title.
- Short description where appropriate.
- Source.
- Geographical associations.
- Related stories.
- Link to the full story page.

Panels should feel editorial rather than like generic admin modals.

The user should be able to return to the globe without losing their exploration context.

## 6. Story pages

Story pages should prioritise reading.

Use:
- Expressive serif headings.
- Comfortable line length.
- Clear source attribution.
- Well-structured metadata.
- Geographical context.
- Related story links.
- Restrained decorative illustration.

Only display full story text when rights permit.

## 7. Visual language

Initial palette:
- Warm ivory and parchment.
- Forest green.
- Muted ink or charcoal.
- Dusty blue.
- Burgundy.
- Restrained antique gold.

Typography:
- Cormorant Garamond or a similar expressive serif for headings.
- DM Sans or Inter for interface and supporting text.

Maintain strong contrast and readable typography.

Use whitespace deliberately. Do not fill every empty space with decoration.

## 8. React implementation

The developer is learning frontend engineering.

Explain:
- Component composition.
- Props and state.
- Hooks.
- Routing.
- Asynchronous data fetching.
- TypeScript types.
- Responsive layout.
- Globe interaction and event handling.
- How the rendering library interacts with React.

Keep the globe rendering component separate from:
- API requests.
- Geographical data transformation.
- Application state.
- Story and region business logic.

Avoid putting the entire application inside one large globe component.

Prefer small components with clear responsibilities.

## 9. Accessibility and responsiveness

- Use semantic HTML.
- Provide accessible labels.
- Support keyboard navigation.
- Maintain sufficient colour contrast.
- Avoid relying on colour alone.
- Provide search and list-based alternatives to globe interactions.
- Include loading, empty, and error states.
- Respect reduced-motion preferences.
- Ensure usable mobile layouts.

The globe must not be the only way to access information.

## 10. Performance

- Avoid rendering unnecessary markers.
- Aggregate data by geographical resolution.
- Load detailed information only when needed.
- Avoid unnecessary React re-renders.
- Test on ordinary laptops and mobile devices.
- Handle globe initialisation and cleanup correctly.
- Do not fetch the entire story dataset just to render the initial globe.

## 11. Assets and illustrations

Use verified public-domain, licensed, or original illustrations.

Do not rely on AI-generated character art.

Decorative assets should support the identity without compromising readability or accessibility.

## 12. Design implementation rule

Before implementing a major page or visual interaction:

1. Explain the intended user experience.
2. Describe the component structure.
3. Explain relevant visualisation technology.
4. Identify interaction and accessibility considerations.
5. Present important design trade-offs.
6. Obtain approval before substantial implementation.

Build and validate the globe as a small proof of concept before expanding it into the complete application.