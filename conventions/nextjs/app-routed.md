# Next.js App Router conventions

## Pages and layouts

- Keep `page.tsx` minimal. Compose imported components and pass only the route parameters or data they need. Extract UI sections, interactions, and reusable logic into separate files.
- Every page route, including the root and dynamic routes, must have its own sibling `layout.tsx`. If the route needs no additional UI, return `children` directly.
- Put shared UI in the nearest common layout. Keep `<html>` and `<body>` in the root layout.
- Use Server Components by default. Put `'use client'` on the smallest component that needs client-side state, event handlers, or browser APIs.

## File organization

- Group page-specific components under `components/<page-name>/`. Use `components/home/` for the homepage and `components/common/` for components shared across pages.
- Use kebab-case for component filenames and PascalCase for React component names. For example, export `ArticleList` from `article-list.tsx`.
- Keep `components/` for React components only. Keep simple component-specific logic inside the component. Place standalone helpers, hooks, data, and constants in `utils/`.
- Mirror page names across `components/<page-name>/`, `utils/<page-name>/`, and `types/<page-name>/`. Group nested routes with their parent page when they share a feature.
- Define types, interfaces, and component props in the corresponding `types/` folder. Use `import type` for type-only imports.
- Use `components/common/`, `utils/common/`, and `types/common/` for shared code. Start page-specific and promote code to the corresponding `common/` folder when another page needs it.
- Avoid imports between different pages. Shared code must not depend on page-specific modules.
- Keep framework-required files such as `route.ts` and `next.config.ts` in their designated locations.
- In JavaScript projects, use the corresponding `.jsx` and `.js` extensions. Follow the project's existing source root and import aliases.

## Tailwind CSS

- In Tailwind projects, write styles directly in JSX using `className`. Use the existing theme tokens, responsive utilities, state variants, and arbitrary selectors.
- Extract repeated styled markup into reusable components. Keep global CSS limited to Tailwind setup, theme tokens, and application-wide defaults.
- If complex styling warrants a separate stylesheet, explain why and ask the user before creating one, including a CSS Module. Keep using inline Tailwind classes unless the user approves.

## Example structure

```text
app/blog/layout.tsx
app/blog/page.tsx
app/blog/[slug]/layout.tsx
app/blog/[slug]/page.tsx
components/blog/article-list.tsx
components/blog/article-card.tsx
components/common/site-header.tsx
utils/blog/get-articles.ts
utils/common/cn.ts
types/blog/article.ts
types/common/components.ts
```

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->