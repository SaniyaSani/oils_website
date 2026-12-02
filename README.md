# OILS — Open Innovation in Life Sciences · homepage prototype

A static, single-page prototype. No build step, no dependencies — it runs as is on GitHub Pages.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `oils-website`).
2. Upload **the contents of this folder** (`index.html`, `assets/`, `img/`, `.nojekyll`, `README.md`) to the root of the repository.
   On github.com: *Add file → Upload files*, drag everything in, *Commit changes*.
   (`.nojekyll` is a hidden file — if your file browser hides it, it is optional; the site works without it.)
3. Go to *Settings → Pages*. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then *Save*.
4. After a minute the site is live at `https://<your-username>.github.io/oils-website/`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: markup, styles and scripts |
| `assets/oils-wordmark.svg` | The OILS wordmark in white, with the longer loupe handle (used in the header) |
| `assets/oils-wordmark-01…04.svg` | All four wordmark variants, white, as vectors |
| `assets/favicon.svg` | Browser tab icon |
| `img/ch1–ch4.jpg` | Story illustrations — **AI-generated placeholders**, replace with real OILS event photography |

## Swapping the wordmark variant

- Header: replace `assets/oils-wordmark.svg` with another variant file (keep the name).
- Big dotted wordmark in the hero: it is drawn from the vector outline stored in the `LOGO` constant at the top of the script in `index.html`. To use another variant, the path data and the `hole` position (centre and radius of the "o" counter) must be updated.

## Placeholders still to replace

Photos (`img/`), the sample data in the growth rings (2023–2025), the Open Project Record card, and the join form (it does not send anything yet — connect it to a form service such as Formspree or Tally).

Fonts load from Google Fonts (Inter Tight, Oswald).
