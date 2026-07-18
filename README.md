# The Archives

A personal reading catalog. Static site, no framework, no build step — plain
HTML/CSS/JS. Renders a shelf of book covers; click one for a summary and key
concepts. Search box and tag filter on top.

Data lives in [`books.json`](books.json), fetched by `index.html` at page
load. Covers are plain JPEGs in [`covers/`](covers/). There is no backend,
no database, no auth — it's just files, deployed as-is to Netlify.

## Project layout

```
index.html      the entire site: markup, CSS, and rendering JS
books.json      the 23 (and growing) book records
covers/         one JPEG per book, named <id>.jpg
assets/         favicon + OG share image
netlify.toml    deploy config (cache headers for covers/books.json)
```

## Adding a book (six months from now, you've forgotten how this works)

1. **Pick an id.** Lowercase, hyphenated, no spaces — e.g. `atomic-habits`.
   This becomes the book's `id` in `books.json` *and* its cover filename.
2. **Drop the cover in.** Save the cover image as `covers/<id>.jpg`. Any
   reasonable book-cover aspect ratio works; the grid crops to a 2:3 spine.
3. **Add a record to `books.json`.** Copy an existing entry and edit it, or
   append a new object matching this shape:

   ```json
   {
     "id": "some-book",
     "title": "Some Book",
     "subtitle": "Optional Subtitle",
     "author": "Author Name",
     "year": 2024,
     "goodreads": 4.12,
     "cover": "covers/some-book.jpg",
     "tags": ["Business"],
     "summary": "150-250 words of prose.",
     "concepts": [
       "First key idea",
       "Second key idea"
     ]
   }
   ```

   Notes:
   - `subtitle` is optional — omit the key entirely if the book doesn't have one.
   - `goodreads` can be `null` if the book/edition genuinely has no rating.
     Don't invent a number — the UI renders "Not rated" for `null` on purpose.
   - `tags` must come from this closed set (1–2 per book): `Crime`,
     `Leadership`, `Business`, `Self-Development`, `Memoir`, `Fitness`,
     `Reference`. Adding a new tag word here means also deciding if it
     belongs in the filter bar — it'll just show up automatically, since the
     filter chips are generated from whatever tags exist in the data.
   - `cover` is the relative path, always `covers/<id>.jpg`.
   - Order in the file doesn't matter — the page always re-sorts
     alphabetically by title at load time.

4. **Preview locally before pushing** (see below) — `books.json` is loaded
   via `fetch()`, which browsers block on `file://` URLs, so opening
   `index.html` directly won't load any books. You need a local server.
5. **Commit and push.** Netlify auto-deploys on push to `main`.

That's the whole workflow. No JavaScript should ever need to change to add
a book — if it does, something's wrong.

## Local preview

From this folder, run a static server and open it in a browser:

```bash
python -m http.server 8934
# then visit http://localhost:8934
```

(Any static server works — `npx serve`, `php -S localhost:8934`, etc. The
only requirement is serving over `http://`, not opening the file directly.)

## Deployment (Netlify)

`netlify.toml` sets long-lived caching on `covers/*` (they're immutable —
change the filename, not the contents, if a cover needs updating) and a
short cache on `books.json` so new books show up quickly.

To connect this repo to Netlify so pushes auto-deploy:

1. Push this project to a GitHub repo (see below if not done yet).
2. In the [Netlify dashboard](https://app.netlify.com), click **Add new
   site → Import an existing project**.
3. Choose GitHub, authorize if prompted, and pick this repo.
4. Build settings: leave **Build command** blank and set **Publish
   directory** to `.` (the repo root) — there's no build step.
5. Click **Deploy site**. Every push to the default branch redeploys
   automatically; no further config needed.
6. Optional: in **Site settings → Domain management**, set a custom subdomain
   or domain.

## Design

Leather-bound study at lamplight — espresso/walnut tones, warm amber
accents, aged-parchment text. Fraunces (serif, display) + Outfit (sans,
UI), loaded from Google Fonts. This is deliberate; if you're extending the
site, match the existing CSS custom properties in `:root` rather than
introducing new colors.
