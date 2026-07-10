# DIALOG: Implementation Requirements

## Intent

This file states the implementation requirements for the shadcn/ui **Dialog** component (new-york-v4 style): module surface, composition over the Radix UI Dialog primitive [[1]], and the exact class and theme-token contract.
Upstream source: <https://ui.shadcn.com/r/styles/new-york-v4/dialog.json> (shadcn/ui, MIT license, Copyright (c) 2023 shadcn).
Item numbering continues from [the user contract](../user/dialog.md).

### DIALOG-15

The module shall export exactly the following ten components, each spreading its remaining props onto the wrapped element and stamping the listed `data-slot` attribute:

| Export | Wraps | `data-slot` |
| --- | --- | --- |
| `Dialog` | `DialogPrimitive.Root` | `dialog` |
| `DialogTrigger` | `DialogPrimitive.Trigger` | `dialog-trigger` |
| `DialogPortal` | `DialogPrimitive.Portal` | `dialog-portal` |
| `DialogClose` | `DialogPrimitive.Close` | `dialog-close` |
| `DialogOverlay` | `DialogPrimitive.Overlay` | `dialog-overlay` |
| `DialogContent` | `DialogPrimitive.Content` | `dialog-content` |
| `DialogHeader` | `div` | `dialog-header` |
| `DialogFooter` | `div` | `dialog-footer` |
| `DialogTitle` | `DialogPrimitive.Title` | `dialog-title` |
| `DialogDescription` | `DialogPrimitive.Description` | `dialog-description` |

Note: `Dialog` and `DialogPortal` render no DOM element of their own, so their `data-slot` values are not observable in the DOM; all other values shall appear on the rendered elements.
The built-in close button inside `DialogContent` shall also stamp `data-slot="dialog-close"` (see [DIALOG-16](#dialog-16)).
The Radix-wrapping exports shall forward all primitive props, including `asChild` on `DialogTrigger` and `DialogClose`.

### DIALOG-16

The `DialogContent` component shall render, inside a `DialogPortal`, a `DialogOverlay` followed by the primitive Content element, so that consumers never mount the Portal or the Overlay manually.
The Content element shall carry the base classes `fixed top-[50%] left-[50%] z-50 grid w-full max-w-[calc(100%-2rem)] translate-x-[-50%] translate-y-[-50%] gap-4 rounded-lg border bg-background p-6 shadow-lg duration-200 outline-none sm:max-w-lg` plus the following modifier classes:

| Condition | Classes |
| --- | --- |
| `data-state=open` | `data-[state=open]:animate-in data-[state=open]:fade-in-0 data-[state=open]:zoom-in-95` |
| `data-state=closed` | `data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95` |

`DialogContent` shall accept a `showCloseButton` prop typed `boolean` with default `true`.
Where `showCloseButton` is not `false`, `DialogContent` shall render, after `children`, a `DialogPrimitive.Close` element containing the `lucide-react` `XIcon` and a visually hidden (`sr-only`) `span` with the text `Close`.

### DIALOG-17

The module shall define no `cva` variant or size axes; every part's base classes are static.
Each styled part shall carry exactly the following classes before any consumer-supplied `className`, and each part accepting `className` shall merge it after these classes via `cn` so consumer classes win on conflict:

| Part | Classes |
| --- | --- |
| Overlay | `fixed inset-0 z-50 bg-black/50 data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:animate-in data-[state=open]:fade-in-0` |
| Built-in close button | `absolute top-4 right-4 rounded-xs opacity-70 ring-offset-background transition-opacity hover:opacity-100 focus:ring-2 focus:ring-ring focus:ring-offset-2 focus:outline-hidden disabled:pointer-events-none data-[state=open]:bg-accent data-[state=open]:text-muted-foreground [&_svg]:pointer-events-none [&_svg]:shrink-0 [&_svg:not([class*='size-'])]:size-4` |
| Header | `flex flex-col gap-2 text-center sm:text-left` |
| Footer | `flex flex-col-reverse gap-2 sm:flex-row sm:justify-end` |
| Title | `text-lg leading-none font-semibold` |
| Description | `text-sm text-muted-foreground` |

Note: the built-in close button accepts no consumer `className`.

### DIALOG-18

The `DialogFooter` component shall accept a `showCloseButton` prop typed `boolean` with default `false`.
Where `showCloseButton` is `true`, `DialogFooter` shall render, after `children`, a `DialogPrimitive.Close` with `asChild` whose child is the registry `Button` with `variant="outline"` and the text `Close`, so the rendered element is a single `button` carrying the Button `outline`-variant classes and the Button's own `data-slot="button"`.

### DIALOG-19

The module shall begin with the `"use client"` directive.
The module shall import the Dialog primitive from the npm dependency `radix-ui` (`Dialog as DialogPrimitive`) [[1]], the `XIcon` icon from `lucide-react`, the `Button` component from the registry `button` item, and the `cn` class-merging utility from `@/lib/utils`.
The registry item's declared npm dependency list is `["radix-ui"]` and it declares no registry dependency list; the consuming project shall therefore provide `react`, `lucide-react`, and the `button` registry item itself.

### DIALOG-20

The classes owned by this module shall consume exactly the following semantic theme tokens:

| Token | Consumed by | Class |
| --- | --- | --- |
| `--background` | Content; built-in close button | `bg-background`; `ring-offset-background` |
| `--border` | Content | `border` |
| `--ring` | built-in close button | `focus:ring-ring` |
| `--accent` | built-in close button | `data-[state=open]:bg-accent` |
| `--muted-foreground` | Description; built-in close button | `text-muted-foreground`; `data-[state=open]:text-muted-foreground` |
| `--radius` | Content | `rounded-lg` (via the theme's `--radius-lg: var(--radius)`) |

The Overlay shall use the non-token color `bg-black/50`.
The built-in close button's `rounded-xs` uses Tailwind's default radius scale, which is not derived from `--radius`.
The Footer's optional close button additionally consumes the button package's tokens (e.g. `--background`, `--accent`, `--accent-foreground`, `--input`) through its `outline` Button variant per [DIALOG-18](#dialog-18).

## References

[1]: https://www.radix-ui.com/primitives/docs/components/dialog "Radix UI Primitives: Dialog"
