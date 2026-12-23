# Editorial UI Design

[简体中文](README.zh-CN.md)

A reusable Agent Skill for creating bright, editorial application interfaces with classical serif typography, porcelain-silver canvases, translucent cards, crisp white rims and restrained charcoal accents. It works with existing web applications and does not require a particular JavaScript framework, backend, paid font or external design service.

## Install and use

Clone or download this repository, then copy the `editorial-ui-design/` directory into your agent's skills directory. In an Agent Skills-compatible environment, ask it to use **editorial-ui-design**. For other tools, provide `SKILL.md` and its referenced files as context. Example prompt:

> Use editorial-ui-design to restyle the account settings and associated controls in this app. Preserve functionality and content, match the established components, and check the result at 390px, 768px and 1440px.

Open `editorial-ui-design/assets/demo.html` locally in a browser for a dependency-free sample, or use the prefixed CSS and semantic markup as a starting point. The package supplies design guidance and illustrative code; it does not automatically edit a target application.

## Design language

| Layer | Pattern |
| --- | --- |
| Canvas | #F5F6F8, luminous cool-white appearance |
| Ink | #2E3036, strong #22242A, secondary #566163 |
| Typography | Times New Roman / Chinese Song-style serif, 16px body, 32–40px title, 20px section headings |
| Layout | Floating 224px navigation, 20px outer inset, aligned workspace capped around 1060px |
| Surfaces | 26px cards, 30px outer chrome, nested 14px controls, pill actions |
| Material | Pale glass, white specular inset rims and low-opacity layered shadows; one blur layer per stack |
| Responsive | Single-column cards and compact navigation below 760px; wrap actions and preserve readability |
| Accessible | Visible keyboard focus, readable ink, high contrast/solid material fallbacks, native controls and semantic landmarks |

## Integration

1. Audit the target app's tokens, layouts, fonts and interaction components.
2. Map its own primitives to the token values and keep any existing brand identity and behavior.
3. Apply the glass only to top-level surfaces, with calm flat inner controls and separators.
4. Verify all states (hover, focus, empty, error, disabled), keyboard navigation, 200% zoom, narrow screens and long translated copy.
5. Render and inspect actual screens before declaring the redesign complete. Use local/system serif fallbacks unless you have separately licensed fonts.

The sample uses a CSS-only material approximation; no optical refraction shaders, proprietary effects or animations are included. It is not an admin dark-theme system. Accessibility depends on actual content and rendered contrast; the sample is not an accessibility certification.

## Files

- `editorial-ui-design/SKILL.md`: agent procedure and decision rules.
- `editorial-ui-design/references/design-system.md`: token rationale, layout and component specifications.
- `editorial-ui-design/references/acceptance.md`: review checklist.
- `editorial-ui-design/assets/editorial.css`: scoped reusable CSS.
- `editorial-ui-design/assets/demo.html`: self-contained example using synthetic content.

MIT licensed. See [LICENSE](LICENSE).
