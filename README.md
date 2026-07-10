# pierredesaintphalle.com

Personal academic website of Pierre de Saint-Phalle — lecturer and researcher in
economic philosophy and the history of political thought.

Hand-built static site (plain HTML + one CSS file, no build step, no external
requests — fonts are self-hosted). Hosted on GitHub Pages with a custom domain.
English by default, French mirror under `/fr/`, flag toggle in the header.

## Structure

- `index.html` — Home
- `research.html` — Research
- `book.html` — the book (summaries with page references)
- `publications.html` — Publications
- `teaching.html` — Teaching
- `cv.html` — CV
- `fr/` — French versions (index, recherche, livre, publications, enseignement, cv)
- `style.css` — shared styles ("Archive" direction: EB Garamond + IBM Plex Mono,
  light + dark, responsive, justified text)
- `assets/` — portrait, CV PDF, self-hosted fonts (`assets/fonts/*.woff2`)
- `CNAME` — custom domain for GitHub Pages

## Local preview

Any static file server works, e.g.:

```
npx http-server . -p 8082
```

Then open http://localhost:8082/
