# DIALOG: Acceptance Tests

## Intent

This file states Given-When-Then acceptance tests for the shadcn/ui **Dialog** package, mapped to GEARS (Given → Where/While, When → When, Then → shall).
Upstream source: <https://ui.shadcn.com/r/styles/new-york-v4/dialog.json> (shadcn/ui, MIT license, Copyright (c) 2023 shadcn).
The tests verify the [user contract](../user/dialog.md) and the [implementation requirements](../dev/dialog.md); item numbering continues from the dev file.

### DIALOG-21

Verifies: [DIALOG-2](../user/dialog.md#dialog-2), [DIALOG-11](../user/dialog.md#dialog-11)

Where a Dialog is rendered with a Trigger and a Content (holding Title, Description, and a body button) and neither `open` nor `defaultOpen` is set, when the page loads, the DOM shall contain the Trigger with `aria-haspopup="dialog"`, `aria-expanded="false"`, and `data-state="closed"`, and shall contain neither the Overlay nor the Content.

### DIALOG-22

Verifies: [DIALOG-3](../user/dialog.md#dialog-3)

Where the Dialog of [DIALOG-21](#dialog-21) is rendered, while the dialog is closed, when the user clicks the Trigger, the Overlay and the Content shall appear as descendants of `document.body`, each of Trigger, Overlay, and Content shall expose `data-state="open"`, and the Trigger shall expose `aria-expanded="true"`.

### DIALOG-23

Verifies: [DIALOG-4](../user/dialog.md#dialog-4)

Where the Dialog contains a Title and a Description, while the dialog is open, when the Content is inspected, it shall expose `role="dialog"`, its `aria-labelledby` shall equal the Title element's `id`, its `aria-describedby` shall equal the Description element's `id`, and the Trigger's `aria-controls` shall equal the Content's `id`.

### DIALOG-24

Verifies: [DIALOG-5](../user/dialog.md#dialog-5)

Where the Content's first focusable element in DOM order is a text input, while the dialog is closed, when the user opens the dialog via the Trigger, `document.activeElement` shall be that input.

### DIALOG-25

Verifies: [DIALOG-6](../user/dialog.md#dialog-6)

While the dialog is closed and keyboard focus is on the Trigger, when the user presses `Space`, the dialog shall open with the Content present in the DOM and `data-state="open"`.

### DIALOG-26

Verifies: [DIALOG-6](../user/dialog.md#dialog-6)

While the dialog is closed and keyboard focus is on the Trigger, when the user presses `Enter`, the dialog shall open with the Content present in the DOM and `data-state="open"`.

### DIALOG-27

Verifies: [DIALOG-6](../user/dialog.md#dialog-6), [DIALOG-7](../user/dialog.md#dialog-7)

Where the Content's focusable elements are a body button followed by the built-in close button, while the dialog is open and focus is on the last focusable element inside the Content (the built-in close button), when the user presses `Tab`, focus shall move to the first focusable element inside the Content and shall not reach any element outside the Content.

### DIALOG-28

Verifies: [DIALOG-6](../user/dialog.md#dialog-6), [DIALOG-7](../user/dialog.md#dialog-7)

Where the Content's focusable elements are a body button followed by the built-in close button, while the dialog is open and focus is on the first focusable element inside the Content, when the user presses `Shift + Tab`, focus shall move to the last focusable element inside the Content and shall not reach any element outside the Content.

### DIALOG-29

Verifies: [DIALOG-6](../user/dialog.md#dialog-6)

While the dialog is open, when the user presses `Escape`, the Overlay and the Content shall be removed from the DOM and `document.activeElement` shall be the Trigger.

### DIALOG-30

Verifies: [DIALOG-6](../user/dialog.md#dialog-6), [DIALOG-8](../user/dialog.md#dialog-8)

While the dialog is open and keyboard focus is on the built-in close button (respectively a `DialogClose` element inside the Content), when the user presses `Enter` or `Space`, the Overlay and the Content shall be removed from the DOM and `document.activeElement` shall be the Trigger.

### DIALOG-31

Verifies: [DIALOG-8](../user/dialog.md#dialog-8)

While the dialog is open, when the user clicks the built-in close button, the Overlay and the Content shall be removed from the DOM, `document.activeElement` shall be the Trigger, and the Trigger shall expose `aria-expanded="false"` and `data-state="closed"`.

### DIALOG-32

Verifies: [DIALOG-9](../user/dialog.md#dialog-9)

While the dialog is open, when the user presses a pointer down and clicks on the Overlay outside the Content, the Overlay and the Content shall be removed from the DOM.

### DIALOG-33

Verifies: [DIALOG-10](../user/dialog.md#dialog-10)

Where the page holds scrollable content and a sibling element next to the Dialog, while the dialog is open, when the document is inspected, the sibling element shall expose `aria-hidden="true"`, the `body` element's computed `pointer-events` shall be `none`, the `body` element's computed `overflow` shall be `hidden`, and the elements inside the Content shall remain clickable.

### DIALOG-34

Verifies: [DIALOG-11](../user/dialog.md#dialog-11)

Where a Dialog is rendered with `defaultOpen` set to `true` and no `open` prop, when the page loads, the Content shall be present in the DOM with `data-state="open"` without any user interaction.

### DIALOG-35

Verifies: [DIALOG-12](../user/dialog.md#dialog-12)

Where a Dialog is rendered with `open={true}` and an `onOpenChange` spy, while the dialog is open, when the user presses `Escape`, the spy shall be called once with `false` and the Content shall remain in the DOM until the consumer re-renders with `open={false}`, whereupon the Content shall be removed.

### DIALOG-36

Verifies: [DIALOG-13](../user/dialog.md#dialog-13), [DIALOG-16](../dev/dialog.md#dialog-16)

Where a Dialog renders its Content with `showCloseButton={false}` and no `DialogClose` children, while the dialog is open, when the Content is inspected, it shall contain no `button` with the screen-reader-only text `Close` and no element with `data-slot="dialog-close"`.

### DIALOG-37

Verifies: [DIALOG-14](../user/dialog.md#dialog-14), [DIALOG-18](../dev/dialog.md#dialog-18)

Where one Dialog renders a Footer with `showCloseButton={true}` and another renders a Footer with the prop omitted, while both dialogs are open, the first Footer shall contain, after its children, a single `button` labeled `Close` carrying the registry Button `outline`-variant classes and `data-slot="button"`, and the second Footer shall contain no such button; when the user clicks the first Footer's close button, that dialog's Overlay and Content shall be removed from the DOM.

### DIALOG-38

Verifies: [DIALOG-15](../dev/dialog.md#dialog-15), [DIALOG-16](../dev/dialog.md#dialog-16)

Where a Dialog composes Trigger, Content, Header, Title, Description, and Footer, while the dialog is open, when the DOM is inspected, each rendered part shall expose its `data-slot` attribute (`dialog-trigger`, `dialog-overlay`, `dialog-content`, `dialog-header`, `dialog-title`, `dialog-description`, `dialog-footer`, `dialog-close` on the built-in close button), including an element with `data-slot="dialog-overlay"` that the consumer never mounted.

### DIALOG-39

Verifies: [DIALOG-1](../user/dialog.md#dialog-1)

Where a Dialog composes all parts of [DIALOG-1](../user/dialog.md#dialog-1), while the dialog is open, when the parts are inspected, the Title shall be an `h2` element, the Description shall be a `p` element, the Overlay shall cover the full viewport behind the Content, and the built-in close button shall sit in the Content's top-right corner containing an `svg` icon and the screen-reader-only text `Close`.
