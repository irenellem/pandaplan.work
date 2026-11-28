# pandaplan.work — static mirror

Snapshot of the public static tree served at https://pandaplan.work (Cloudflare-fronted origin 108.174.61.206), taken 2026-11-29.

- 260 pages pulled from the live sitemap (`/sitemap.xml`), all HTTP 200 at capture.
- 11 referenced assets (favicons, block CSS, block JS) captured beside them.
- `www.pandaplan.work` now 301s to the apex; the WordPress vhost behind it is no longer reachable publicly.
- Pages are the rendered HTML as served. Theme CSS is inlined in each page, so the tree is readable without a build step.

Provenance: `MANIFEST.csv` lists every URL with its capture status. This is a mirror for version control, not the build source — the origin still owns rendering.
