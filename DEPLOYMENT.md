# urAnime website refresh — deployment notes

This is a static GitHub Pages site update for `akshaynit/uranime-website`.

## Files in this update

- `index.html` — refreshed homepage, private-social positioning, feature order, FAQ, Play Store CTAs, metadata and MobileApplication schema.
- `robots.txt` — crawler rules and sitemap location.
- `sitemap.xml` — homepage, privacy policy and delete-account URLs.
- `assets/og/uranime-social-preview.png` — Open Graph / X share image.
- `assets/screenshots/` — add the six real app screenshots listed in `SCREENSHOTS.md`.

## Before publishing

1. Add and review the six real screenshots listed in `SCREENSHOTS.md`.
2. Verify that `https://play.google.com/store/apps/details?id=app.uranime.mobile` opens the current live listing on Android and desktop.
3. Check `/privacy-policy` and `/delete-account` on the deployed domain to confirm the existing Jekyll permalink configuration still resolves both pages.
4. Preview the page at mobile and desktop widths; check image loading, focus states, contrast and heading order.
5. Validate the title, description, canonical URL, Open Graph / X tags, JSON-LD, `robots.txt` and `sitemap.xml`.
6. Deploy through the repository's existing GitHub Pages publishing source. Do not change the existing `CNAME` (`uranime.com`).
7. After deployment, confirm HTTPS, then submit `https://uranime.com/sitemap.xml` in Google Search Console.

The Google Play URL is retained from the supplied implementation brief; it could not be independently resolved during this review. The live listing therefore still needs a final human/browser check before release.
