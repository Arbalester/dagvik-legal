# Dagvik legal and product site

Static GitHub Pages site for the Dagvik landing page, Terms of Service and Privacy Policy.

- Landing page: `https://dagvik.com/`
- Product preview: `https://dagvik.com/preview.html`
- Privacy Policy: `https://dagvik.com/privacy.html`
- Terms of Service: `https://dagvik.com/terms.html`
- Goodbye page after uninstall: `https://dagvik.com/goodbye/<locale>.html` (20 languages)

The site is served from the custom domain `dagvik.com` (see `CNAME`). GitHub Pages redirects the old `arbalester.github.io/dagvik-legal/` URLs to it, and the extension's `VITE_TERMS_URL` and `VITE_PRIVACY_URL` defaults point to `https://dagvik.com/`.

## Publish with GitHub Pages

1. Push this directory to the repository's `main` branch.
2. In the repository settings, open **Pages** and publish from the root of `main`.
3. Use the resulting HTTPS URLs in `VITE_TERMS_URL` and `VITE_PRIVACY_URL` before building the extension.

`privacy.html` mirrors `docs/PRIVACY.md` of the extension repository; update both together. Both pages name the operator as Dagvik App with support@dagvik.com as the contact. The Chrome Web Store account is non-trader (2026-12-03), so the pages carry no personal name or postal address; do not add them back.

The site has no JavaScript, analytics or external runtime dependencies. It is fully self-contained static HTML and CSS. The only `<script>` on the site is the JSON-LD block in `index.html`: structured data, not executable code.

## Search engines and LLMs

- `robots.txt` allows every crawler and points to `sitemap.xml`. `sitemap.xml` lists only the indexable pages: `/`, `privacy.html` and `terms.html`. Update their `<lastmod>` when the text changes.
- `preview.html` (`noindex, follow`), `404.html` and `goodbye/` (`noindex`) are kept out of search results by meta tags. Do not block them in `robots.txt`, or crawlers cannot see the `noindex`.
- Indexable pages have a `canonical` URL, Open Graph and Twitter tags, and the favicon (`favicon.ico`, `assets/icons/` — copies of `extension-static/images` from the extension repository). Internal links point to `./`, not `index.html`, so `https://dagvik.com/` stays the only home URL.
- `index.html` carries JSON-LD for `Organization`, `WebSite`, `WebPage`, `SoftwareApplication` and `FAQPage`. The FAQ in the JSON-LD must match the visible FAQ word for word. Bump `softwareVersion` with each release. Never add ratings, reviews or user counts that are not published in the Chrome Web Store.
- `llms.txt` and `llms-full.txt` describe the product for language models. Take facts only from `README.md`, `docs/WEB-STORE-LISTING.md` and `docs/CHANGELOG.md` of the extension repository, and keep them in step with the landing page.
- `assets/dagvik-trailer.mp4` (H.264 + AAC, about 9 MB, 43 s) and `assets/dagvik-trailer-poster.jpg` are the tour video on the landing and preview pages, with `preload="none"` so nothing downloads until play. They are `release/dagvik-trailer-web.mp4` and `-poster.jpg` from the extension's `store-assets/source/trailer.mjs`; the MP4 keeps its index at the start, so it starts playing while it downloads. The `VideoObject` JSON-LD in `index.html` describes it; update its `uploadDate` (a full ISO 8601 date-time with a timezone, such as `2026-12-01T18:10:46+01:00`; Google rejects a bare date) and `duration` when the video is re-recorded.
- `assets/og-image.jpg` (1200×630) is the social preview. `assets/dagvik-workspace.webp` and `-960.webp` are WebP copies of `dagvik-workspace.png`, which stays as the fallback; regenerate all three when the screenshot changes.
- The Chrome Web Store item page (https://chromewebstore.google.com/detail/dagvik-%E2%80%94-your-day-in-one/jbglgdjpejigehjlgiplhcgndjdncinb, published 2026-12-03) is linked from the Add to Chrome buttons on the landing and preview pages, the install FAQ, the `SoftwareApplication` JSON-LD (`installUrl`, `downloadUrl`, `sameAs`, `offers.url`), both `llms` files and the goodbye pages. Use this URL without `authuser` or `hl` parameters.

## Goodbye page

Chrome opens `goodbye/<locale>.html` after Dagvik is removed (`chrome.runtime.setUninstallURL` in the extension). The pages are generated: edit the texts in `tools/goodbye-strings.mjs`, run `node tools/build-goodbye.mjs` and commit the files in `goodbye/`. The optional survey is the site's only form. It posts to the `uninstall-feedback` Supabase Edge Function (migration `0036_uninstall_feedback.sql` of the extension repository), which redirects back with `#sent` or `#error`; CSS `:target` shows the result. Set `DAGVIK_UNINSTALL_FEEDBACK_URL` for another Supabase project. The reinstall button links to the Dagvik item page in the Chrome Web Store; `DAGVIK_STORE_URL` overrides it.
