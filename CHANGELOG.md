# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/) as closely
as a CLI toolkit can. A **patch** release means fixes — it does not mean every
flag and every default is frozen. Where a patch changes behaviour an existing
user would notice, the release notes say so first.

## [Unreleased]

### Changed

- CI only: the offline-checks job runs on `ubuntu-24.04` instead of `ubuntu-latest`, which moved to Ubuntu 26.04, where `actions/setup-python` has no Python 3.9 build. 3.9 stays the supported floor.
- Docker: the image installs `libatomic1` before Playwright. Recent Playwright releases' Node driver needs it to run `playwright install` at all, and the slim base image does not ship it, so the image build failed.
- CI only: the scheduled canary now starts at 07:47 UTC (Mondays) instead of 06:23, so canaries that share one Scraping Browser profile no longer start at the same time and lock each other out.

### Fixed

- **`/en/` listing URLs are treated like the bare path.** Only a leading `/ar` was stripped, so for any URL the site's own links give (`/en/motors/used-cars/`, `/en/property-for-rent/...`) the page kind came back empty. Rows were right, but the price-coverage floor was 0% (the warning that the read is breaking could not fire), `?page=N` addressing was off (page 2 only via the next-link), `--concurrency` was refused as "not a paginated dubizzle listing", and the DOM fallback returned nothing when the payload was empty.
- **A property search with no results is recognised.** The property front end now says "Currently there are no properties matching your search criteria"; that sentence is a no-results marker, so such a page is `empty` at once instead of waiting 20 s for a grid and logging the wrong cause.
- **Motors rows have their `year`, `kilometers` and `attributes` again.** On 2026-12-02 the site stopped sending `details_v2` on motors ads (0 of 75 over three pages), the only place the parser read them from, so all three columns were null on every row of a run that still reported `status: complete`; the weekly canary caught it on its column floors (0 of 78). The same data is still in each ad's `details`, which the parser now reads when `details_v2` is absent: on those three captured pages, 26 of 26 rows per page carry all three. Two differences from the old shape: `attributes.price` reads `13500` where it read `13500.00` (the site now sends a number), and there is no combined `make_model_trim` — `make`, `model` and `motors_trim` are there separately.
- **Playwright: a first page that never loads is exit 5, not a crash** (#26).
  > Behaviour change: a dead proxy, a refused connection or a navigation timeout on page 1 now exits **5** (`stop_reason: page_load_timeout`), as the README documents, instead of **1** with a traceback.

  After a failed page 1 the engine still planned pages 2..N by querying the tab, which held Chrome's error page mid-navigation, and `Execution context was destroyed` escaped (reproduced 3/3 with `--proxy http://127.0.0.1:1`). With `--pages 2` and more it also went on to fetch page 2. pyppeteer and Selenium already stopped at a failed page 1; Playwright now does too.
- **Selenium: a proxy that refuses the stripped credentials is a failed load, not a site block** (#27).
  > Behaviour change: exit **5** (`stop_reason: page_load_timeout`) instead of **3** (`blocked_not-served`), and no `_debug.html` of a 39-byte blank page.

  Selenium cannot send proxy credentials, so a proxy that needs them answers 407; `driver.get()` returns quietly on Chrome's error page and `current_url` still names the requested URL. The engine judged the 39-byte `<html><head></head><body></body></html>` as dubizzle refusing the request and advised a UAE exit, although the site was never contacted. The engine now reads `location.href` and the navigation entry's `responseStatus` after each load: `chrome-error://` or HTTP 407 is a load that did not reach the site, and the log names the proxy and the stripped credentials as the likely cause.
- **A browser that closes mid-run no longer crashes the run or throws away its rows.**
  > Behaviour change: such a run now exits **6** (partial, the rows of earlier pages written, the page in flight named in `pages_failed`) or **5** (no row yet), with `stop_reason: browser_closed`, instead of **1** (crash).

  Measured 2026-11-30 by killing the local Chromium during a page's readiness wait: Playwright's `TargetClosedError` escaped from the wait and the run ended with a traceback. The Playwright engine now records a closed browser as a failed page, through the same partial-run path as a navigation timeout. A page that is only navigating is still retried as before.

## [0.2.0] — 2026-10-15

> **Behaviour change:** `--retries 0` is now a usage error (exit 2). It used
> to be accepted and made the page-load loop unreachable, so nothing was
> fetched and the engine reported the browser's own blank page as a result:
> exit 3 or 4 with a 39-byte "capture", in tens of milliseconds. If a
> script of yours passes 0, pass **1**: the flag counts ATTEMPTS, so 1 means
> "try once and do not retry".

> **Behaviour change:** a served listing whose payload names ads but parses
> to zero rows now ends with `stop_reason: parser_found_nothing` and exit 5
> (exit 6 if earlier pages gave rows). It used to be exit 4 ("nothing
> listed") on page 1 and a complete run with exit 0 on page 2 or later.

> **Behaviour change:** `--pages 0`, `--concurrency 0` and negative
> `--delay`, `--retry-delay` or `--proxy-block-retries` (and, in
> `scraper_api_client.py`, negative `--retries`/`--retry-delay` or a
> `--timeout` below 1) are now usage errors (exit 2) naming the flag.

> **Behaviour change:** the CSV output prefixes an apostrophe to any text
> cell that begins with `=`, `+`, `-`, `@`, a tab or a line break, so a
> spreadsheet reads it as text. JSON is unchanged; the sidecar records
> `csv_cells_escaped`.

### Fixed

- **A paid solve was budgeted at one of its two call sites.** Each engine
  checks for a challenge right after navigation and again after
  classification; only the second was counted, so with the solver stubbed
  one challenged page bought 3 tokens against `SOLVES_PER_PAGE = 1`. Both
  call sites now go through one `page_flow.SolveBudget`, checked immediately
  before the purchase and not reset by a retry or a rotation. A source check
  and a stubbed run of every engine pin it.
- **pyppeteer crashed when a page failed to load and no proxy was set**
  (`AttributeError` on `pool.advance`, exit 1). It now rotates only when there
  is a pool, as the Playwright engine does, and reports the failed load.
- **The HTTP status never reached the classifier**, so dubizzle's own 404 was
  read as an unpainted page, waited on and parsed. Playwright and pyppeteer
  now pass it; Selenium, which has no status, recognises the 404 from its
  body (`product_parser.is_not_found_page`).
- **Formula-shaped CSV cells** (seller-written titles such as
  `=HYPERLINK(...)`) are neutralised in CSV only.
- **The canary now passes only when it actually tested the site.** Without
  the `DUBIZZLE_CDP_ENDPOINT` secret it fails and names the secret (it used
  to skip green); exit 3, 5 and 6 are red with the reason in the step
  summary (they used to be warnings); a logged `parser_found_nothing` is red
  as a parser failure; it runs weekly as well as on demand; and it no longer
  requires a promoted "car of the week" row, which is merchandising rather
  than parsing.
- `.gitignore` and the tracked-capture check now cover working directories
  by kind (`live/`, `out/`, `runs/`, `tmp/`, `dumps/`, ...) and bare HTML
  files at the root.
- Comments, help text and the Dockerfile example no longer describe another
  site's search grid, tracking parameters or scroll counts; the README's
  exit-code line says what 5 means now; references to private notes were
  replaced by the rule in plain words, and a suite check keeps them out. The
  wording check now scans the suite file too.

- **`--retries 0` fetched nothing and called it a result.** The load loop is
  `range(1, retries + 1)`, so 0 never runs it and the engine judged
  `about:blank`. Three third-party audits of this family ran exactly that and
  reported a working scraper as broken. `--retries` now goes through
  `page_flow.attempts` in every entry point; a check reads the source of each
  one and calls the validator, so a new engine declaring the flag with a
  plain int fails the suite.
- **Output files are written atomically.** `write_json`, `write_csv` and the
  `.meta.json` sidecar opened their target with mode `w`, which truncates
  before a byte is written, so a crash, a kill or a full disk halfway through
  left a shorter file where a complete one had been, and a truncated sidecar
  beside good rows. They now write a temp file in the target's own directory,
  `fsync`, and `os.replace` it; an existing file keeps its mode and a new one
  gets what `open()` would have given it. The offline suite checks a failed
  write leaves the previous file byte-identical and no temp file behind.
- **CI now tests the upper end of the Python range the README claims.** The
  offline matrix ran 3.9 and 3.12 while the README said "both ends are tested"
  for 3.9 through 3.13; it now runs 3.9 and 3.13.

- **The Scraper API path (`scraper_api_client.py`) failed whenever a wait flag
  was given, and never saw the target's status.** Measured 2026-09-23 against
  the live `/tasks/sync` endpoint: `waitFor` sent as a JSON-encoded string
  (what this client sent) is answered HTTP 422 "params.waitFor must be an
  object" and is still billed ($0.0005); sent as an object it is answered
  HTTP 200. It is now an object. And the response's `status` is the API's own
  verdict ("success"), while the target site's HTTP code is `http_code` — the
  client handed `status` onward, so a target 403/503 never reached the page
  classifier. It now reads `http_code`, falling back to `status` only if that
  is an integer. After the fix, one live call (`--wait-text AED` on the canary's used-cars listing, no `--cdp-url`) answered HTTP 200 (no 422) with an integer upstream status, 200; the body was a 1,156-byte Incapsula interstitial, correctly reported as blocked (exit 3), as the module docstring already says for the API's own exit.

- **Prose and strings inherited from the sites this repo was copied from.**
  Several comments, docstrings and user-visible strings still described
  another site's behaviour as if it were dubizzle's. Rewritten to what this
  repo's own README measures, or deleted where it has no equivalent:
  - `--help` text: `scraper_api_client.py` called itself an "auction
    scraper" and described a scrolling grid and a `/p/<cat>/…` URL shape;
    `diff_runs.py --price-tolerance-pct` said the site quotes IDR; the
    Playwright engine's `--pages` help described an infinitely scrolling
    search page.
  - The Playwright engine's `--concurrency` warning said dubizzle refuses a
    headless browser by answering nothing at all. It refuses exits outside
    the UAE.
  - The engines, `captcha_solver.py` and `output_writer.py` described an
    Akamai refusal of HEADLESS browsers (a 394-byte "Access Denied"), a
    `--mode product` / `--mode shop`, a search that cannot be paginated and
    a `/p/<slug>` discovery hub. None of those exist here: the refusal is
    Imperva's, triggered by the exit's country, and the only mode is
    `listing`. A contradictory "HEADFUL by default" comment is removed from
    all three engines and the suite (the default is, and was, headless).
  - `diff_runs.py` said the site quotes euro on 18 locales and described
    auctions and bids. It quotes AED in two languages; what moves without a
    price change is the Car of the Week slot.
  - An unused `shop_facts` field is removed from all three engines.
- `CONTRIBUTING.md`'s "Reporting a site change" described another site's
  selectors and page kinds; rewritten for the SSR payload, the JSON-LD join
  and the DOM fallback this repo actually reads. Its note that a datacentre
  run gets no response at all is corrected to the measured Imperva refusal.
- The site-change issue template carried another site's options (reserve
  prices, favourite counts, suggested lots, a 100-page cap) and said a
  headless run is refused. The bug-report template's example used another
  repo's output prefix and product count.
- `.gitignore` / `.dockerignore` ignored `dubizzle_listings.*`, which no
  engine writes; the default `--out` prefix is `dubizzle_products`.
- The suite's env-placeholder and proxy-line checks used another repo's
  variable names; they now use `DUBIZZLE_CDP_ENDPOINT` and `DUBIZZLE_PROXY`.
- README: the last badge read "runs without an account", which is not true
  here — a plain run needs a UAE exit. It now says so.

- `SECURITY.md` said this project has no releases or version tags; it has
  both. "Supported versions" now names the latest release and `main`.
- `captcha_solver.py`'s docstring pointed at a "No DataDome solver" section
  that does not exist in this repo (it came with the copied core). Removed.

- **Fifteen lines of unreachable code removed from `playwright_scraper.py`.**
  A function's `def` line had been lost at some point before this repo's
  first commit, leaving its docstring and its `try: return page.content()`
  body indented into the end of `_mask_credentials`, where the control flow
  can never arrive. Nothing called it — `_content_when_settled` below it
  does the job — so no behaviour changes. The same fifteen lines, byte for
  byte, were in six repos of this family.

### Added

- **A check for a statement the control flow can never reach.** The
  undefined-name walk beside it cannot see this class by design: it pools
  every binding in a file rather than tracking scopes, so a name used inside
  dead code passes as long as anything else in the module binds it. The new
  one is narrow — a statement after a `return`/`raise`/`break`/`continue` in
  the SAME block — and measured across the eighteen repos of this family it
  found six real problems and zero false positives. Verified by control:
  appending `return 1` followed by a statement turns the suite red.

## [0.1.0] — 2026-09-14

The first release of this repository as a member of the
[2scraper](https://github.com/2scraper) family. It replaces the previous
four-file scraper entirely: nothing of the old `dubizzle_core.py` /
`dubizzle_playwright.py` / `dubizzle_selenium.py` / `dubizzle_pyppeteer.py`
layout survives.

> **If you used the previous version, every command changes.** The old flags
> (`--categories`, `--max-pages`, `--output`, `--details`) are gone; the new
> ones are the family's (`--url`, `--pages`, `--out`, `--format`, …) and are
> the same in all three engines. The old output had a different schema and no
> run metadata. See the README's Usage section.

### Added

- **The family's row schema and output contract.** One row per ad, the
  eighteen-field family prefix first so a consumer reads a dubizzle run and a
  mediamarkt run with the same code, then twenty-two dubizzle columns.
  JSON and CSV in the same field order, a `<out>.meta.json` sidecar per run,
  and the family's exit codes (`0` ok · `1` crash · `2` bad usage · `3`
  blocked · `4` zero ads · `5` remote API error · `6` partial).
- **Five verticals, one parser**: motors, property-for-rent,
  property-for-sale, classified, jobs and community, in English and Arabic.
- **Three browser engines plus a browserless client** —
  `playwright_scraper.py` (primary), `puppeteer_scraper.py`,
  `selenium_scraper.py` and `scraper_api_client.py` — sharing one parser, one
  page-state policy (`page_flow.py`) and one writer, so they cannot drift on
  exit codes or run status.
- **Proxy pooling, rotation and credential masking** (`proxy_pool.py`),
  `.env` loading with documented precedence (`env_config.py`), captcha
  detection and solving (`captcha_solver.py`), 2Captcha fingerprints
  (`fingerprint_client.py`) and a two-run differ (`diff_runs.py`).
- **525 offline checks** (`smoke_test.py`, wrapped for `pytest`), with every
  fixture cut from a real capture by `make_fixtures.py` and verified to parse
  identically to the untrimmed original before being committed.
- **CI**: the offline suite on the oldest and newest supported Python, a
  per-engine `pip check`, a Docker build that runs the image and launches
  Chromium, a credential grep over the working tree and over every blob that
  has ever existed, and a manually-dispatched live canary.

### What was measured, and what it changed

Everything below is from captures and live runs taken 2026-09-14 through a
UAE residential exit.

- **The payload is the primary source, not JSON-LD** — against this family's
  default. A JSON-LD ItemList is published on motors and property and on
  none of classified, jobs or community, so a JSON-LD-primary parser would
  have worked on cars and flats and silently returned nothing on half the
  site. JSON-LD is read as an enrichment instead, and is the only source for
  `brand`, the seller's name and `in_stock`.
- **That enrichment is joined on the ad's locale-stripped PATH.** Keyed on
  the full URL it matched 25 of 25 ads in English and **0 of 25 in Arabic**,
  because an Arabic page's JSON-LD publishes `/ar/…` while its payload does
  not. Caught before release by parsing an Arabic capture.
- **The exit's country is what the site refuses on.** A European residential
  exit and a Finnish datacentre exit were both refused — headful and
  headless alike — and a UAE residential exit was served the full catalogue
  by a headless browser. So `--headless` stays the family default here and
  the block advice talks about `region-ae` / `country-ae` rather than about
  the browser.
- **A refusal can be HTTP 200.** The "Pardon Our Interruption" page is served
  with a 200, so "was this served at all" is decided from the page being
  built out of `static.dubizzle.com` / `dbz-images.dubizzle.com` — 126 to
  2,571 references on every served page, 0 on both refusals.
- **A page past the end of a listing still renders one ad.** `?page=401`
  answers HTTP 200 with `totalPages: 0, totalHits: 0` and draws the promoted
  Car of the Week anyway. Such a page is classified `empty` and deliberately
  not parsed, so a run that overshoots writes no phantom rows.
- **`price` is legitimately null on two verticals** — 0 of 25 jobs ads and 1
  of 25 community ads carry one — so the price-coverage floor is per-vertical
  and is 0 for both, and `price_source` ends in `:no-price` on those rows.
- **`sku` is the ad's URL path, not an id.** Four of five verticals carry a
  32-hex uuid in the URL; a property URL carries neither of that ad's two
  identifiers, so an id-derived key would have been null on every property
  row the DOM fallback produced.
- **No scroll loop**, measured: captures taken with no scrolling at all
  carried the same counts as captures taken with four scroll rounds.
- **The captcha is Google reCAPTCHA, and it guards the login flow, not the
  listings.** Found by reading the site's own bundles rather than by guessing
  from a vendor list: its key is `RECAPTCHA_KEY` in the argument object
  handed to `showAuthPopup(...)`, called with `intent: "login"` or
  `"phoneverify"`. Nothing this scraper fetches carries the loader, so the
  v2-vs-v3 question is deliberately left unanswered rather than guessed. The
  key is a marker — it appears in 0 of 17 captures, so its presence means the
  site rendered its own challenge — while the empty
  `<captcha-widgets>` mount point on every page deliberately is not.
- **`dubizzle.com.bh`, `.om` and `.eg` are refused with the reason** — they
  carry the same brand and run the OLX platform, which publishes no
  `__NEXT_DATA__` and a different DOM. `dubizzle.com.lb` redirects to
  `olx.com.lb`.

### Fixed in inherited code

These were in files copied verbatim from sibling repos, and only a live run
found them:

- The pyppeteer engine crashed with a 40-line asyncio traceback when the
  Scraping Browser refused a connection, where the Playwright engine printed
  one sentence and exited 5. It now reports the same way.
- The pyppeteer and Selenium engines crashed with
  `AttributeError: 'NoneType' object has no attribute 'current'` on a blocked
  page with no proxy pool. The branch was unreachable in the repo they came
  from, where the no-pool block budget was 0; it is 1 here, so it ran on the
  first try.
- `--locale` defaulted to `id-ID`, a value inherited through two repos from a
  site in Indonesia.
- `page_flow.BLOCK_RETRIES_WITH_POOL` was documented policy that nothing
  read. It is now the default for `--proxy-block-retries`.
- A `logger.warning` whose format string had one placeholder and two
  arguments printed its raw template on a real property run — Python's
  logging swallows that TypeError and carries on. The suite now walks every
  module's AST and counts placeholders against arguments, which needs no
  branch to execute.
- The repo's own secret check flagged this site's public ad identifiers — a
  32-hex string is both an API key's shape and every dubizzle ad's id — so it
  failed on its own repository. It now subtracts that identifier in all three
  contexts the site publishes it in.
- **The secret check scanned only six file suffixes**, so it had never opened
  `fixtures_generated.json`, `sample_output.json` or `sample_output.csv` —
  and it could not see a page dump at all, because `--dump-html live_results`
  writes `live_results.page1`, a name with no suffix it knew. Two 1.5 MB
  dumps were committed by the release merge before this was found. The scan
  now reads everything git tracks (plus anything new that is not ignored) at
  any suffix, a raw capture is refused by SHAPE whether or not its content
  looks dangerous, and the history scan reports any capture that has ever
  been committed so the decision is taken once, in writing, before
  publication.

[0.2.0]: https://github.com/2scraper/dubizzle-scraper/releases/tag/v0.2.0
[0.1.0]: https://github.com/2scraper/dubizzle-scraper/releases/tag/v0.1.0
