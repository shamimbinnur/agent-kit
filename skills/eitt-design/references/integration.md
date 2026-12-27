# Integrate EITT tokens

Use [tokens.css](../assets/tokens.css) as the source for EITT values. Check the target's global style entry, theme selectors, variable formats and component library before editing. Reuse an existing mapping on subsequent runs. Keep imports and asset paths inside the application.

## Existing theme

Match roles by use. A project's primary color might mean a brand link, while EITT uses primary for the main button fill. Preserve existing names and value formats, including channels consumed inside color functions. Avoid overwriting generic properties such as `--background` globally for a single new view.

For example, if the app already defines a panel, ink and action pair, adapt those roles inside the feature.

```css
.orders {
  --workspace: var(--app-panel);
  --typo-primary: var(--app-ink);
  --primary: var(--app-action);
  --on-primary: var(--app-action-text);
}
```

Replace the example names with real project tokens. Check both themes and all interactive pairs. If an existing role fails contrast, adjust the pair within scope. Keep the app's theme switch and persistence mechanism. In a component library, update the applicable theme or variant API and reuse the library's focus and keyboard behavior.

## Tailwind

Use the project's existing utilities and theme setup. Add missing semantic roles to its existing theme entry. For example, when the EITT variables are available, a primary button can use `bg-[var(--primary)] text-[color:var(--on-primary)] hover:bg-[var(--primary-hover)] active:bg-[var(--primary-pressed)]`. Prefer equivalent named utilities when present. Keep focus styles and disabled behavior on the shared button. Follow project rules for creating stylesheets.

## New CSS theme

If the project has no theme and allows a stylesheet, copy the asset into its source tree and load it once from the global style entry. It sets root variables and the native color scheme. Light is the default. Set `data-theme="dark"` on the HTML element for dark mode. The font stacks use installed fonts and system fallbacks.

```css
.workspace {
  background: var(--workspace);
  color: var(--typo-primary);
  font: var(--type-body);
  padding: var(--space-4);
  border-radius: var(--radius-workspace);
}
```

Apply the tokens to real components. Check computed styles after loading the app, including overlays rendered outside a scoped feature. Ensure theme overrides reach those elements.
