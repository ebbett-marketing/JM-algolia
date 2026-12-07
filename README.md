# Johnston Motors — site scripts and Algolia search

Scripts for the Johnston Motors Webflow site (served via jsDelivr) and the Algolia setup behind its
stock search, stock comparison, EV range page and navigation search. Adapted from the Ebbett 3.0 site's
scripts.

- **Live:** https://www.johnstonmotors.co.nz (since 26 Nov 2026; the bare domain redirects to www)
- **Staging:** https://johnston-motors.webflow.io (blocked from search engines)
- **Algolia app:** `EMQLKN9FHC`
- **Related repo:** [ebbett-marketing/jm-webflow](https://github.com/ebbett-marketing/jm-webflow), the small
  Webflow Cloud app that updates search within seconds of a car being published or removed

The second half of this file is a runbook for the common jobs.

## What's here

| Path | What it is |
|---|---|
| `client/` | The site's scripts and styles, one folder per module, served via jsDelivr |
| `client/config.js` | JM's settings for those scripts: Algolia app, search key, indices, domains |
| `client/UPSTREAM.md` | Where each module came from, which pages load it, and which modules can go if pages are dropped |
| `crawler/stock.config.js` | Algolia Crawler config: builds the `stock`, `models` and `pages` indices (dashboard-editor format) |
| `algolia/*.settings.json` | Settings for each index (ranking, facets, synonyms) |
| `algolia/*.replicas.json` | Sort order for each sort replica (`stock` has 10, `models` has 3) |
| `tools/test-extractor.mjs` | Runs the crawler's record extractors against the live site, no Algolia needed |
| `tools/crawler.mjs` | Pushes the crawler config, starts a crawl, shows status |
| `tools/algolia-settings.mjs` | Applies (or `--check`s) the index settings |
| `tools/purge-jsdelivr.mjs` | Clears jsDelivr's cache after a new release tag |

## How it fits together

```
Ebbett's AutoPlay pipeline ──writes cars──▶ Webflow CMS ──publish──▶ www.johnstonmotors.co.nz
                                                │                         │
                                        webhooks (seconds)        daily crawl (6am NZDT)
                                                ▼                         ▼
                                     jm-webflow app (/app) ──re-crawl one car──▶ Algolia Crawler
                                                                          │
                                         GA4 page views (popularity) ─────┤
                                                                          ▼
                                                  Algolia indices: stock, models, pages
                                                                          ▲
                                     scripts in this repo, via jsDelivr ──┘ (search, compare, nav search)
```

### The three indices

| Index | What's in it | Built from | Used by |
|---|---|---|---|
| `stock` (+10 sort replicas) | One record per car | The hidden JSON block (`<script id="wd-algolia-record">`) in the Stock \| Vehicles template's head code, bound to the CMS fields | /stock pages, comparison, nav search |
| `models` (+3 sort replicas) | One record per new-vehicle model | The `wd-algolia-model` block in the Vehicle \| Models template's head | EV range page, nav search |
| `pages` | Site pages, news posts and offers, tagged `category: pages / news / offers` | The text inside `<main>` on every other sitemap page (car, model, dealership, utility and noindex pages are skipped) | Nav search, /site-search |

All three come from **one crawler** ("Johnston Motors Page and Stock Crawler", ID `5d4d72cf-781f-4517-92b2-879c52b25e3d`)
with three actions. It reads the live sitemap once a day at 17:00 UTC (6am NZDT, 5am NZST) and replaces each
index. A car that's unpublished drops out on the next crawl, or within seconds through the jm-webflow app.

The same Crawler account also holds Ebbett's "Ebbett Website" crawler. Never touch that one.

### Car popularity (GA4)

The crawler pulls each page's GA4 views for the last 30 days from an external data source called `ga4`
(Crawler → External Data). It uses the Google Cloud service account
`algolia-crawler@johnston-motors-search.iam.gserviceaccount.com`, which has Viewer access to JM's GA4 property
`564792415`. The extractors store the views as `pageViews`, which drives the "Most popular" sorts and the
Popular tag.

- Algolia only counts days **before yesterday** (in NZ time), so new views show up about two days late.
- A refresh uses about 27K GA4 tokens and takes an hour or more. GA4 allows 14K per hour, so a second
  refresh within the hour fails with `RESOURCE_EXHAUSTED`. The daily crawl refreshes it by itself; don't
  press "Refresh data" by hand unless you have to.

### How the site loads the scripts

Webflow's custom code and embeds load the scripts from jsDelivr, which serves files straight from this
repo's release tags:

```
https://cdn.jsdelivr.net/gh/ebbett-marketing/JM-algolia@0.1/client/cap_search/embed.js
```

`@0.1` resolves to the newest `v0.1.x` tag. **Live and staging both load `@0.1`, so tagging a new `v0.1.x`
releases it to the live site.** A tag's files never change, so a slow jsDelivr server serves the previous
release, never a mix of the two or a 404. Never point Webflow at `@main`: jsDelivr caches a branch for up to 12
hours on some servers, and a purge doesn't always clear it.

## Limits to keep an eye on

| What | Limit | Today (Dec 2026) |
|---|---|---|
| Crawled URLs a month (Algolia plan) | 10,000 | ~287 a day ≈ 8.6K a month, plus one per car publish (instant sync). A manual full reindex costs ~290 |
| URLs per crawl (`maxUrls` in the crawler config) | 500 | 287. URLs past the cap are silently left out of search, so keep it well above the sitemap's size. The monthly quota is the real cap |
| Scheduled crawls | One every 23 h at most (plan rule) | Daily |
| Crawler API URL re-crawls | 500 a day | jm-webflow stops itself at 400 |
| Search requests a month | 10,000 included; Algolia bills beyond that (cost sits with HNDRX/JM) | Check Algolia → Usage |
| Lost records per crawl | A crawl that would delete over 40% of an index is blocked (`safetyChecks`) | — |

## Credentials

Nothing secret lives in this repo. The only key in it is the search-only key in `client/config.js`, which
browsers need and which only works from JM's own domains. The tools read keys from the environment, or from
a `.env.local` one folder above the repo:

```
JOHNSTON_ALGOLIA_APP_ID=
JOHNSTON_ALGOLIA_ADMIN_API_KEY=          # tools/algolia-settings.mjs
JOHNSTON_ALGOLIA_CRAWLER_USER_ID=        # tools/crawler.mjs (Crawler → general Settings)
JOHNSTON_ALGOLIA_CRAWLER_API_KEY=
```

The crawler's own write key is managed in the Algolia dashboard; `tools/crawler.mjs push` never changes it.
jm-webflow's keys live in Webflow Cloud (see its README).

```bash
npm install          # once
```

---

# Runbook

## Change a script

1. Edit the file under `client/<module>/`. Modules are ES modules that import `config.js` and each other by
   relative path.
2. Try it before releasing. Load a page in a browser with the jsDelivr URLs swapped for your local files
   (Chrome DevTools Local Overrides, or Playwright route interception), or point one staging embed at a
   commit (`JM-algolia@<commit sha>/client/...`) and publish staging only.
3. Release:

   ```bash
   git push origin main
   git tag v0.1.7 && git push origin v0.1.7     # next free number: git tag --sort=-v:refname | head -1
   node tools/purge-jsdelivr.mjs                # otherwise jsDelivr can take hours to notice the new tag
   ```

4. Hard-refresh the live site and check the change.

**Rolling back:** don't delete or move a tag (jsDelivr caches tags for good). Tag the last good commit again
under the next number (`git tag v0.1.8 <good sha>`), push the tag and purge.

## Change what's in a search record

Records are built by the extractor functions in `crawler/stock.config.js`, from the JSON blocks in the
Webflow template heads. A new CMS field needs both: bind it in the template's head block (Webflow), then read
it in the extractor.

```bash
npm run test:extractor                     # every car page extracts cleanly
npm run test:extractor -- --models         # the models action
npm run test:extractor -- --pages          # the pages action
node tools/crawler.mjs push 5d4d72cf-781f-4517-92b2-879c52b25e3d
node tools/crawler.mjs reindex 5d4d72cf-781f-4517-92b2-879c52b25e3d    # or wait for the 6am crawl
node tools/crawler.mjs status 5d4d72cf-781f-4517-92b2-879c52b25e3d
```

`push` **merges** into the live config: deleting a key from the file doesn't remove it on the Crawler. To
turn a setting off, set it to `false` explicitly.

## Change ranking, filters, synonyms or sorts

Edit `algolia/<index>.settings.json` (or `.replicas.json` for a sort), then:

```bash
node tools/algolia-settings.mjs --check     # what would change
node tools/algolia-settings.mjs             # apply (--only <index> for one)
```

Settings survive crawls; the crawler only replaces records.

## A car is missing from search (or a sold car is still there)

1. Is the car's page live on www and published? The crawler only sees what the published site shows.
2. Ask jm-webflow what it did: `GET https://www.johnstonmotors.co.nz/app/api/recent` (bearer token, see the
   jm-webflow README). It lists every webhook from the last 7 days and whether it re-crawled or deleted.
3. Test the page in the Crawler dashboard (URL Tester) to see the record it would build.
4. If all else fails, the 6am crawl puts the index back in step with the sitemap.

## A crawl was blocked or records went missing

`node tools/crawler.mjs status …` shows `"blocked": true` when the safety check stopped a crawl. The old
records stay in search until a crawl publishes, so the site doesn't go blank. Find the cause in the dashboard
(usually a broken template or sitemap), fix it, then unblock the crawler there. If a config change caused it:
`git revert`, `push`, `reindex`.

## Popularity looks stale

Crawler → External Data → `ga4` → Explore. The last pull should say "FETCHED FROM SOURCE" or "USED CACHE",
not `RESOURCE_EXHAUSTED`. The first pull stopped at exactly 100,000 rows (Algolia's request cap); if views
look too low, check that first.

## Rotating keys

- **Search key** (`client/config.js`): create a new search-only key for `stock`, `stock_*`, `models`, `models_*` and
  `pages` (ACL `search` only), with the same referers as today (`https://johnston-motors.webflow.io/*`,
  `https://johnstonmotors.co.nz/*`, `*.johnstonmotors.co.nz/*`), put it in `config.js`, release a
  new tag, then delete the old key.
- **Crawler write key:** Crawler dashboard → Settings.
- **jm-webflow keys:** Webflow Cloud → environment variables, then redeploy (see its README).

## Pinning a release (optional)

The plan was to pin the live site to an exact tag (`@v1.0.0`) after launch, so a `v0.1.x` tag can't reach live
by accident. It hasn't been done: it means editing every `JM-algolia@0.1` URL in Webflow (site code, page and
template code, embeds; the CMS-bound embeds need the Designer). If you do it, save each block first, and after
that a live release means tagging and updating those URLs.
