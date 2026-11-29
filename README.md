# Shadab Khan — Retention, Lifecycle & Growth Portfolio

Single-page portfolio for a senior CRM, Retention & Growth professional. Dark
editorial design by default with a designed Light theme, a signature animated
customer-lifecycle loop (pure SVG + JS, no video or images), tools/channels
sliders, an experience timeline, and a downloadable résumé.

Self-contained **HTML + CSS + vanilla JS** with no external dependencies
(fonts are self-hosted, see below). Free to host on GitHub Pages, Netlify, or Vercel.

## Files

| Path | What it is |
|---|---|
| `index.html` | All content, organised by section comments |
| `styles.css` | All styling — palette & type tokens at the top of the file |
| `script.js` | Theme switch, lifecycle animation, sliders, reveals, tabs, accordions, carousel, cert lightbox, portrait tilt |
| `resume/Shadab-Khan-Resume.pdf` | The résumé behind the Contact "View résumé" / download buttons |
| `images/profile.webp`, `images/profile.jpg` | Portrait in the About section |
| `certs/` | Certificate images (see below) |
| `images/og-image.jpg` | 1200×630 card shown when the link is shared (LinkedIn, WhatsApp, X) |
| `robots.txt`, `sitemap.xml` | Crawl rules and sitemap for search engines. Update `<lastmod>` in the sitemap when content changes |
| `favicon.*`, `favicon-48.png`, `apple-touch-icon.png`, `icon-192.png`, `site.webmanifest` | Browser / search-result icons |
| `404.html` | Not-found page (GitHub Pages serves it automatically; marked `noindex`) |

SEO tags (canonical, Open Graph, Twitter card, and the JSON-LD `Person`
structured data) live in the `SEO` block at the top of `index.html`. If you
change your job title, employer or headline, update them there too.

## Everyday updates

### Update your résumé
1. On GitHub, open the `resume/` folder, click `Shadab-Khan-Resume.pdf`, then
   the **⋯** menu → **Delete file** → **Commit changes**.
2. Back in `resume/`, click **Add file → Upload files**, drop in your new PDF
   and **Commit changes**.

Make sure the uploaded file is named exactly `Shadab-Khan-Resume.pdf` (not
`...pdf.pdf` — if it is, rename it on GitHub with the pencil icon). Nothing
else to change: both résumé buttons always load the newest copy. Allow a
minute or two for the site to republish.

### Change your photo
Replace `images/profile.webp` and `images/profile.jpg` (same names). A portrait
around 4:5 and ~900px wide works best. The supplied photo was cropped, resized,
and had its location/device metadata stripped.

### Add a tool or channel to the slider
In `index.html`, find the **Tools** or **Channels** list in the Capabilities
section and add one line, e.g. `<li>Braze</li>`. The slider clones the list and
loops seamlessly at a constant speed however many items there are. Each row's
`data-speed` (pixels/second) and `data-direction` (`left`/`right`) are editable.

### Add a job to Experience
Copy one `<li class="xp">` block in the Experience section. Set
`data-start="YYYY-MM"` and `data-end="YYYY-MM"` (or `"present"`) — the tenure
label ("1 yr 7 mos") is calculated automatically and stays accurate for the
current role.

### Certificates
Each credential has a "view certificate ↗" link
(`<a class="btn btn-solid cred-view" href="certs/<file>" data-cert-title="…">`).
`script.js` opens the image in an on-page lightbox (close with ✕, Esc, or
clicking outside); without JavaScript the link opens the image in a new tab.
The button always shows, so only add the link once the image is in `certs/`.
Add an `<a class="btn btn-line cred-verify">` link when the issuer has a public
verification page.

**Shown now (with proof):** GrowthX Product & Growth Program, The Product
Folks Product-Led Growth 2023, MoEngage CELP 2023, CleverTap University
(6 course certifications, 2026; courses listed as chips under the name),
HubSpot Academy Email Marketing Certified (2026), HubSpot Marketing Hub
Software Certified (2026), Klaviyo Practitioner (Nov 2026), Braze Certified
Marketing Specialist (Nov 2026, Credly verify link).

**Hidden until there is proof:** Klaviyo CRM Strategist and Google Analytics sit inside an HTML comment at the end of the credentials list in
`index.html`. To show one, move it out of the comment, drop its certificate
image into `certs/`, point its `cred-view` link at it, and add a
`cred-verify` link if the issuer has one.

## ⚠️ Bump the cache version after editing CSS/JS

`index.html` loads `styles.css?v=N` and `script.js?v=N` (both currently `22`).
**Every time you edit either file, increase that number** in both places, or
returning visitors keep running the old cached files.

## Theme switch

| Label | What it is |
|---|---|
| **Dark** (moon) — *default* | Ink ground, paper-white type, acid-lime accent |
| **Light** (sun) | Cool paper ground, navy type, vivid indigo accent |

Saved to `localStorage` and applied before first paint. Edit palettes via the
tokens at the top of `styles.css`: `:root` is Dark, `[data-theme="light"]` is
Light. To make Light the default, swap the two blocks and change `"light"` to
`"dark"` in the small `<script>` in `index.html`'s `<head>`.

## Deploy to GitHub Pages (free)

1. Create a repository (name it `<your-username>.github.io` for a clean root URL).
2. Upload **everything** — `index.html`, `styles.css`, `script.js`, `README.md`
   and the `images/`, `resume/`, `certs/`, `fonts/` folders — to the `main` branch.
3. Repo → **Settings → Pages** → Source: `Deploy from a branch` → `main` / `/ (root)` → Save.
4. Live in ~1 minute at `https://<your-username>.github.io/<repo-name>/`.
   Every push to `main` redeploys automatically.

**Netlify/Vercel:** import the repo (no build command, root publish directory),
or drag-and-drop the folder at app.netlify.com/drop.

## Fonts (self-hosted)

Fonts live in `fonts/` and are declared with `@font-face` at the top of
`styles.css` (Space Grotesk 400/500, Inter 400/500/600, IBM Plex Mono
400/500, Latin subset). Serving them from this site instead of Google Fonts
removes two third-party connections from the first load. If you ever use a
new weight (e.g. `font-weight: 700`), add the matching `.woff2` file and an
`@font-face` rule. Licenses: `fonts/LICENSE-*.txt` (SIL OFL 1.1).

## How the JavaScript is structured

`script.js` registers each feature through a `feature(name, fn)` wrapper that
isolates it in its own `try/catch`: if one feature fails on some browser, every
other feature still runs and a warning goes to the console.

## Performance & accessibility

- No frameworks, no trackers; self-hosted fonts; portrait ~42 KB WebP, lazy-loaded.
- Semantic HTML, skip link, visible focus states, accessible accordions, tabs
  and switch; Esc closes the menu and lightbox; sliders pause on hover/focus.
- Scroll reveals and hover motion respect `prefers-reduced-motion`. The small,
  slow decorative loops (lifecycle diagram, sliders, portrait float) keep
  running by design.
