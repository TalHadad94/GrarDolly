# GrarDolly (גרר דולי)

Website for **GrarDolly**, a dolly towing service in central Israel for electric vehicles, AWD/4x4 cars, low cars and vehicles stuck in tight or underground parking garages. Available 24/7.

**Live site:** https://www.grardolly.co.il/
**Phone:** [052-483-9975](tel:0524839975)

## About the site

A static website in Hebrew (right-to-left), written in plain HTML, CSS and JavaScript with no build step. It is served by GitHub Pages from the `master` branch, on the custom domain in `CNAME`.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Home page |
| `areas/` | Service areas page, with one page per city in `areas/<city>/` |
| `blog/` | Articles index (מאמרים), with one article per folder in `blog/<slug>/` |
| `FAQ/` | Frequently asked questions |
| `contact/` | Contact page |
| `legal/` | Terms of use and privacy policy |
| `assets/` | Shared styles (`ui.css`, `home.css`, `footer.css`), site script (`site.js`) and images (`img/`) |
| `sitemap.xml`, `robots.txt` | Search engine files |
| `CNAME` | Custom domain for GitHub Pages |

Folder names for city pages and articles are in Hebrew, so their URLs are Hebrew too (for example `/areas/נס-ציונה/`).

## Service areas

City pages currently cover Ness Ziona, Rishon LeZion, Rehovot, Yavne, Ashdod, Gedera, Holon, Bat Yam, Be'er Ya'akov, Lod and Ramla. See the live [service areas page](https://www.grardolly.co.il/areas/) for the full list.

## Working on the site

1. Open any `index.html` in a browser, or run a local server from the repo root so links resolve:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit http://localhost:8000/.
2. Every page loads `assets/ui.css` (dark theme) and `assets/site.js`. Keep both on new pages.
3. Pages carry structured data (JSON-LD) in the `<head>`, such as `LocalBusiness`, `BlogPosting` and `FAQPage`. Update it along with the visible content.

### Adding a city page

1. Copy an existing folder under `areas/` and rename it to the city's Hebrew name with hyphens.
2. Update the text, title, meta description, canonical URL and JSON-LD.
3. Link it from `areas/index.html` and add it to `sitemap.xml`.

### Adding an article

1. Copy an existing folder under `blog/` and rename it to the article's Hebrew slug.
2. Update the content, title, meta description, canonical URL and `BlogPosting` JSON-LD.
3. Add a card for it to `blog/index.html` and to the "more articles" section of the other articles.
4. Add it to `sitemap.xml`.

## Branches

- `master` is the live site. Anything merged there is published.
- `claude/updates` is the single work branch. Changes go there and reach `master` through a pull request.

## License

All rights reserved. The content, text and images belong to GrarDolly.
