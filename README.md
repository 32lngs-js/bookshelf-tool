# Spine / Cover Prep

A single-file, browser-based tool for turning a phone photo of a book's **spine**
(or cover) into a clean, flattened, color-corrected image, ready to drop onto a
virtual bookshelf.

It exists because a realistic 3D bookshelf needs real spine and cover art at a
consistent, dead-on angle, and phone photos never come out that way: they're shot
at a slight angle, under warm indoor light, with a color cast. This tool fixes all
of that in the browser, then exports a matched `cover` + `spine` pair.

It's the prep step behind the 3D bookshelf on my portfolio site. The shelf lives
there; this is the tool that feeds it.

## What it does

- **Perspective flatten** — drag four handles onto the corners of the spine and a
  homography warps it perfectly straight, with a magnifier loupe and an alignment
  grid whose edges turn green when they hit true horizontal/vertical.
- **White balance** — eyedrop a should-be-white spot to remove any color cast.
- **Enhance** — brightness, contrast, saturation, sharpen, and one-click auto-levels.
- **Match to cover** — color-match a scanned spine to the book's cover so they read
  as the same edition.
- **Name it** — pick from a book list, read the title off the cover with OCR, or type
  a slug.
- **Export** — a matched `<name>-cover.png` / `<name>-spine.png` pair, straight into a
  folder you choose (Chrome/Edge) or to Downloads.

No build step, no dependencies, no server code. Everything runs client-side; your
images never leave the browser.

## Run it

It's a static file. Serve the folder with anything and open `prep.html`:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/prep.html
```

(or `npx serve`, or open `prep.html` directly — a local server is only needed so the
optional `books.js` dropdown can load.)

## Use it

See [`docs/README.md`](docs/README.md) for the step-by-step workflow and how the
exported pair is meant to feed a 3D shelf.

## Output

Two PNGs per book, grouped by a shared slug:

```
<slug>-spine.png     the flattened, corrected spine
<slug>-cover.png     the matching cover
```

Point your shelf (or ingest script) at those and you're done. The `books.js` file is
optional sample data for the name picker; swap in your own or delete it.

## License

MIT — see [LICENSE](LICENSE). Fork it, use it, make your own shelf.
