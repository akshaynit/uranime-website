# urAnime website refresh — screenshot patch

Repository: `akshaynit/uranime-website`
Target branch: `main`
Expected Pages source: repository root (`/`)
Custom domain: `uranime.com` — preserve the existing `CNAME` file.

## Included changes

- `index.html` — refreshed homepage copy, responsive real-screenshot presentation, feature sections, FAQs, Play Store CTAs, metadata and MobileApplication structured data.
- `assets/screenshots/` — eight supplied 1080 × 1920 WebP screenshots used directly by the homepage.
- `assets/og/uranime-social-preview.png` — 1200 × 630 social sharing image.
- `robots.txt` and `sitemap.xml` — crawler discovery files.
- `SCREENSHOTS.md` — image map and public-content review notes.

## Local apply workflow

The included `apply-website-patch.sh` applies the package to an existing clean checkout. It does **not** run `git fetch`, `git pull`, change remotes, authenticate, switch branches, commit, or push. It backs up files outside the repository, preserves `CNAME`, and copies the screenshot directory as well as the website files.

```bash
unzip -o ~/Downloads/uranime-website-deploy-kit-v2.zip -d ~/Downloads
bash ~/Downloads/uranime-website-deploy-kit-v2/apply-website-patch.sh \
  ~/Downloads/uranime-website-deploy-kit-v2/uranime-site-refresh \
  ~/uranime-website
```

Review before committing:

```bash
cd ~/uranime-website
git diff --check
git status --short
git diff --stat
git diff -- index.html
```

Then, when satisfied:

```bash
git add index.html robots.txt sitemap.xml SCREENSHOTS.md DEPLOYMENT.md \
  assets/og/uranime-social-preview.png assets/screenshots/
git diff --cached --check
git diff --cached --stat
git commit -m "Add urAnime website screenshots and refresh homepage"
git push origin main
```

Use the existing Git/SSH credentials configured on the machine. No GitHub token or `gh` CLI is required by this patch script. If `git push` is rejected, inspect branch protection or whether `origin/main` has advanced; do not force-push.

## Before publishing

1. Review the visible demo names, avatars, anime titles and episode details in `assets/screenshots/` for public-display approval.
2. Confirm Settings → Pages publishes `main` from `/` (or adapt the `--site-dir` argument in the script if your Pages source differs).
3. Verify the live Play Store URL: `https://play.google.com/store/apps/details?id=app.uranime.mobile`.
4. Test `/privacy-policy` and `/delete-account` on `https://uranime.com/`.
5. Preview at desktop and mobile sizes, then check image loading and keyboard focus.
6. After Pages publishes, verify `https://uranime.com/`, `https://uranime.com/robots.txt` and `https://uranime.com/sitemap.xml`.
7. In Google Search Console, inspect the homepage and submit `https://uranime.com/sitemap.xml` if it is not already submitted.

## SEO notes

The homepage contains a descriptive title and meta description, canonical URL, Open Graph and X/Twitter metadata, a 1200 × 630 social image, MobileApplication JSON-LD, meaningful screenshot alt text, `robots.txt` and `sitemap.xml`. These make the site easier for crawlers and social previews to understand, but do not guarantee indexing, rich results or ranking changes. Search Console ownership/verification and indexing must be confirmed by the site owner.
