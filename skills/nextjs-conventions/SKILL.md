---
name: nextjs-conventions
description: Apply Agent Kit conventions when building, refactoring or reviewing Next.js App Router routes, layouts, Server and Client Component boundaries, feature folders, types and Tailwind styling. Use for App Router work in JavaScript or TypeScript.
license: MIT
---

# Next.js conventions

Read [App Router conventions](references/app-router.md) for the file layout, naming rules, Tailwind policy and example tree. These are Agent Kit preferences. Follow explicit user instructions and target repository requirements first.

## Establish scope

Locate the target package, source root, route segment, related layouts and nearest comparable feature. Check the installed Next.js version, language, aliases, styling setup and package scripts. Match the project's route parameter and data loading conventions for that version. In a hybrid project, apply these rules only to App Router routes. Leave Pages Router routes in place unless migration was requested.

## Apply the conventions

- **Create.** Keep the page focused on composition. Give each new page a sibling layout, reusing an existing one when present. Use a pass-through layout when there is no shared UI. Put feature-specific code under its feature name and create folders only when they contain files.
- **Refactor.** Limit moves to the requested feature. Preserve route segments, URLs, metadata, data loading, error handling and public APIs. Update affected imports and tests. Promote code to common folders when another feature actually needs it. Keep server-only dependencies outside client import graphs.
- **Review.** Leave files unchanged unless asked for fixes. Cite file locations and explain the impact and smallest correction. Distinguish functional defects from convention differences. A missing pass-through layout is a preference issue by itself.

For example, on a blog detail page that needs a bookmark toggle, keep the article fetch in the server flow. Pass the article ID and initial bookmark state to a small interactive component under `components/blog/`. Keep the article body and layout on the server.

## Verify

Check changed routes, layout nesting, import paths and client boundaries. Run relevant project scripts for lint, types, tests and build as available. Exercise affected navigation and interactions when possible. Report any intentional departures from the conventions, failed checks and untested behavior.
