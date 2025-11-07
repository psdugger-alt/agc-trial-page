# AGC Landing Page — Editing Content

This project renders a small marketing/landing page from a single JSON file so non-developers (or editors) can update copy, links and media without touching HTML.

Files
- `test.html` — page shell and renderer that fetches `content.json` and injects the DOM.
- `content.json` — the editable content source (nav, sections, CTAs, media paths).

Quick edit workflow
1. Open `content.json` in your editor.
2. Edit texts, add/remove nav items, reorder sections, or change media paths.
   - `site` contains site-level values (title, subtitle, `cta` array, `portalUrl`).
   - `nav` is an array of `{ id, label, href }` entries.
   - `sections` is an array of objects. Each section may contain:
     - `id` (string) — used for anchors and nav highlighting
     - `title` (string)
     - `accentColor` (string, CSS color) — used for the left border and titles
     - `paragraphs` (array of strings) — each becomes a paragraph; HTML is allowed
     - `cards` (optional array) — each card: `{ title, subtitle, media, mediaType, borderColor, titleColor }`
     - `enroll` (optional boolean) — when true, renders the special enroll block

Notes on HTML in content
- `subtitle` and `paragraphs` support small bits of HTML (eg. <span> for emphasis). The renderer uses `innerHTML` for these fields, so if untrusted users will edit `content.json`, sanitize inputs or switch to plain-text values.

Running locally (required for fetch)
Fetching `content.json` from the filesystem (file://) is blocked by browsers. Start a tiny local server and open the page:

```bash
cd /Users/patriciawood/projects/agc-landing-page
python3 -m http.server 8000
# then open http://localhost:8000/test.html in your browser
```

Troubleshooting
- If you see `Error loading content.json:` in the console, ensure you're serving files over HTTP (see above) and that `content.json` exists at the project root.
- If media (video/image) paths are broken, verify the path relative to the project root and that the files are present.

Recommendations / next steps
- If editors are non-technical, consider moving `content.json` to a simple CMS or a Google Sheet + sync tool.
- For SEO-sensitive pages, consider prerendering or using a static site generator so content is present in the raw HTML for crawlers.
- If multiple editors will update the JSON, add a small JSON schema validator or a GitHub Action to validate structure before merging.

If you want, I can:
- add a JSON schema and a small validator script,
- add a friendly UI for editing `content.json`, or
- add a CI check to validate the JSON shape before merging.
