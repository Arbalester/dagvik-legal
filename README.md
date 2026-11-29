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

`privacy.html` mirrors `docs/PRIVACY.md` of the extension repository; update both together. The temporary details supplied on 2026-10-08 are Dagvik App; support@dagvik.com. Verify them against the actual operator and confirm the mailbox is monitored before publishing, including the free release.

The site has no JavaScript, analytics or external runtime dependencies. It is fully self-contained static HTML and CSS.

## Goodbye page

Chrome opens `goodbye/<locale>.html` after Dagvik is removed (`chrome.runtime.setUninstallURL` in the extension). The pages are generated: edit the texts in `tools/goodbye-strings.mjs`, run `node tools/build-goodbye.mjs` and commit the files in `goodbye/`. The optional survey is the site's only form. It posts to the `uninstall-feedback` Supabase Edge Function (migration `0036_uninstall_feedback.sql` of the extension repository), which redirects back with `#sent` or `#error`; CSS `:target` shows the result. Set `DAGVIK_UNINSTALL_FEEDBACK_URL` for another Supabase project and `DAGVIK_STORE_URL` to the Chrome Web Store item page once it is published (the default is a store search for Dagvik).
