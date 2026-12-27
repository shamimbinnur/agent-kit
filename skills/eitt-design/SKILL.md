---
name: eitt-design
description: Build, migrate or review web interfaces using the EITT design system. Use for EITT requests or when a project adopts EITT for its screens, components, themes or accessibility reviews.
license: MIT
---

# EITT design

Give people one calm workspace where they can scan content, understand their selection and find the next action. Start with the [principles](references/principles.md). Identify the main object, primary action, and the state people need to keep when moving between views.

Inspect the target project's components, theme, responsive behavior and styling conventions. Follow the user's scope and existing product requirements. Resolve bundled paths relative to this skill. Keep the application independent of the skill installation.

## Choose the workflow

- **Create.** Sketch the content hierarchy using realistic data. Choose a matching pattern when useful. Build on existing components and cover the relevant loading, empty, error and success states. Avoid adding a navigation rail or dashboard structure to a standalone component.
- **Migrate.** Compare the requested area with EITT. Map existing theme roles first, then update shared primitives where the scope permits. Keep routes, content, interactions, saved state and public component APIs intact. For a local change, scope styles to avoid restyling unrelated screens.
- **Review.** Leave files unchanged unless fixes were requested. Inspect actual screens or code. Report concrete findings in priority order with location, affected state, user impact and a proposed fix. Separate measured issues from checks that need a running app.

## Choose references by decision

| Decision | Read |
| --- | --- |
| Integrate CSS, Tailwind or a theme provider | [Integration](references/integration.md) and [token asset](assets/tokens.css) |
| Map semantic colors or check light and dark states | [Color](references/color.md) |
| Compose a screen and adapt it to smaller widths | [Layout](references/layout.md) and [screen patterns](references/patterns.md) |
| Specify controls, selection, focus and feedback | [Components](references/components.md) |
| Set text hierarchy, density and grouping | [Typography](references/typography.md) and [spacing](references/spacing.md) |
| Choose corners and depth | [Radius](references/radius.md) and [elevation](references/elevation.md) |
| Add symbols and transitions | [Iconography](references/iconography.md) and [motion](references/motion.md) |

## Verify the result

Apply the relevant [accessibility checks](references/accessibility.md). For implementation work, run the project's applicable checks. When a preview is available, exercise the main flow in both themes at narrow and wide widths, including keyboard focus and failure recovery. Report what changed, intentional deviations and checks that remain unverified.
