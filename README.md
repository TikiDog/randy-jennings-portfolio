# Randy Jennings — Illustration portfolio

A single-page portfolio site for illustrator and character designer Randy Jennings.

- `index.html` — the whole site (styles and script included)
- `art/` — web-sized artwork (`full/`) and gallery thumbnails (`thumb/`)
- `originals/` — the original uploaded files

To add a piece, save a web-sized copy as `art/full/NAME.jpg` (about 2000px) and a smaller one as `art/thumb/NAME.jpg` (about 900px), then add one line to the `ART` list near the bottom of `index.html`:

```js
{id:"NAME", cat:"Characters", title:"Title shown under the image", note:"Short caption"},
```

`cat` is one of: Children's books, Characters, Technical, Logos and apparel, Painting.

## Résumé

Upload the résumé PDF to the top level of this repository named exactly `Randy-Jennings-Resume.pdf`.
The Download Résumé buttons stay hidden until that file exists, then appear on their own.
