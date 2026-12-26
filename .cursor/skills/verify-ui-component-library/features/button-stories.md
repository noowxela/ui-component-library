# Button stories

A consumer browses the Button variants (Primary, Secondary, Large, Small, Warning) in Storybook.

## Sub-features

- `button-primary` renders the primary button.
- `button-variants` renders each variant.
- `button-click` responds to a click.

## How to get to it (user POV)

- Open Storybook and pick `Example/Button` in the sidebar, or open the story iframe directly.

## Driving it with verify-web

- `$V browser goto '/iframe.html?id=example-button--primary'`; `$V browser aria`; expect a `button`. `$V browser screenshot button-01-primary`.
- Repeat for `example-button--warning` etc.

## Gotchas

- Opening `/` shows the manager shell; the story itself is inside the preview iframe.
