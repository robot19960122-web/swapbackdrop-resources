# Production backdrop how-to: source and copy requirements

Reviewed the supplied repository files at `752213d5fab11535ec8d62a1be219f5860bd2ce0` for the `swapbackdrop.com` homepage change.

## Source findings

- `README.md` identifies `index.html` as the static entrypoint for SwapBackdrop Frame Lab and explicitly says no production source is included. `index.html` contains a browser-local PNG workspace and below-tool notes, not the production video how-to. `Dockerfile` copies the helper into `/srv/frame-lab`, and `docker/nginx.conf` serves that directory. `docker/README.md` explicitly distinguishes the container from the production service. These files do not establish the production deployment mode.
- The production homepage entrypoint, the source for its below-tool how-to, and the existing link or anchor to the homepage tool are not documented in the inspected files. The tracked link labeled “SwapBackdrop’s official website” in `index.html` is an external referral to `swapbackdrop.com`, as are the tracked links in `README.md` and `docker/README.md`. None identifies the homepage’s own tool link.
- The follow-up needs access to the repository or content source that actually serves the production homepage, including the how-to, the existing tool link or anchor, and the canonical, indexing and content-date settings. It also needs the current production product documentation or implementation that governs input validation, paid processing and cutout reuse. No production source path is available to name from this snapshot.

## Product facts and verification status

| Fact | Repository evidence and status |
| --- | --- |
| Frame Lab PNG limits | `README.md` and `index.html` advertise PNG only, up to 15 MB and 16 million pixels. The file handler in `index.html` enforces `15 * 1024 * 1024` bytes and checks the 16-million-pixel cap after decode. These are still-image helper limits, not production video limits. |
| Production video inputs | Unverified: supported formats and exact file-size, duration and other applicable input limits are not specified. `README.md` directs readers to the current website for supported formats and limits. Verify against the production input rules before quoting any values. |
| Paid cloud video processing | `README.md` and the video referral section in `index.html` explicitly say cloud processing is paid; `docker/README.md` also describes the separate paid cloud short-video workflow. This is documented in the resource repository, but the current production source and terms were not available for confirmation. |
| Reusing the same video cutout | Unverified for production. Frame Lab’s reuse of an existing transparent PNG across layouts (`index.html`) does not establish that the production workflow can reuse a video cutout across backdrop swaps. Confirm how reuse works and its conditions in the production workflow before describing the benefit. |

## Follow-up contract

1. Replace the opening of the existing below-tool how-to with a 40–60 word, answer-first passage that tells readers what to expect when swapping the backdrop of an already edited clip. Include verified video inputs and limits, paid cloud processing, and the verified benefit of reusing the same cutout for another backdrop. Avoid repeating facts in the section or making unsupported claims.
2. Explain that a backdrop swap changes what appears behind the subject within the footage during playback, whereas a thumbnail or cover change affects only the preview image. Point readers to the existing homepage tool using its verified link or anchor; do not reuse a Frame Lab referral or add duplicate controls.
3. Keep the edit to the existing below-tool content. Preserve canonical and indexing directives, and record the actual content modification date only if the production source supports it. Verify that the page renders and the existing tool link reaches the intended tool. Leave routes, the tool experience, pricing, paywalls, checkout and the deployment target unchanged.

The homepage copy change is blocked on production source access; these notes do not change the live page or the Frame Lab helper.
