# CueBoard marketing site

Static HTML, single-file CSS, no build step. Deploy this directory anywhere
that serves static files.

## Files

- `index.html` — landing + features + pricing + comparison + user guide + FAQ
- `privacy.html` — privacy policy (mirror of `static-editor/privacy.html`)
- `eula.html` — end-user license agreement (mirror of `static-editor/eula.html`)
- `screenshots/` — curated app screenshots, sized for web (max 900px on long edge)

## Deploy options (free tier)

### Option A — GitHub Pages (5 minutes, recommended for first launch)

```bash
cd website
git init
git add .
git commit -m "CueBoard marketing site"
# Create a public repo on GitHub (e.g. cueboard-app/cueboard-app.github.io)
git remote add origin git@github.com:cueboard-app/cueboard-app.github.io.git
git branch -M main
git push -u origin main
```

GitHub Pages auto-serves the repo. Site goes live at
`https://cueboard-app.github.io` within ~60 seconds.

For a custom domain, drop a `CNAME` file containing `cueboard.app` (or
whatever you bought) and configure DNS per GitHub's docs.

### Option B — Cloudflare Pages

1. Push the directory to a public or private GitHub repo
2. Cloudflare → Pages → Connect to GitHub → pick the repo
3. Build settings: leave blank (no framework), output dir = `/`
4. Deploy

Cloudflare gives you a free `*.pages.dev` subdomain immediately and free
custom-domain hosting once you point DNS at them.

### Option C — Vercel

```bash
npm i -g vercel
cd website
vercel deploy --prod
```

### Option D — Azure Static Web Apps (matches the existing scaffolding)

There's already a `static-editor/staticwebapp.config.json` for the in-app
editor. You can deploy this site separately or merge them at the same
domain — but they serve different audiences (this is marketing, that is
the in-app web editor).

## Updating screenshots

The `screenshots/` directory holds curated PNGs around 300-900px on the
long edge. To refresh:

1. Take new sim screenshots into `/tmp/dogfood/` via `testing/dogfood/shoot.sh`
2. Curate the best ones (typically: home, lookahead, preflight, qlab,
   diagnostics, share sheet, silent mode, midi)
3. Downsample with `sips -Z 900 input.png --out website/screenshots/name.png`
4. Reference them by filename in `index.html`

## Updating App Store URLs after launch

Once the App Store record is live, search-and-replace the `mailto:` TestFlight
CTAs at the top of `index.html` (`#join-beta` and the hero buttons) with
the actual App Store link, e.g.:

```html
<a class="btn primary" href="https://apps.apple.com/us/app/cueboard/id[YOUR_ID]">
  Get on the App Store
</a>
```

Two locations in the file. Both have the comment `<!-- ==== HERO ====` and
`<!-- ==== JOIN BETA ====` for findability.

## App Store Connect URLs

When filling in App Store Connect, point all three at this site once it's
live at your custom domain:

- **Privacy Policy URL:** `https://your-domain/privacy.html`
- **Support URL:** `https://your-domain/#guide-troubleshoot` (deep-link to the troubleshooting section)
- **Marketing URL:** `https://your-domain/`

Update `launch/AppStoreMetadata.md` with the final URLs once you pick a host.

## What's deliberately NOT here

- **No tracking, no analytics, no cookies, no JS frameworks.** Matches the
  app's privacy promise.
- **No newsletter signup form.** Operators don't want one.
- **No build pipeline.** It's three HTML files. Edit, push, done.
- **No CMS.** Update by editing the HTML directly.

## Future additions (when needed)

- A `changelog.html` once there are releases
- A demo video embed (YouTube unlisted) once the F4 demo video script is recorded
- An interactive in-browser cue runner ("try a virtual show without installing")
- Customer testimonials section once you have them
