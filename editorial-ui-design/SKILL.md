---
name: editorial-ui-design
description: Design or refine bright editorial web application interfaces, settings, dashboards, forms, and navigation using classical serif typography, porcelain-silver backgrounds, glass cards, crisp rims, restrained ink and responsive, accessible controls. Use when implementing or reviewing a coherent light visual system without changing application behavior.
---

# Editorial UI Design

## Workflow

1. Inspect existing screens, markup, design tokens, reusable components, fonts and breakpoints. Preserve the target application's own brand, content, logic and interaction patterns. Do not introduce a second theme or redesign unrelated screens.
2. Read [references/design-system.md](references/design-system.md) and map colors, typography, spacing, surfaces, navigation and controls to the target app's existing tokens. Prefer adapting existing primitives to duplicating them.
3. Build a consistent layout: floating desktop navigation; aligned main header; single or paired content cards; clear grouped rows, quiet metadata and capsule actions. Use one backdrop-filter layer per nesting stack, white specular rims and subtle shadow diffusion. Avoid busy gradients, colored icons for every row, unnecessary borders or low-contrast labels.
4. Use semantic navigation, headings, labels, buttons, status text and actual actionable elements. Keep logical reading order. Include meaningful visual focus, sufficient text contrast, enlarged touch targets, solid fallback and user preference handling. Do not disable selection, zoom or keyboard access to mimic a visual reference.
5. Adapt [assets/editorial.css](assets/editorial.css) and [assets/demo.html](assets/demo.html) if useful. These are scoped, framework-neutral examples, not a mandated app layout. Use local serif fallbacks and original target branding; no bundled fonts.
6. Render the target app at narrow mobile, tablet and desktop widths; exercise key interactions and audit [references/acceptance.md](references/acceptance.md). Report what was changed and tested, and any unverified accessibility or compatibility concerns.

## Boundaries

Preserve the existing motion system when present. This skill specifies visual appearance, not custom refraction shaders or an animation engine. Do not copy real account content or credentials into examples. Never promise compliance or production visual validation if only static source was inspected.
