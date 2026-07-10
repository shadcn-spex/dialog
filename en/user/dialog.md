# DIALOG: User-Visible Behavior

## Intent

This package pins the user-visible behavioral contract of the **Dialog** component from shadcn/ui (new-york-v4 style).
Upstream source: <https://ui.shadcn.com/docs/components/radix/dialog>; registry item: <https://ui.shadcn.com/r/styles/new-york-v4/dialog.json>.
The upstream project is shadcn/ui, distributed under the MIT license, Copyright (c) 2023 shadcn.
The Dialog is a modal window overlaid on the page that renders its content in a portal, traps focus, and can be dismissed; it composes the Radix UI Dialog primitive [[1]] and follows the WAI-ARIA Dialog (Modal) pattern [[2]].

### DIALOG-1

While the dialog is open, the Dialog shall present the following parts, each rendered as the stated element:

| Part | Rendered as | Visible outcome |
| --- | --- | --- |
| Trigger | `button` | the element that opens the dialog; stays on the page behind the overlay |
| Overlay | full-viewport `div` | covers the whole viewport in black at 50% opacity, behind the content |
| Content | `div` panel | centered in the viewport; bordered, rounded, background-colored, shadowed; width capped at the `sm:max-w-lg` width from the `sm` breakpoint |
| Built-in close button | `button` in the content's top-right corner | an X icon plus screen-reader-only text `Close`; shown at 70% opacity, full opacity on hover (present unless `showCloseButton` is `false`, see [DIALOG-13](#dialog-13)) |
| Header | `div` | groups Title and Description; centered text on narrow viewports, left-aligned from the `sm` breakpoint |
| Footer | `div` | groups action buttons; stacked in reverse order on narrow viewports, in a row aligned to the end from the `sm` breakpoint |
| Title | `h2` | dialog heading in large semibold text |
| Description | `p` | supporting text in the smaller muted foreground color |

### DIALOG-2

While the dialog is closed, the Dialog shall keep the Overlay and the Content absent from the DOM.
While the dialog is closed, the Trigger shall expose `aria-haspopup="dialog"`, `aria-expanded="false"`, and `data-state="closed"`.

### DIALOG-3

While the dialog is closed, when the user clicks the Trigger, the Dialog shall open: the Overlay and the Content shall be mounted under `document.body`, and each of Trigger, Overlay, and Content shall expose `data-state="open"`.
When the dialog opens, the Trigger shall expose `aria-expanded="true"`.

### DIALOG-4

While the dialog is open, the Content shall expose `role="dialog"` [[2]].
Where a Title is present, the Content shall reference the Title's `id` in its `aria-labelledby` attribute.
Where a Description is present, the Content shall reference the Description's `id` in its `aria-describedby` attribute.
While the dialog is open, the Trigger shall reference the Content's `id` in its `aria-controls` attribute.

### DIALOG-5

When the dialog opens, the Dialog shall move keyboard focus into the Content: to the Content's first focusable element in DOM order, or to the Content element itself (which carries `tabindex="-1"`) when it contains no focusable element [[1]].

### DIALOG-6

The Dialog shall implement the following keyboard behavior [[1]]:

| Key | Context | Outcome (shall) |
| --- | --- | --- |
| `Space` | While the dialog is closed and focus is on the Trigger | open the dialog |
| `Enter` | While the dialog is closed and focus is on the Trigger | open the dialog |
| `Space` or `Enter` | While the dialog is open and focus is on the built-in close button or any `DialogClose` element | activate the focused element and close the dialog |
| `Tab` | While the dialog is open | move focus to the next focusable element inside the Content, wrapping from the last focusable element to the first |
| `Shift + Tab` | While the dialog is open | move focus to the previous focusable element inside the Content, wrapping from the first focusable element to the last |
| `Escape` | While the dialog is open | close the dialog and move focus to the Trigger |

### DIALOG-7

While the dialog is open, the Dialog shall keep keyboard focus inside the Content: no sequence of `Tab` or `Shift + Tab` presses shall move focus to an element outside the Content.

### DIALOG-8

While the dialog is open, when the user clicks the built-in close button or any `DialogClose` element, the Dialog shall close and remove the Overlay and the Content from the DOM.
When the dialog closes, the Dialog shall return keyboard focus to the Trigger, and the Trigger shall expose `aria-expanded="false"` and `data-state="closed"`.

### DIALOG-9

While the dialog is open, when the user presses a pointer down on the Overlay or otherwise interacts outside the Content, the Dialog shall close and remove the Overlay and the Content from the DOM (unlike an alert dialog, a regular dialog is dismissed by outside interaction [[1]]).

### DIALOG-10

While the dialog is open, the Dialog shall render as modal: page content outside the portal shall expose `aria-hidden="true"`, the `body` element shall have computed `pointer-events: none` while the Content remains interactive, and the page behind the overlay shall not scroll (the `body` element's computed `overflow` shall be `hidden`).

### DIALOG-11

Where the root is given no `open` prop, the Dialog shall manage its open state internally, starting open when `defaultOpen` is `true` and closed otherwise.

### DIALOG-12

Where the root is given the `open` prop, the Dialog shall render its open state solely from that prop.
While controlled by the `open` prop, when a Trigger click, `Escape` press, outside pointer interaction, or close-element activation requests a state change, the Dialog shall call `onOpenChange` with the requested boolean and shall not change its rendered state until the prop changes.

### DIALOG-13

Where the Content is given `showCloseButton` with value `false`, the Content shall not render the built-in close button.
Where `showCloseButton` is omitted or `true`, the Content shall render the built-in close button in its top-right corner as stated in [DIALOG-1](#dialog-1).

### DIALOG-14

Where the Footer is given `showCloseButton` with value `true`, the Footer shall render, after its children, a close button labeled `Close` styled as the `outline` Button variant.
While the dialog is open, when the user clicks that footer close button, the Dialog shall close and remove the Overlay and the Content from the DOM.
Where the Footer's `showCloseButton` is omitted or `false`, the Footer shall render no such button.

## References

[1]: https://www.radix-ui.com/primitives/docs/components/dialog "Radix UI Primitives: Dialog"
[2]: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/ "WAI-ARIA APG: Dialog (Modal) Pattern"
