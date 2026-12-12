# Contributing to OnePalette

Thanks for helping. OnePalette is one HTML file with no build step, so contributing is simple.

## Run it locally

Clone the repo and open `index.html` in your browser. Edit, save, refresh.

## Add a preset

Add a row to the `PR` array in `index.html`, in this order:

```
["Name", bg, panel, text, comments, accent, red, green, yellow, purple, cyan]
```

Use 6-digit hex codes without `#`. Please only add themes whose license allows it, and name the original theme.

## Add an export format

1. Add an entry to `FM` (id, label, install hint) and `EXT` (file extension).
2. Add a branch for your id in the `exp()` function that returns the config text.
3. Test that the output loads in the real tool.

## Pull requests

- Keep the app a single file with no dependencies.
- Check the browser console has no errors.
- Describe what you tested in the PR.
