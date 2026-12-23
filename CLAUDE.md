# killflare.com — rules for Claude

Portfolio-wide rules and the registry of every site live in `davebussell/portfolio-hq` — read its CLAUDE.md too, then `README.md` here.

## Every chat
1. **First:** attach this repo (`list_repos`, then `add_repo` with push access) and clone it. Do not start from the laptop folder
   (`OneDrive\Desktop\killflare`) or the Desktop `.cmd` scripts; a chat with this repo attached can push directly.
2. **Last:** commit, push to `main`, wait for Netlify's build, then confirm the live URL. "Done" means pushed **and** live.
3. If the repo, the deploy path or the Netlify project changes, update the `portfolio-hq` registry row.

## Netlify
- Project `killflare` (`ec54aabb-78bb-4553-9150-139dc009ddd6`) at https://killflare.com. **Linked to this repo: every push to `main`
  builds and deploys** (`npm run build`, publish `dist`; `prebuild` fetches the live fire data). The `live-data` branch holds the map's
  data snapshots.
- So never push to `main` without Dave's OK for it to go live, and never deploy by upload: the next push would overwrite it.
- On 2026-10-22 `main` was brought level with the live site: the reposition (`22bd516`, which had only reached the laptop as a git
  bundle) plus the product-note edits that an upload deploy had put live at 02:09 UTC (`32717b2`, taken from that deploy's source zip).
- Netlify Forms: `contractor-listing` (on `/contractors/`), which ends on `/thanks/contractor-listing/` (noindex, out of the sitemap; 2026-12-23). Its promised emails are written by hand. `installer-listing` and `alert-details` belong to retired pages.
- Analytics: Netlify snippet injection adds GA4 and Clarity. Never put the tags in the source.
- 2026-12-15: added /llms.txt (deploy `6b21d9ebc501efb62a828ffb` from `ac04442`).

## Standards
- Check every change at 375px and at 1280px+ before saying done.
- Keep the SEO basics (title, description, canonical, Open Graph, sitemap, `robots.txt`) intact.

## State (2026-12-04)
- **Fonts and icons (merged to `main` on 2026-12-04 from branch `perf/fonts-and-favicon`, by pull request).** The Google Fonts
  stylesheet is gone from `Base.astro`. The same woff2 files Google served for Inter and IBM Plex Mono are in `src/assets/fonts/`,
  with their `@font-face` rules in `src/styles/fonts.css`; the build fingerprints them into `/_astro/` and the Inter latin file is
  preloaded. `public/favicon.ico` (16, 32 and 48 px) and `public/apple-touch-icon.png` are drawn from `favicon.svg`: requests for
  `/favicon.ico` failed 1,168 times in the seven days to December 3.
- **`public/_headers` has two rules:** the security headers from the December 3 audit (every page), and `/_astro/*` cached for a
  year (`immutable`; every file there has a content hash in its name). The site has no `netlify.toml`.
- **Checked:** `npm run build` clean (179 pages); full-page screenshots of the home page, contractors, products, regions, guides,
  start here and about at 375 and 1280 px are pixel-identical before and after; no page requests `fonts.googleapis.com` or
  `fonts.gstatic.com`.
- **`live-data` is not a work branch. Never delete it.** The live map and the product photos read it in the browser. It was deleted
  in the December 3 branch cleanup, so the map fell back to the copy baked into the last build until
  `.github/workflows/refresh-live-data.yml` ran again and re-created it (December 4, 3:52 AM Eastern). That workflow is scheduled
  every 30 minutes, but GitHub has been starting it about once a day. To bring the branch back by hand: Actions → Refresh live
  data → Run workflow.

## Form test and home call to action (2026-12-15)
- Board review: clicks tripled but no form entry since Nov 3. Of 3 entries ever, 1 was real (a contractor, Nov 3); 2 were tests.
- Test entry on `contractor-listing` (Dec 15, 03:52 UTC): POST answered 200 and `last_submission_at` moved, but the verified count stayed at 2 and
  no email came, so Netlify most likely filed it as spam. The Oct 22 test did reach Gmail. Netlify logs show no other real POSTs in the last 7 days.
- Home hero buttons changed to "Find a verified contractor" (primary) and "What to fix first"; the contractor band gained a "Get your company
  listed for free" link to `/contractors/#get-listed` (the listing block's new id). Copy only.
