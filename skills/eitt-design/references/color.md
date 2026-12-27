# EITT color

Choose a palette for meaning and a step for the element’s role. Keep the token name the same in both themes. For example, a success message can use `green-200` for its background and `green-1020` for its text.

## Semantic colors

Use [tokens.css](../assets/tokens.css) for theme values. Keep the palette below for choosing new combinations. The same role can use different steps in each theme.

| Role | CSS variables | Use |
| --- | --- | --- |
| Layers | `--background`, `--workspace`, `--surface` | Frame and rail, main area, recessed search or list |
| Text | `--typo-primary`, `--typo-secondary` | Body and headings, metadata and hints. `--secondary` aliases secondary text. |
| Edges | `--border`, `--control-border` | Decorative separators, required control outlines |
| Main action | `--primary`, `--primary-hover`, `--primary-pressed` | Keep `--on-primary` for the label in all three states |
| Rows | `--hover`, `--pressed`, `--selected` | Replace the background with the state color. Stacked translucent fills can reduce text contrast. |
| Emphasis | `--accent`, `--chart-line` | Focus and selection markers, trend lines on the workspace |
| Status | `--success`, `--warning`, `--danger` | Pair each with its matching `-bg` role and a clear label |

Use small areas of color. Keep avatar colors stable per identity. Reserve gradients for a single meaningful highlight, such as a live clock. Keep chart labels in text colors.

## Choosing a step

| Steps | Role | Example |
| --- | --- | --- |
| 100–200 | Backgrounds | Page and panel surfaces |
| 300–500 | Interactive components | Default, hover and pressed fills |
| 600–800 | Borders and separators | Dividers and control outlines |
| 900–1000 | Solid fills | Buttons and badges |
| 1010–1020 | Text | Secondary and primary labels |

Use a label or icon alongside status colors. Check contrast in both themes, especially on solid fills. A white label can be hard to read on amber.

## Palettes

Each token follows `{palette}-{step}`. Hex values are sRGB. Use the listed dark values directly. Some solid fills stay the same across themes.

### Gray

Neutral surfaces, controls and text.

| Token | Light | Dark |
| --- | --- | --- |
| `gray-100` | `#FCFCFC` | `#111111` |
| `gray-200` | `#F9F9F9` | `#191919` |
| `gray-300` | `#F0F0F0` | `#222222` |
| `gray-400` | `#E8E8E8` | `#2A2A2A` |
| `gray-500` | `#E0E0E0` | `#313131` |
| `gray-600` | `#D9D9D9` | `#3A3A3A` |
| `gray-700` | `#CECECE` | `#484848` |
| `gray-800` | `#BBBBBB` | `#606060` |
| `gray-900` | `#8D8D8D` | `#6E6E6E` |
| `gray-1000` | `#838383` | `#7B7B7B` |
| `gray-1010` | `#646464` | `#B4B4B4` |
| `gray-1020` | `#202020` | `#EEEEEE` |

### Red

Danger and destructive actions.

| Token | Light | Dark |
| --- | --- | --- |
| `red-100` | `#FFFCFC` | `#191111` |
| `red-200` | `#FFF7F7` | `#201314` |
| `red-300` | `#FEEBEC` | `#3B1219` |
| `red-400` | `#FFDBDC` | `#500F1C` |
| `red-500` | `#FFCDCE` | `#611623` |
| `red-600` | `#FDBDBE` | `#72232D` |
| `red-700` | `#F4A9AA` | `#8C333A` |
| `red-800` | `#EB8E90` | `#B54548` |
| `red-900` | `#E5484D` | `#E5484D` |
| `red-1000` | `#DC3E42` | `#EC5D5E` |
| `red-1010` | `#CE2C31` | `#FF9592` |
| `red-1020` | `#641723` | `#FFD1D9` |

### Green

Success and completed actions.

| Token | Light | Dark |
| --- | --- | --- |
| `green-100` | `#FBFEFC` | `#0E1512` |
| `green-200` | `#F4FBF6` | `#121B17` |
| `green-300` | `#E6F6EB` | `#132D21` |
| `green-400` | `#D6F1DF` | `#113B29` |
| `green-500` | `#C4E8D1` | `#174933` |
| `green-600` | `#ADDDC0` | `#20573E` |
| `green-700` | `#8ECEAA` | `#28684A` |
| `green-800` | `#5BB98B` | `#2F7C57` |
| `green-900` | `#30A46C` | `#30A46C` |
| `green-1000` | `#2B9A66` | `#33B074` |
| `green-1010` | `#218358` | `#3DD68C` |
| `green-1020` | `#193B2D` | `#B1F1CB` |

### Amber

Warnings and conditions that need attention.

| Token | Light | Dark |
| --- | --- | --- |
| `amber-100` | `#FEFDFB` | `#16120C` |
| `amber-200` | `#FEFBE9` | `#1D180F` |
| `amber-300` | `#FFF7C2` | `#302008` |
| `amber-400` | `#FFEE9C` | `#3F2700` |
| `amber-500` | `#FBE577` | `#4D3000` |
| `amber-600` | `#F3D673` | `#5C3D05` |
| `amber-700` | `#E9C162` | `#714F19` |
| `amber-800` | `#E2A336` | `#8F6424` |
| `amber-900` | `#FFC53D` | `#FFC53D` |
| `amber-1000` | `#FFBA18` | `#FFD60A` |
| `amber-1010` | `#AB6400` | `#FFCA16` |
| `amber-1020` | `#4F3422` | `#FFE7B3` |

## CSS example

Load the shared tokens first. The success roles map to green steps 200 and 1020 in both themes.

```css
.success-message {
  background-color: var(--success-bg);
  color: var(--success);
}
```
