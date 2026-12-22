# Hariom Singh Rathore — Portfolio

A responsive personal portfolio for Hariom Singh Rathore, built with plain HTML,
CSS, and JavaScript. It has no install or build step and can be hosted on any
static web host.

## Run locally

From the repository root, start a local static server:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser. You can also
open `index.html` directly, though a local server more closely matches a
deployed site.

## Deploy

### GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the branch and `/ (root)` folder, then save.
4. GitHub Pages will publish `index.html` and the adjacent CSS and JavaScript
   files. No build command or output directory is required.

### Vercel

1. Import the repository into Vercel.
2. Choose **Other** as the framework preset.
3. Leave the build command and output directory empty; the repository root is
   the static site.
4. Deploy.

## Personalize before publishing

- Add verified GitHub, LinkedIn, LeetCode, GeeksforGeeks, and project URLs where
  the page currently says the URL was not provided. No personal links have been
  guessed.
- Add a verified email address and connect the contact form to a form provider
  or backend. It currently checks the required fields in the browser and
  displays a local confirmation; it does not send or store messages.
- A resume file was not present in the repository, so the page does not show a
  download button. Add a resume and a link only when one is ready.
- The page uses Google Fonts when a network connection is available and falls
  back to system fonts otherwise.

## Project files

- `index.html` — page content, SEO metadata, and accessible landmarks.
- `styles.css` — theme, responsive layouts, and reduced-motion support.
- `script.js` — mobile navigation, role text, and contact-form feedback.
