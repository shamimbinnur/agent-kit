# Typography

Apply each token with the CSS `font` shorthand. The sizes below assume a 16px root. Let browser text preferences scale the interface.

| Token | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| `--type-page` | 24 / 32px | 600 | Page title, −0.04em tracking |
| `--type-section` | 18 / 24px | 600 | Section headings |
| `--type-metric` | 36 / 44px | 600 | Key values, −0.03em tracking |
| `--type-body` | 14 / 20px | 400 | Controls and list rows |
| `--type-action` | 13 / 20px | 500 | Buttons and tabs |
| `--type-meta` | 12 / 16px | 400 | Timestamps and supporting details |
| `--type-reading` | 16 / 28px | 400 | Long messages and articles |

Use Inter via `--font-ui`. Switch to `--font-mono` for shortcuts and dense time axes. Apply `font-variant-numeric: tabular-nums` to changing values. Allow titles to wrap and keep units with their numbers.
