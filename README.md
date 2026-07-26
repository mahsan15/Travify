# Travify — Avenora travel template

A static HTML/CSS/JS site exported from Webflow, reorganised so it can be hosted
anywhere and edited by hand. There is no build step: every page is plain HTML and
every path is relative, so the folder works from a web server, from a subdirectory,
or straight off a USB stick.

## Run it locally

Any static file server will do. From the project root:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

or

```bash
npx serve .
```

Opening `index.html` directly with `file://` mostly works too, but a server is
recommended — some browsers block the background video and font loading over `file://`.

## Deploy it

Upload the whole folder as-is. It works unmodified on Netlify, Vercel, Cloudflare
Pages, GitHub Pages, S3, or any shared host. Because all links are relative rather
than absolute, it also works when served from a subdirectory such as
`example.com/travify/`.

## Structure

```
.
├── index.html                  home page
├── 404.html                    not-found page
├── style-guide.html            typography, colours and component reference
├── changelog.html
├── license.html
│
├── destinations/               one page per destination
│   ├── bali-island-escape.html
│   ├── malibu-cliff-retreat.html
│   ├── modern-desert-haven.html
│   ├── santorini-private-escape.html
│   └── santorini-sunset-tour.html
│
├── packages/                   one page per travel package
│   ├── 7-day-bali-wellness-journey.html
│   ├── maldives-honeymoon-stay.html
│   ├── morocco-desert-experience.html
│   ├── private-dining-experience.html
│   └── thailand-bali-wellness-journey.html
│
└── assets/
    ├── css/travify.css         all site styles (single stylesheet)
    ├── js/                     Webflow runtime
    ├── vendor/                 third-party libraries
    ├── images/                 photography
    ├── icons/                  UI icons
    ├── favicon/                favicons and touch icon
    └── video/                  hero background video
```

### `assets/js/`

Webflow splits its runtime into a shared part and a per-page-template part. Each
page loads the two shared files plus the one bundle for its own template.

| File | Loaded by |
| --- | --- |
| `webflow-interactions.js` | every page (Webflow IX2 animations, navbar, dropdowns) |
| `webflow-lottie.js` | every page (Lottie player) |
| `page-home.js` | `index.html` |
| `page-destination.js` | everything in `destinations/` |
| `page-package.js` | everything in `packages/` |
| `page-404.js`, `page-changelog.js`, `page-license.js`, `page-style-guide.js` | the matching page |

These are minified Webflow output. Edit the page markup and `assets/css/travify.css`
rather than these files.

### `assets/vendor/`

`jquery-3.5.1.min.js`, `gsap.min.js`, `gsap-scrolltrigger.min.js`,
`gsap-splittext.min.js`, `lenis.js` (smooth scrolling), `webfont.js` (Google Fonts
loader), and `webflow-review-snippet.js`.

`webflow-review-snippet.js` is a Webflow debugging snippet that exposes an
inspection API to browser extensions. It is not needed to run the site — you can
delete the file and its `<script>` tag from every page if you don't want it.

## Editing

- **Styles** — everything lives in `assets/css/travify.css`. Colours, spacing,
  typography and radii are CSS custom properties (`--_color---*`, `--_spacing---*`,
  `--_typography---*`, `--_border-radius---*`) declared in the `:root` block — search
  for `--_color---proclein` to jump to it. Restyling usually means changing those
  variables rather than hunting through rules.
- **Images** — filenames describe what they show (`destination-island-viewpoint.webp`,
  `package-casablanca-mosque.webp`). To swap one, drop a replacement in
  `assets/images/` under the same name and every page that uses it updates.
- **Fonts** — Instrument Sans and Inter Tight are pulled from Google Fonts by
  `webfont.js`. Search for `WebFont.load` in the page `<head>` to change them.
- **New destination or package page** — copy an existing file from `destinations/`
  or `packages/`, rename it, and edit the content. Remember to add a link to it from
  the navigation in each page.
- **Page links** are relative. Pages in `destinations/` and `packages/` reach the
  root with `../` (`../index.html`) and assets with `../assets/…`.

## Notes on this export

A few things are worth knowing if something looks different from the live Webflow site.

**Responsive image variants were dropped.** Webflow generates `-p-500`, `-p-800` and
`-p-1080` copies of each image and lists them in `srcset`. None of those copies were
included in the export, so every `srcset` entry would have 404'd. The `srcset` and
`sizes` attributes were removed and each `<img>` now loads its full-size `src`. If
you want responsive images back, generate the smaller copies yourself and re-add the
attributes.

**Some assets were never included in the export** and are still loaded from Webflow's
CDN. They will render while you have an internet connection, but the site is not
fully self-contained until you replace them with local files:

| Asset | Used by |
| --- | --- |
| `16428.json` | the Lottie animation on every page |
| `image 14 (2).webp` | `.home-hero-area` background fallback (behind the hero video) |
| `Frame 2085667684.webp`, `Frame 2085667684 (1).webp` | `.section-badge` background texture |
| `Slider 14 (6).webp` | `og:image` on the five root pages |
| `background-image.svg` | `.destination-hero-area` placeholder background |
| `…_poster.0000000.jpg` | poster frame for the hero video |
| `microsoft-sans-serif-cdnfonts.zip` | a broken `@font-face` that Webflow exported pointing at a `.zip`; it never worked and can be deleted from the stylesheet |

**Four CMS images were re-uploaded in Webflow under a second asset ID** and those
copies were not exported. They now point at the identically-named copy that was
included (`destination-longtail-boat-islands.webp`, `destination-island-viewpoint.webp`
and `destination-mountain-ridge-hiker.webp`). If a destination hero looks wrong,
that is the place to check.

**`og:image` and `twitter:image` still point at Webflow's CDN.** Social scrapers
require absolute URLs, so these were deliberately left alone. Update them to your own
domain when you deploy.
