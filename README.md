# Kyle A. Lima – personal site (Quarto + GitHub Pages)

## One-time setup
1. Install Quarto: https://quarto.org/docs/get-started/
2. Create a public GitHub repo named `<your-username>.github.io` and push this folder to its `main` branch.
3. Preview locally: `quarto preview`
4. Publish: `quarto publish gh-pages`
   Then in the repo: Settings → Pages → Source: "Deploy from a branch" → `gh-pages` / root.

## Updating
- CV: replace `files/Lima_CV.pdf` and `files/Lima_CV.docx`, then edit `cv.qmd` to match.
- Publications: edit `publications.qmd` (and the related-publications lists in `research/`).
- Themes: each research theme is one file in `research/`; rename or add files and update the navbar in `_quarto.yml`.

## Changing the look: theme.css
Open `theme.css`. Every color, font, and spacing value on the site (navbar, links, headings, cards, buttons, footer, text size, card spacing, photo crop heights) is a labeled value at the top. Change a value, save, and run `quarto preview` to see it. It also explains how to use a Google Font. Layout rules live in `styles.css`; you shouldn't need to touch that file. The width of the main text column is the `body-width` line in `_quarto.yml`.

## Adding photos: photos.yml
1. Upload a photo to the `images/` folder.
2. Open `photos.yml` and change that slot's `file:` line to the new path (for example `file: images/kyle-field.jpg`), and update its `alt:` or `caption:` text.
3. Preview and publish.

`images/README.md` lists every photo slot, where it appears, and the recommended size.
