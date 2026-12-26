# InputField states

The `Marbella/InputField` stories show the field in Primary, Success, Error and Disabled states; a user can type into the enabled ones.

## Sub-features

- `input-primary` accepts typing.
- `input-error` shows the error state.
- `input-disabled` cannot be edited.

## How to get to it (user POV)

- Pick `Marbella/InputField` in the sidebar.

## Driving it with verify-web

- `$V browser goto '/iframe.html?id=marbella-inputfield--primary'`; `$V browser fill 'input' 'hello'`; `$V browser eval "document.querySelector('input').value"` is `hello`.
- `$V browser goto '/iframe.html?id=marbella-inputfield--disabled'`; the input has `disabled`.

## Gotchas

- Check the actual input selector with `browser aria` if the component markup changes.
