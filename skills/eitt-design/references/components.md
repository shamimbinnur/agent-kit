# Components

Use [semantic colors](color.md) and native controls where possible. Keep accessible names stable as state changes.

## Shared states

| State | Appearance and behavior |
| --- | --- |
| Default | Use body text on the surrounding surface. Give essential boundaries a 1px `--control-border`. |
| Hover | Apply `--hover` to neutral controls. Keep every action reachable by touch and keyboard. |
| Pressed | Use `--pressed` while activating a neutral control. Release on cancellation. |
| Selected | Keep `--selected` and an accent marker or check through hover and refresh. Expose the current or selected state using the element's semantics. |
| Focused | Add a 2px solid `--accent` outline with a 2px offset on focus-visible. Preserve the selection marker. |
| Disabled | Use a muted surface and secondary text. Disable activation and explain unavailable actions nearby. |
| Busy | Keep the control width stable, show a progress label and block duplicate submissions. Announce the result. |
| Error | Use a danger label and a specific recovery action. Preserve input and associate the message with the field. |

## Buttons

Use a short verb, action type, pill corners and 16px horizontal padding. Start with a 44px minimum touch target. Use the primary fill and its hover and pressed variants for the main action. Keep secondary actions quiet. Label destructive actions precisely, such as **Delete permanently**.

## Inputs and dropdowns

Place a persistent label above the field. Use field corners, 12px horizontal padding and a recessed surface. Give search a clear action when populated. Use a native select for simple choices. For a custom listbox, support arrow navigation, Enter to commit and Escape to cancel and restore focus. Mark the selected option visibly.

## Tables and lists

Keep rows flat with quiet separators. Use column headers, align numbers to the end and expose sorting on the active header. Keep row links and checkboxes separately operable. Show the selection count and bulk actions together. Preserve data during refresh. Distinguish an empty collection from a search with no matches.

## Navigation

Use links for destinations and tabs for alternate panels within a view. Mark the current destination with a visible indicator and `aria-current="page"`. Give tabs arrow-key navigation and connect each tab to its panel. Keep a visible focus indicator even on the current item.

## Dialogs and feedback

Name the dialog, move focus inside, contain keyboard focus while modal and restore it to the trigger on close. For irreversible deletion, name the item or count, explain the consequence, focus **Cancel** and require explicit confirmation. Escape cancels. For reversible changes, offer **Undo** near the result. Keep errors visible until resolved.
