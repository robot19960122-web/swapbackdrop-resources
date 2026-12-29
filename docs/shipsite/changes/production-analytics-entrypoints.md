# Production analytics entrypoint discovery

**Production target:** `https://swapbackdrop.com/` (unchanged). **Inspected revision:** `752213d5fab11535ec8d62a1be219f5860bd2ce0`, the default branch head in the supplied snapshot. The live source revision and deployment mode are unconfirmed.

## What this repository serves

- `README.md` declares `sdk: static` and `app_file: index.html` for SwapBackdrop Frame Lab, a standalone browser-local PNG helper. It describes SwapBackdrop as a separate service and says production source is not included in the public distribution.
- `index.html` is the Frame Lab entrypoint. Its inline module imports `./geometry.mjs` and handles local preview and PNG export. The link to `swapbackdrop.com` is an outbound referral labeled “SwapBackdrop’s official website,” not a deployment binding. The page has no analytics loader, consent initialization, settings request, or first-party event sender.
- `Dockerfile` copies `index.html` into `/srv/frame-lab/` and installs `docker/nginx.conf`. That config serves the helper's `/` from `/srv/frame-lab/index.html` on port 8080. The image URL points to SwapBackdrop with referral parameters; it does not bind the production domain. `docker/README.md` documents loopback serving and explicitly says the container is not the production SaaS.

These files establish the helper's entrypoint, not the source of the production home page. Do not add tracking to the helper on this evidence.

## Implementation and QA paths

| Area | Confirmed in the supplied snapshot | Production status |
| --- | --- | --- |
| Home page | `index.html`; `README.md` static entrypoint; `Dockerfile` and `docker/nginx.conf` for container `/` | **Unknown:** no source-to-host mapping for `swapbackdrop.com/` |
| Analytics, settings and consent | `index.html` initializes only the local tool; `README.md` and `docker/README.md` document no analytics | **Unknown:** existing GA4 bootstrap, settings request, consent policy/control, and vendor loader locations |
| CSP | `docker/nginx.conf` sets the helper response CSP: `script-src 'self' 'unsafe-inline'` and `connect-src 'none'`; `index.html` has no CSP meta tag | **Unknown:** source of the effective production CSP, including any hosting-layer headers |
| `POST /api/_site/events` | **Not part of the helper's flow.** `index.html` has no sender; `docker/nginx.conf` has no handler or proxy for the path and falls through to `return 404` | **Unknown:** whether an existing production browser sender and handler use this route |
| `run_qa_checks` | No entrypoint in the supplied files and no `.github/workflows/**` matches in the supplied index. `README.md` documents `node --test test.mjs` for placement math only, not analytics QA | **Unknown:** Shipsite-managed QA invocation or production repository runner/configuration |

## Missing mapping and next implementation plan

Shipsite needs the existing deployment mapping for `swapbackdrop.com/`: the deployed repository and revision, the site root or build artifact serving `/` and its source entrypoint, and the hosting configuration that supplies the effective CSP and routes `/api/_site/events` if present. Inspect the mapped source for the current analytics bootstrap, settings request and consent gate, and locate the existing `run_qa_checks` invocation. No new deployment target is needed.

1. In the confirmed production source, keep matching tags and consent behavior. Add only missing Plausible, GA4, Microsoft Clarity and Google Tag Manager loaders with `document.createElement('script')`, gated to production and by the existing privacy policy. Keep the supplied public IDs in static `analyticsTags` so loading does not depend on API or database availability. Use `analyticsTags.plausible.domain` for `data-domain` and `gtm.js?id=<analyticsTags.gtm>` for GTM. Do not add a Cloudflare loader, seed `site_settings`, or overwrite existing values.
2. Amend only the effective production CSP directives needed for those scripts and their reporting hosts; leave the helper CSP and unrelated directives intact.
3. Use `run_qa_checks` to verify the production home route, that the code reads `analyticsTags`, and that all four vendor tags load when permitted without bypassing consent. With settings requests failing and measurement permitted, verify GA4 initializes exactly once. If the confirmed production flow already uses `POST /api/_site/events`, verify the existing route answers as contracted using a probe-marked request if production must be checked. Do not add an events route.
