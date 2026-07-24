# Spine / Cover Prep — how it's used

## The problem it solves

A convincing 3D bookshelf is built from two flat images per book: a **cover** (the
front face) and a **spine** (the side face). Covers are easy to find online. Spines
are not — almost nothing publishes a clean, straight-on spine image, so you have to
photograph your own. But a phone photo of a book on a shelf is shot at an angle, lit
warm, and slightly blurry, which looks wrong the moment it sits next to a crisp cover.

This tool turns that photo into a shelf-ready asset entirely in the browser.

## The workflow

```
  photograph the spine (and cover)
          │
          ▼
  prep.html  →  flatten → white balance → enhance → name → export
          │
          ▼
  <slug>-spine.png  +  <slug>-cover.png     (a matched pair)
          │
          ▼
  drop into your 3D shelf (or an ingest script that files them)
```

## Step by step

The tool is two panels: **Source** (left) and **Result** (right).

1. **Load** a photo of the spine — drop it on the source panel, or click to choose a file.
2. **Map the four corners.** Drag the TL, TR, BR, BL handles onto the real corners of the
   spine (order: TL → TR → BR → BL). A magnifier loupe shows the pixels under each handle;
   click a handle and use the **arrow keys** to nudge 1px (Shift = 10px). The alignment grid
   and per-edge level readout turn green when each edge is within tolerance of true
   horizontal/vertical. A homography then flattens the spine dead-on.
3. **White balance** *(optional).* Click **Eyedrop white**, then click a spot on the flattened
   result that should be white or neutral grey. It removes the photo's color cast. This runs
   first, before the enhancements below.
4. **Match to cover** *(optional).* Drop the book's cover into the reference slot; the tool
   color-matches the spine's tone to the cover so a scanned spine and a downloaded cover look
   like the same edition.
5. **Enhance.** Output height, brightness, contrast, saturation, sharpen, plus **Auto levels**
   for a quick per-channel contrast stretch.
6. **Name it.** Pick the book from the dropdown (populated from the optional `books.js`), hit
   **Auto-name (OCR)** to read the title off the cover, or type a slug. This becomes the
   `<slug>` the exports are grouped under.
7. **Export.** **Cover**, **Spine**, or **Pair** (both, grouped under one slug). Use
   **Set export folder…** to save straight into a folder (Chrome/Edge File System Access API);
   otherwise the files land in Downloads.

## Output format

Two PNGs per book, sharing a slug:

| File | What it is |
|---|---|
| `<slug>-spine.png` | The flattened, corrected spine. |
| `<slug>-cover.png` | The matching cover. |

An ingest step (yours) then files them by slug and points the shelf at them. A shelf
entry typically needs: the spine image, the cover image, the spine's pixel width
(its thickness at shelf height), and a small lean angle.

## Notes

- **Everything is client-side.** Images are read into a `<canvas>` and never uploaded.
- **OCR** lazy-loads Tesseract.js from a CDN only when you click Auto-name, so it needs
  a network connection for that one feature; nothing else does.
- **`books.js`** is optional sample data for the name picker. Replace it with your own
  list or delete it.
