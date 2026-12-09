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
