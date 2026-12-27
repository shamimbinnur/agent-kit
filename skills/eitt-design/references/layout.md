# Responsive layout

Choose the layout by available width. These starting points assume a full-window app. Embedded views can use the same thresholds on their container.

| Width | Shell | Content |
| --- | --- | --- |
| 1024px and up | 96px rail and 16px outer gutter | Inset workspace up to 1550px wide. Start with an 80px toolbar. |
| 768–1023px | Compact top navigation and 16px gutter | Move tabs to a second line. Keep two panes only while each fits. |
| Below 768px | Compact top bar and 8px gutter | Show one pane at a time in task order. Return to the same list position. |

Place the title first, related views beside it and the main action at the end. Let the toolbar grow for wrapping text. Keep navigation stable as data changes.

For a list and reader, start with `clamp(300px, 32%, 440px)` for the list. Allow at least 420px for the reader plus room for dividers and gaps. Switch to one pane earlier if translations or zoom crowd the actions. Test the last row with sticky controls and the mobile keyboard visible.
