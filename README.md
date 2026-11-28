# underchime-site

Landing, support and privacy pages for **Underchime**, a music-box runner for iPhone (coming soon to the App Store).
Static HTML served by GitHub Pages from `main` (no build, no workflow).

- `index.html` — landing page
- `support.html` — App Store Support URL
- `privacy.html` — App Store Privacy Policy URL
- `404.html` — not-found page (absolute `/underchime-site/` links, `noindex`)
- `assets/` — the game's own icon and screenshots, plus `share-card.jpg` (1200×630 Open Graph image)
  and `icon-80.png` (header icon)
- `assets/fonts/` — self-hosted Latin subsets of Archivo, Instrument Sans and Martian Mono
  (SIL OFL 1.1, licence texts alongside); the page makes no third-party requests
- `robots.txt`, `sitemap.xml` — crawl intent and the page list (the host-root
  `nguyenvanlamm.github.io/robots.txt` is the copy crawlers read; it lists this sitemap)
- `llms.txt`, `llms-full.txt` — summary and full text of the site for AI assistants; update
  `llms-full.txt` whenever page copy changes

Game repo: <https://github.com/nguyenvanlamm/underchime>
