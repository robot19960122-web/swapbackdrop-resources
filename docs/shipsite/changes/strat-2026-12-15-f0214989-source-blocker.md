# Production homepage source blocker

The connected repository at pinned base `752213d5fab11535ec8d62a1be219f5860bd2ce0` contains SwapBackdrop Frame Lab, not the production video homepage for `swapbackdrop.com`.

- `README.md` identifies Frame Lab as a browser-local helper for existing transparent PNGs. It explicitly says the helper does not remove backgrounds or process video, links to `swapbackdrop.com` as a separate service for the video workflow, and states that no production source is included.
- `index.html`, the entrypoint named in the README, accepts only `image/png` and exports a still PNG via `canvas.toBlob` with `image/png`. It links to the official site for video processing rather than providing the homepage workflow for a sample or uploaded clip, background removal, static backdrop replacement, and MP4 export.

To unblock the change, Shipsite must identify the exact repository and ref it confirms are tied to the production homepage at `swapbackdrop.com` and grant permission to read and patch that source.

Homepage acceptance remains pending: the labeled same-clip, same-framing before/after comparison must precede the three-aspect-ratio example on the verified homepage source, with the existing tool entry, unrelated content, and pricing preserved. This note does not modify Frame Lab or change the deployment target.
