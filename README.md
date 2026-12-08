# Family Calendar Studio

A photo wall calendar designer that runs entirely in the browser. One file, no build step.

## What it does

- Keeps a list of birthdays, anniversaries, and other dates, each tagged by family
- One calendar per family: each calendar shows only the dates with its tags
- Five page designs, switchable at any time
- Photo import from the device, sorted into months by the date taken (EXIF)
- "Fill" places a photo taken on a birthday onto that birthday and uses leftovers for empty boxes
- Face-aware cropping: finds faces in each photo and centers them when the photo is placed
- Photo ranking: scores each photo for sharpness, exposure, faces, smiles and closed eyes
- Near-duplicate check: groups bursts and re-imports of the same shot and keeps the best one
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

The hosted copy at `https://drcaiola.github.io/calendar-studio/` has a Google client ID built in,
so there is nothing to set up there. That client is in Google's "Testing" mode: only Google
accounts added as test users in the Cloud project can sign in, and they see an "unverified app"
notice first. Tested end to end on the hosted copy: sign-in, picking, and download all work with no
server.

A copy hosted at another address needs its own client ID:

1. In the Google Cloud console, create a project and turn on the Google Photos Picker API.
   It is free and needs no billing account.
2. Set up the OAuth consent screen (External, Testing) and add each Google account that will
   use it as a test user.
3. Create an OAuth client ID of type "Web application". Add the site's origin under Authorized
   JavaScript origins (and `http://localhost:8765` for local testing). No redirect URI is needed.
4. Paste the client ID into the Photos tab under "Hosting this page somewhere else?", or replace
   `GP_BUILTIN` in `index.html`.

## Face-aware cropping

Faces are found in the browser with MediaPipe's face detector (loaded from jsDelivr, model from
Google's model host). No photo leaves the device. Each photo is scanned once, in the background,
and the face boxes are saved with the photo record.

- A photo placed from the list or by "Fill" is positioned so its faces sit in the middle of the
  box. Small date boxes also zoom in on the faces.
- Moving or zooming a photo by hand turns this off for that box. "Center on faces" in the large
  photo view, or "Center on faces this month", turns it back on.
- The detector is tuned for faces that are fairly large in the frame. It looks at overlapping
  tiles to catch smaller ones, but it will miss faces in a crowd, in profile, or far away.

## Photo ranking

Each photo gets a quality score from 0 to 100, worked out in the browser in the same background
pass that finds faces:

- Sharpness (half the score): edge strength in the sharpest parts of the photo and on the faces
- Faces: whether there are any, and how large the largest is
- Exposure: too dark, too bright, or heavily clipped
- Smiles, and a penalty when a face has both eyes closed (MediaPipe face landmarker)

Where it shows up: "Fill" uses the best-scoring photo first and leaves out photos flagged Blurry
or Eyes closed, except on a matching birthday. The photo list can be ordered "Best first", and
shows a star on strong photos and Blurry / Eyes closed / Dark labels on weak ones.

The thresholds are hand-set and were checked against a handful of photos with artificial blur and
darkening, not a real photo library. Closed-eye detection has not been checked against a real
closed-eyes photo. Treat the labels as hints.

## Near-duplicates

Each photo gets a 128-bit fingerprint (a difference hash of brightness steps on a 9 x 9 grid) in
the same background pass. Two photos count as similar when their fingerprints differ by at most
32 bits and they were taken within 10 minutes of each other, or by at most 12 bits at any time
(the same photo imported twice, or an edited copy). Groups are ranked by the quality score, with
each Blurry / Eyes closed / Dark label counting against a photo.

- Fill uses only the best photo of each group, and skips a group entirely when one of its photos
  is already in that calendar.
- The photo list hides the weaker similar photos by default ("Hide similar"), and labels photos
  "Best of N", "Similar", or "Similar used".
- The Photos tab offers "Remove N similar photos, keep the best of each". It never removes a photo
  that is placed in any calendar, and asks for a second tap.

Checked on three unrelated photos, each with copies that were blurred, darkened, cropped by 5% and
shifted by 3%: every copy grouped with its original, and unrelated photos stayed at least 55 bits
apart. It has not been checked against real camera bursts, where the subject moves between shots;
photos of the same scene taken minutes apart may or may not group.

## Backup file

Print tab -> "Move to another browser" saves everything (dates, tags, calendars, and optionally
the photos) as one JSON file, and opens such a file in another browser. Opening a backup replaces
what is there.

## Local testing

    python -m http.server 8765

then open `http://localhost:8765`.

## Not built yet

- Holidays other than US

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (see
`LICENSE`). You may use, copy, change, and share this app for any noncommercial purpose: personal
and family use, hobby projects, study, and use by charities, schools, and public bodies. Selling
it, or using it in a business, needs separate permission from the copyright holder.

Versions published before December 8, 2026 were released under Apache 2.0, and copies taken then
keep those terms.

Libraries it loads keep their own licenses: jsPDF (MIT) and MediaPipe Tasks Vision (Apache 2.0).
