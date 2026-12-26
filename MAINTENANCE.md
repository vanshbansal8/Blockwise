# Maintenance mode (the "We're upgrading" page)

Files: `maintenance.html` (preview at `/maintenance`), `api/maintenance.js` (what visitors get, with a proper 503 status),
`vercel.json` (normal, site live) and `vercel.maintenance.json` (same file with the maintenance switch added).

## Turn it ON
1. (Optional) In Vercel: Project > Settings > Environment Variables > add `MAINTENANCE_NOTE` = `Back around 6 PM IST` (max 120 characters). It appears on the page.
2. On GitHub open `vercel.json` > pencil icon > select all > paste the full contents of `vercel.maintenance.json` > Commit.
3. Wait for Vercel > Deployments to say Ready (about a minute), then open the site. You should see the upgrade page.
4. Check `https://blockwise.cc.cd/api/health` still answers, and `/privacy`, `/terms`, `/cookies` still open.

## Turn it OFF
1. On GitHub open `vercel.json` > pencil icon > select all > paste the normal config below > Commit.
2. Wait for Ready and open the site to confirm it is back.
3. (Optional) delete the `MAINTENANCE_NOTE` variable.

Normal `vercel.json` rewrites section (this is what the live file has):
`"rewrites": [ { "source": "/p/:slug", "destination": "/api/page?slug=:slug" } ]`

## Emergency exit
Vercel > Deployments > open the last deployment from before maintenance > the three dots > Promote to Production.

## Good to know
- Each switch takes about a minute. Browsers and Instagram previews may show the old state briefly.
- The API, legal pages, icons and the preview image stay reachable during maintenance. Visitors see a 503 "temporarily unavailable" status, so search engines do not treat it as your real site.
- Visitors' progress, watchlist and simulator data live in their own browsers and are not touched.
- For big changes, test on a Vercel preview deployment first (push to another branch) so the live site does not need maintenance mode.
