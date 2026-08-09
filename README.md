# Visit Valencia — Tourist Information Website

A single-page, static website presenting tourist information about **Valencia, Spain**:
its top attractions, the sea and nature nearby, and practical planning tips.

Built with plain HTML, CSS and JavaScript — **no build step and no dependencies**.

## Run it

Just open `index.html` in any web browser (double-click it, or drag it into a browser window).

If you prefer a local server (optional):

```bash
# Python 3
python -m http.server 8000
# then visit http://localhost:8000
```

## Files

| File | Purpose |
|------|---------|
| `index.html`  | The whole page: hero, attractions, sea & nature, plan-your-visit, footer |
| `styles.css`  | Mediterranean theme, responsive layout, light & dark mode |
| `script.js`   | Mobile menu, attraction filters, scroll-reveal, active-nav highlighting |
| `images/`     | Photographs used across the site |
| `images/CREDITS.txt` | Source, author and license for every photo |

## Photos & licensing

All photographs were sourced from **[Wikimedia Commons](https://commons.wikimedia.org)**
under free licenses (CC BY, CC BY-SA and CC0). See [`images/CREDITS.txt`](images/CREDITS.txt)
for the exact source URL, photographer and license of each image.

Under the CC BY-SA / CC BY licenses, attribution is required — the footer of the site and the
credits file provide it. If you publish this site, keep those credits intact.

### Swapping in your own photos

To replace any image, drop a new file into `images/` using the **same filename** (for example
`images/cathedral.jpg`) and it will appear automatically. The hero image is `images/hero.jpg`.
If you use your own photos, you can simplify the credits accordingly.

## Customizing

- **Colors**: edit the CSS custom properties in the `:root` block at the top of `styles.css`.
- **Content**: all text lives directly in `index.html`.
- **Add a section** (e.g. Food & Drink, or a bilingual toggle): copy an existing `<section>`
  block in `index.html` and add a matching nav link.
