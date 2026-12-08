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
- Weeks can start on Sunday or Monday, per calendar
- Print-ready PDF: 26 pages, 11 x 8.5 in landscape, optional 1/8 in bleed, wire binding on the long edge

## Hosting on GitHub Pages

1. Put `index.html` at the root of the `main` branch.
2. In the repo: Settings -> Pages -> Deploy from a branch -> `main`, `/ (root)`.

## How data is stored

When hosted on GitHub Pages, dates and designs are kept in `localStorage` and photos in
IndexedDB, both in that one browser. Nothing syncs between devices and nothing is uploaded.

The same file also runs as a Claude artifact, where it uses Claude's storage instead
(`window.claude.use(...)`). Those calls are skipped when `window.claude` is absent.

## Google Photos

The Photos tab can copy picked photos straight from Google Photos, using the
[Google Photos Picker API](https://developers.google.com/photos/picker/guides/get-started-picker).
There is no server: the page signs in with Google Identity Services, opens Google's own picker in a
new tab, and downloads only the photos picked there. Videos are skipped. A photo picked twice is
added once.

One-time setup, done by whoever hosts the page:

1. In the Google Cloud console, create a project and turn on the Google Photos Picker API.
2. Set up the OAuth consent screen. While the app is in testing, add each Google account that will
   use it as a test user.
3. Create an OAuth client ID of type "Web application". Add the site's origin under Authorized
   JavaScript origins, for example `https://drcaiola.github.io` (and `http://localhost:8765` for
   local testing). No redirect URI is needed.
4. Paste the client ID into the Photos tab. It is stored in that browser's `localStorage` only.

Status: the sign-in, session, and polling code follows Google's reference, and Google's API host
answers cross-origin requests from a browser. It has not been run end to end with a real client
ID. The open risk is the last step: downloading the picked image bytes needs an `Authorization`
header, and Google's image host may refuse that from a browser. If it does, the page says so and
adds nothing, and the fix is a small proxy for the download step.

## Backup file

Print tab -> "Move to another browser" saves everything (dates, tags, calendars, and optionally
the photos) as one JSON file, and opens such a file in another browser. Opening a backup replaces
what is there.

## Local testing

    python -m http.server 8765

then open `http://localhost:8765`.

## Not built yet

- Face-aware cropping and photo-quality ranking
- Holidays other than US
