# GA4: production source discovery

The source serving `https://swapbackdrop.com/` is not present in the pinned repository snapshot (`752213d5fab11535ec8d62a1be219f5860bd2ce0`). The available entrypoint and hosting configuration serve the standalone Frame Lab resource, not the production homepage. This is a repository finding; the live deployment mode was not verified.

## Repository evidence

- `README.md` declares `sdk: static` and `app_file: index.html` for SwapBackdrop Frame Lab. It describes a browser-local PNG composition tool, links to `swapbackdrop.com` as a separate paid cloud workflow, and explicitly says production source is not included.
- `index.html` identifies itself as Frame Lab, composes and exports PNGs locally, and links visitors to the official SwapBackdrop website for the separate video workflow. The link is a referral, not a hosting declaration.
- `Dockerfile` builds the Frame Lab Nginx image and copies the static entrypoint and geometry modules into `/srv/frame-lab`. Its `swapbackdrop.com` URL is image metadata with Docker Hub referral parameters, not a deployment mapping.
- `docker/nginx.conf` listens on port 8080 and serves `/` from `/srv/frame-lab/index.html`. It allows only the listed static paths and `/healthz`, returns 404 for other paths, and sets a Frame Lab CSP with `connect-src 'none'`. Neither that policy nor the fallback 404 establishes anything about the live homepage's CSP or event route.
- `docker/README.md` documents a self-hosted static container at `localhost:8080` and explicitly says the container is not the production SaaS and includes no production source.

## Access needed for the next plan

Provide repository access to the source deployed for `swapbackdrop.com`, including the entrypoint or shared layout that renders `/`, the site's own settings, and the configuration that sets the production CSP. If site events are in scope, also include the existing Worker route, its D1 binding configuration, and its migrations. Preserve the existing production host and deployment target.

No application or deployment files are changed. GA4 implementation and `run_qa_checks` verification of `analyticsTags` and, where applicable, `POST /api/_site/events` remain pending against the correct production source. This discovery does not satisfy the GA4 acceptance criteria.
