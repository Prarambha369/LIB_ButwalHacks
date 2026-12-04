# Butwal Hacks – Links

Official link hub for [Butwal Hacks](https://butwalhacks.com), Nepal's developer & hackathon community.

Live at **https://link.butwalhacks.com/**

## Stack

A single static `index.html` (inline CSS, no build step) deployed to GitHub Pages via
`.github/workflows/static.yml` on every push to `main`.

After each successful deploy, `.github/workflows/indexnow.yml` waits for the new files to be live and
submits pages changed since the previous deploy to [IndexNow](https://www.indexnow.org/) (Bing, Yandex and others).
To resubmit the whole sitemap: `gh workflow run indexnow.yml --repo Prarambha369/LIB_ButwalHacks`.

## Structure

```
index.html          # the page (styles inline)
favicon.ico         # 16/32/48 px icon
public/             # images
  logo-192.webp       # header avatar
  apple-touch-icon.png
  daydream-thumb.webp # event tiles
  hackday-thumb.webp
  og-image.jpg        # 1200×630 social share image
robots.txt, sitemap.xml
llms.txt            # summary for AI answer engines (keep in sync with index.html)
3b324d61…txt        # IndexNow key file, do not remove or rename
```

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000.

## Updating

- **Links / text:** edit `index.html` directly, and set `<lastmod>` in `sitemap.xml` to the date of the change.
- **Images:** export small derived versions from a full-size source and strip metadata, for example:
  `magick logo-source.png -resize 192x192 -strip -quality 85 public/logo-192.webp`
- **Structured data:** the JSON-LD organization logo is https://www.butwalhacks.com/icon-512.png (hosted on the main site), not a file in this repo.
- If the domain changes, update the canonical URL, Open Graph/Twitter tags, JSON-LD, `robots.txt` and `sitemap.xml` together.
