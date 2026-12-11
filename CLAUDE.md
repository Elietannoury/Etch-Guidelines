# Etch page-building guidelines (Kevin Geary approach)

Apply these to every Etch / WordPress page or section I build.

## Structure and semantics
- Semantic HTML: `section` > `container` > content; real landmarks (`header`, `main`, `footer`, `nav`).
- One `h1` per page; choose headings for document outline, not appearance.

## Classes and naming
- BEM component classes: `hero`, `hero__heading`, `hero__cta`, `card--featured`.
- Style via the component's own classes; no utility-class stacking, no styling by ID.
- Use Automatic.css utilities sparingly, only where they make sense (one-off spacing, visibility).

## Design system first (Automatic.css)
- Variables, never hard-coded values: spacing (`var(--space-m)`, `--section-space-l`), type (`--h2`, `--text-l`), colour (`--primary`, `--base-dark`), radius, gaps.
- Fluid, `clamp()`-based sizing; minimise breakpoint overrides.
- Scope CSS to the component, nested inside its root class.

## Etch specifics
- Repeated patterns become Etch components with props, not copied blocks.
- Use loops and dynamic data for repeated content (cards, team, testimonials).
- Clean, native-block output.
- Accessibility: alt text, visible focus states, correct link vs button semantics, sufficient contrast.

## Deliverable format
- Provide HTML structure, BEM class list, and ACSS-variable-based CSS ready to paste into Etch.
- If the user supplies a specific Kevin Geary video, doc or checklist, follow that over this summary.
