# Furniq website redesign (concept)

Plain HTML, no build step. Open `index.html` through a web server or GitHub Pages.

- `catalog.json`: products, categories, prices and homepage text
- `img/`: photos

To change products: open the site, click **Manage website** in the footer, make the edits, click **Download catalog.json**, then replace the file here.

Going live: remove the `noindex` line in `index.html` and update the `og:` addresses.
