# Family Calendar Studio

A photo wall calendar designer that runs entirely in the browser. One file, no build step.

## What it does

- Keeps a list of birthdays, anniversaries, and other dates, each tagged by family
- One calendar per family: each calendar shows only the dates with its tags
- Five page designs, switchable at any time
- Photo import from the device, sorted into months by the date taken (EXIF)
- "Fill" places a photo taken on a birthday onto that birthday and uses leftovers for empty boxes
- Per-photo zoom, position, brightness, and color (desaturate)
- Readable date text over photos: dark shade, color band, or outline
- Flags photos already used in this calendar or in an earlier year's calendar
- Print-ready PDF: 26 pages, 11 x 8.5 in landscape, optional 1/8 in bleed, wire binding on the long edge

## Hosting on GitHub Pages

1. Put `index.html` at the root of the `main` branch.
2. In the repo: Settings -> Pages -> Deploy from a branch -> `main`, `/ (root)`.

## How data is stored

When hosted on GitHub Pages, dates and designs are kept in `localStorage` and photos in
IndexedDB, both in that one browser. Nothing syncs between devices and nothing is uploaded.

The same file also runs as a Claude artifact, where it uses Claude's storage instead
(`window.claude.use(...)`). Those calls are skipped when `window.claude` is absent.

## Not built yet

- Google Photos sign-in (Picker API). Needs a Google Cloud OAuth client ID, and possibly a
  small proxy for downloading the picked photos from a browser-only app. Untested.
- Face-aware cropping and photo-quality ranking
- Holidays other than US; weeks starting on Monday
- Export/import of the saved data as a file, for moving between browsers
