# Juntos public website (`site/`)

Source for https://carecircle-apps.github.io: the pages the app and App Store listing link to.

| Path | URL | Used by |
|---|---|---|
| `legal/privacy/index.md` | `/legal/privacy` | App (consent screen, Security, AI options), App Store privacy policy URL |
| `legal/terms/index.md` | `/legal/terms` | App, subscription terms link |
| `support/index.md` | `/support/` | App Store support URL, auth pages |
| `auth-confirm/index.html` | `/auth-confirm/` | Supabase email-confirmation redirect (`EMAIL_CONFIRMATION_REDIRECT` in `src/services/emailVerificationContract.ts`) |
| `auth-return/index.html` | `/auth-return/` | Fallback page when a sign-in or reset link opens on another device |
| `index.md`, `_layouts/default.html`, `assets/` | `/` | Landing page and shared layout |

## Rules

- **This folder is the source of truth.** The public repository `carecircle-apps/carecircle-apps.github.io` is only the publish target. Don't edit it directly; changes made there are overwritten on the next publish.
- **Never edit `legal/*/index.md` by hand.** Edit `legal/privacy.md` or `legal/terms.md` at the repo root, then run `npm run sync:legal`. The app stores a SHA-256 of those root files in `src/services/legalConsent.ts`. Change the hashes and `CURRENT_CONSENT_VERSION` there too, and publish before distributing a build that carries them.
- **The auth pages are locked by their Content-Security-Policy.** Each inline `<script>` and `<style>` must match a `sha256-…` value in the page's CSP. If you edit one, recompute the hash; `tests/public-site.test.mjs` fails if they disagree.
- **Everything here is public.** No secrets, internal notes, test accounts or personal details. Jekyll excludes `README.md` and `Gemfile` from the built site (see `_config.yml`), but they are still visible in the public repository.

## Publish

Publishing changes a live, public website, so do it deliberately.

1. Run `npm run check:security` from the repo root and confirm it passes (it includes the site checks).
2. Clone or update the public repository next to this one:

   ```bash
   git clone https://github.com/carecircle-apps/carecircle-apps.github.io.git ../carecircle-apps.github.io
   ```

3. Mirror this folder into it, keeping its `.git`:

   ```bash
   rsync -a --delete --exclude .git site/ ../carecircle-apps.github.io/
   ```

4. Review the diff there (`git -C ../carecircle-apps.github.io diff --stat`), then commit and push to `main`. GitHub Pages rebuilds in about a minute.
5. Check the live URLs. For the legal pages, the live text must be what the app hashed; `tests/public-site.test.mjs` guarantees that for the files here.

## Local preview (optional)

```bash
cd site && bundle install && bundle exec jekyll serve
```

## Later: universal links

To make invite links open the app over `https://`, host `/.well-known/apple-app-site-association` here. Jekyll skips dot-folders unless `_config.yml` lists `include: [.well-known]`. The app also needs the `applinks:carecircle-apps.github.io` entitlement. See the release tracker, owner action 5.
