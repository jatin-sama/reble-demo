# REBLE — Official Home (concept)

A static, single-page website (plain HTML, CSS and JavaScript). No build step and no dependencies.

```
index.html      the whole site (home, store and product pages)
assets/         photos, cover art, merch mockups and videos
vercel.json     hosting config (caching and security headers)
```

## Deploy: GitHub, then Vercel

1. **Create the repo.** On github.com choose New repository (private is fine). Name it e.g. `reble-site`.
2. **Upload the files.** Either drag the *contents* of this folder (`index.html`, `assets`, `vercel.json`, `.gitignore`, `README.md`) into the repo with Add file, Upload files, then Commit. Or with git:
   ```
   git init
   git add .
   git commit -m "Reble site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USER/reble-site.git
   git push -u origin main
   ```
3. **Import into Vercel.** On vercel.com choose Add New, Project, then import the repo.
   - Framework Preset: **Other**
   - Build Command: leave empty
   - Output Directory: leave empty
   - Click **Deploy**.
4. **Custom domain (optional).** Project Settings, Domains, add the artist's domain and follow the DNS steps.

Every later `git push` to `main` redeploys the site automatically.

## Replace before launch

Search `index.html` for these:

| What | Placeholder |
|---|---|
| Booking email | `bookings@reble.example` |
| Merch order email | `store@reble.example` |
| Social image URL | `YOUR-DOMAIN.vercel.app` (in the `og:image` tag) |
| Spotify link | currently a search link |
| Shop prices, sizes, size guide, shipping text | demo values |
| Footer "Concept website" note | remove once approved |

The page has `<meta name="robots" content="noindex">` so search engines skip it while it is a concept. Delete that line at launch.

## Spotify links

Every release and soundtrack card opens its Spotify page in a new tab. To change a link, search `index.html` for `open.spotify.com`.

| Item | Spotify page |
|---|---|
| Artist | artist/3MsxNLVtDVGxjEaxgKAoi0 |
| 25 IN 26 (EP) | album/45rfAOsDZfWkxprOQ5j7kc |
| Praying Mantis (single) | album/0FZoOvzYo8La6K82yKnjIn |
| New Riot | track/4WKhNnb89EsGAFkeV1GRrX (on the 25 IN 26 EP) |
| Kill Switch (single) | album/3F8OrOkV7hYTj95UkCGurw |
| Entropy (EP) | album/3ceS9V7c9Anlb4CrnsSlsi |
| Lokah: Thani Lokah Murakkaari | album/3MqNFtmEnrwzmen3K91TsI |
| Dhurandhar soundtrack | album/0PAYCDhgdfFOQDZpPWSucv (6-song edition) |
| Dhurandhar: The Revenge | album/4jlyYLklV3kTBA6trX3bpj |

Prefix each with `https://open.spotify.com/`.

## Before you sell or publish

- Confirm who owns the photos, videos, cover art and film posters, and add credits.
- Check all facts (bio, dates, releases) with the artist's team.
- Merch is a demo: orders only open an email and take no payment. Connect Shopify or a merch partner to sell for real.

## Editing tips

- Release list: the `M` array in the script. Cover images: the `C` array.
- Merch products: the `PR` array.
- Timeline: the `T` array.
- Colours: the CSS variables at the top (`--blood`, `--ember`, `--wine`, `--bone`).
