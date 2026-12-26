# Header and Page logged-in states

Header and Page stories show `Logged In` (with a Log out button) and `Logged Out` (with Log in / Sign up buttons).

## Sub-features

- `header-logged-in` shows Log out.
- `header-logged-out` shows Log in and Sign up.

## How to get to it (user POV)

- Pick `Example/Header` or `Example/Page` in the sidebar.

## Driving it with verify-web

- `$V browser goto '/iframe.html?id=example-header--logged-in'`; `$V browser text` contains `Log out`.
- `$V browser goto '/iframe.html?id=example-page--logged-out'`; text contains `Log in`.

## Gotchas

- Button labels come from the Storybook example components; confirm with `browser aria`.
