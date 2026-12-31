# SADA AI | صَدى

**Your Voice. Your Words.**

This repository contains the SADA AI web application deployment files.

## Files

- `index.html` — the application interface and TinyASR integration.
- `manifest.webmanifest` — installable web-app metadata.
- `_headers` — response headers for the static deployment.

## Engine assets

The TinyASR engine and model assets are maintained separately in:

https://github.com/dark666sword-web/sada-ai-assets

Do not replace the TinyASR engine with another ASR implementation.

## Deployment

Deploy this repository as a Cloudflare Worker with static assets, using the repository root as the assets directory. Ensure `index.html` is present at the root.
