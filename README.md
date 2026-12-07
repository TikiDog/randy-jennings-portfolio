# Randy Jennings — Illustration portfolio

A single-page portfolio site for illustrator and character designer Randy Jennings.

- `index.html` — the whole site (styles and script included)
- `art/` — artwork images shown in the gallery

To add a piece, put the image in `art/` and add one line to the `ART` list near the bottom of `index.html`:

```js
{src:"art/golden-cricket-01.jpg", title:"The Golden Cricket", cat:"Picture books", note:"Interior spread"},
```

`cat` is one of: Picture books, Character design, Commercial.
