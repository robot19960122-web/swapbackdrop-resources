# Clarity production entrypoint discovery

Target: `swapbackdrop.com`. Reviewed the five bounded repository files at `752213d5fab11535ec8d62a1be219f5860bd2ce0`. No production access was attempted.

## Repository evidence

| Integration point | What the repository establishes |
| --- | --- |
| Home page | `README.md` declares `sdk: static` and `app_file: index.html` for Frame Lab and links to SwapBackdrop as a separate service. `index.html` identifies itself as a local PNG tool and links to the official site as an external destination. `Dockerfile` copies that HTML to `/srv/frame-lab/`, and `docker/nginx.conf` maps `/` to `/index.html` on port 8080. These paths establish the resource home, not the production home. |
| Consent, settings, and GA4 | `index.html` contains only the local composition module, with no analytics consent control, settings requests, or GA4 loader. `README.md` and `docker/README.md` explicitly describe the resource as analytics-free. The production consent, settings, and GA4 paths are unknown. |
| CSP | `Dockerfile` installs `docker/nginx.conf` as the container's Nginx config. It sets `script-src 'self' 'unsafe-inline'` and `connect-src 'none'`. `docker/README.md` documents a self-hosted, loopback-bound container and says it is not the production SaaS. The Docker image's `swapbackdrop.com` URL label is a referral link, not a hostname binding. The effective production CSP and its source are unknown. |
| Events route | `docker/nginx.conf` serves the resource's static files and `/healthz` and returns 404 for unmatched paths. It exposes no `POST /api/_site/events` handler or proxy. Whether production already has the route, and where it is implemented, is unknown. |

Implementation needs the production repository and revision mapped to `swapbackdrop.com`, plus the hosting configuration that identifies the served home entrypoint, the effective CSP source, and any existing events route mapping. Do not add telemetry to Frame Lab or change the deployment target.

## Follow-up implementation

Add only the missing Microsoft Clarity loader to the confirmed production home. Use `document.createElement("script")` only after the existing privacy and consent logic permits loading. Read `analyticsTags.clarity` and retain `zyfday2mxr` in static production code as the public ID fallback when settings are unavailable. The fallback supplies an ID only; it does not grant consent and must not depend on an API or database. Preserve existing tags, consent behavior, and stored settings; do not seed or overwrite `site_settings`. In the effective production CSP, add only the Clarity script and reporting hosts the integration requires, under the applicable directives.

## Follow-up QA

Use `run_qa_checks` to verify that the production home reads `analyticsTags` and loads Clarity with the fallback ID when settings requests fail and consent is granted. With privacy settings that disallow Clarity, confirm that neither its script nor its reporting requests are sent. Under the same settings failure, confirm existing GA4 initializes exactly once where its existing consent rules permit it. Check `POST /api/_site/events` only if the route is already part of production: expect a 2xx or an intentional 4xx for a refused body, not 404, and mark any production probe with `props.probe: 1`. No live or runtime checks were performed in this discovery task.
