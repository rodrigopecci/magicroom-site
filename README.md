# magicroomgames.com

Static website for Magic Room, hosted on GitHub Pages.

- `/` home
- `/support/`, `/pt/suporte/` choose a game: its support, privacy policy and terms
- `/tile-match/` Tile Match support and FAQ (App Store "Support URL")
- `/privacy/` Privacy Policy of Tile Match (App Store "Privacy Policy URL", in-game Privacy button)
- `/terms/` Terms of Use of Tile Match (in-game Terms button)
- `/in-its-place/` In Its Place: support and FAQ; `/in-its-place/privacy/`, `/in-its-place/terms/` (in-game links). The same in `/pt/in-its-place/` and `/es/in-its-place/`
- `/app-ads.txt` AdMob authorized sellers file

## Adding a game

Every game has its own pages, because privacy and support differ (ads, accounts, iCloud).

1. Copy the folder `in-its-place/` to `<new-game>/` (support, `privacy/`, `terms/`), the same in `pt/` and `es/`, and change the texts and links.
2. Add its card to `index.html`, `pt/index.html`, `support/index.html` and `pt/suporte/index.html`, and its picture to `images/`.

**Never move or rename a page that exists.** The games in the App Store open these addresses: `/privacy/`, `/terms/`, `/tile-match/`, `/in-its-place/…` and the same in `/pt/` and `/es/`.

No build step. Edit the HTML and push to `main`.

## DNS (Hostinger → GitHub Pages)

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | rodrigopecci.github.io |

Remove Hostinger's default parking `A` record (`2.57.91.91`) and any existing `www` record. Keep the `MX` records (Hostinger Email).
