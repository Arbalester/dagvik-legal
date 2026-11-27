# Dagvik legal and product site

Static GitHub Pages site for the Dagvik landing page, Terms of Service and Privacy Policy.

- Landing page: `https://dagvik.com/`
- Product preview: `https://dagvik.com/preview.html`
- Privacy Policy: `https://dagvik.com/privacy.html`
- Terms of Service: `https://dagvik.com/terms.html`

The site is served from the custom domain `dagvik.com` (see `CNAME`). GitHub Pages redirects the old `arbalester.github.io/dagvik-legal/` URLs to it, and the extension's `VITE_TERMS_URL` and `VITE_PRIVACY_URL` defaults point to `https://dagvik.com/`.

## Publish with GitHub Pages

1. Push this directory to the repository's `main` branch.
2. In the repository settings, open **Pages** and publish from the root of `main`.
3. Use the resulting HTTPS URLs in `VITE_TERMS_URL` and `VITE_PRIVACY_URL` before building the extension.

`privacy.html` mirrors `docs/PRIVACY.md` of the extension repository; update both together. The temporary details supplied on 2026-10-08 are Dagvik App; support@dagvik.com. Verify them against the actual operator and confirm the mailbox is monitored before publishing, including the free release.

The site has no JavaScript, analytics, forms or external runtime dependencies. It is fully self-contained static HTML and CSS.
